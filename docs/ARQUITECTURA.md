# Arquitectura de TaskFlow

TaskFlow es una API REST construida con Spring Boot. Su código se organiza en capas: el controlador recibe y responde HTTP; los servicios coordinan los casos de uso; los repositorios acceden a los datos; y el modelo contiene las entidades y sus reglas de negocio. Los DTOs y mappers definen el límite entre la API y el dominio.

## Capas y paquetes

- `com.taskflow.controller`: controladores REST. `TaskController` y `ProjectController` reciben las peticiones y delegan el trabajo; `AuthController` expone registro e inicio de sesión.
- `com.taskflow.service`: casos de uso y coordinación. `TaskService`, `ProjectService` y `AuthService` trabajan con el dominio y los repositorios; `JpaUserDetailsService` adapta los usuarios persistidos al contrato de autenticación de Spring Security.
- `com.taskflow.repository`: interfaces Spring Data JPA, como `TaskRepository`, `ProjectRepository` y `UserRepository`. Sus métodos derivados expresan consultas por nombre y Spring crea las implementaciones.
- `com.taskflow.model`: entidades y tipos de dominio, entre ellos `Task`, `Project`, `User`, `TaskStatus`, `Priority` y `Role`.
- `com.taskflow.dto` y `com.taskflow.dto.auth`: contratos de entrada y salida. Por ejemplo, `TaskRequest` valida la forma de una petición y `TaskResponse` representa la respuesta sin exponer la entidad.
- `com.taskflow.mapper`: conversiones explícitas entre DTOs y entidades. `TaskMapper` también dirige la creación de tareas a la fábrica del dominio.
- `com.taskflow.security` y `com.taskflow.config`: autenticación, autorización y configuración de la aplicación. `JwtService`, `JwtAuthenticationFilter`, `ProjectSecurity` y `SecurityConfig` son piezas principales.
- `com.taskflow.exception` y `com.taskflow.advice`: excepciones de aplicación y su conversión a respuestas HTTP uniformes mediante `GlobalExceptionHandler`.

El punto de arranque es `TaskflowApiApplication`. También hay configuración y soporte de aplicación, como `DataSeeder` y `OpenApiConfig`, en `com.taskflow.config`.

## Recorrido de `POST /projects/{projectId}/tasks`

La creación de una tarea atraviesa la API, el dominio y la persistencia en este orden:

1. **Seguridad de la petición.** Antes de llegar a MVC, la cadena configurada por `SecurityConfig` exige autenticación para esta ruta. Si se presenta un Bearer token válido, `JwtAuthenticationFilter` valida el JWT y carga el usuario; si no hay autenticación, la petición protegida termina en `401`.
2. **Controlador y validación de entrada.** `TaskController.createTask` recibe `projectId` de la ruta y un cuerpo JSON convertido a `TaskRequest`. `@Valid` aplica las restricciones de forma del DTO, como título no vacío y longitud de 3 a 120, y prioridad obligatoria.
3. **Comprobación del proyecto.** El controlador consulta `ProjectService.buscarPorId(projectId)`. Si no existe, lanza `ProjectNotFoundException`; si existe, sigue con la creación. El ID del proyecto se toma de la ruta, no del cuerpo enviado por el cliente.
4. **Servicio y mapeo al dominio.** `TaskService.crear` pasa el DTO y el ID del proyecto a `TaskMapper.aEntidadNueva`. El mapper llama `Task.crear`, que produce una tarea nueva con estado `TODO` e ID todavía nulo.
5. **Reglas del dominio.** `Task.crear` comprueba que la fecha límite no esté en el pasado y delega en el constructor de `Task`, que valida el título y que la tarea tenga un proyecto. Si una regla falla, `TaskValidationException` sube hasta `GlobalExceptionHandler`, que responde `400`.
6. **Persistencia.** `TaskService` llama `TaskRepository.save`. La entidad `Task` está mapeada por JPA a la tabla `tasks`; `projectId` corresponde a `project_id` y la base de datos genera el ID. Spring Data JPA y Hibernate convierten la operación en SQL contra la base configurada para la ejecución.
7. **Respuesta.** El controlador arma una URI de lectura `/tasks/{id}`, convierte la entidad a `TaskResponse` con `TaskMapper.aResponse` y devuelve `201 Created`, el encabezado `Location` y el DTO. La entidad JPA no se devuelve directamente.

El DTO de entrada está en `src/main/java/com/taskflow/dto/TaskRequest.java`; el de salida, en `src/main/java/com/taskflow/dto/TaskResponse.java`. El recorrido está implementado en `src/main/java/com/taskflow/controller/TaskController.java`, `src/main/java/com/taskflow/service/TaskService.java`, `src/main/java/com/taskflow/mapper/TaskMapper.java`, `src/main/java/com/taskflow/model/Task.java` y `src/main/java/com/taskflow/repository/TaskRepository.java`. Los errores se traducen en `src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`.

## Reglas de negocio

Las reglas propias de una tarea viven principalmente junto a sus datos, en `Task`, no en el controlador:

- `Task.crear` es la fábrica para tareas nuevas: fija estado `TODO` y rechaza una fecha límite pasada.
- El constructor de `Task` mantiene invariantes como el título obligatorio de 3–120 caracteres y la presencia de `projectId`. El constructor público también permite rehidratar tareas ya persistidas, incluso si su fecha quedó en el pasado.
- `Task.estaVencida` determina si una tarea con fecha pasada sigue pendiente de completar.
- `Task.setStatus` impide pasar a `DONE` sin responsable (`assigneeId`).

`TaskService` coordina esas reglas con persistencia. Para el cambio de estado, convierte la `TaskValidationException` del dominio en `TaskStateException`; `GlobalExceptionHandler` la presenta como `422`. Las validaciones de forma del JSON se declaran en los DTOs, mientras que la existencia del proyecto en la ruta se comprueba desde `TaskController`.

## Seguridad con JWT

`SecurityConfig` define una aplicación sin estado (`STATELESS`): el servidor no conserva una sesión entre peticiones. Las rutas de autenticación `/auth/**`, la documentación, `/info`, la consola H2 y ciertos recursos estáticos son públicos; el resto requiere autenticación.

En el inicio de sesión, `AuthService` pide al `AuthenticationManager` que compruebe las credenciales. `JpaUserDetailsService` obtiene al usuario desde `UserRepository`, y las contraseñas se validan con el codificador BCrypt configurado. Tras autenticar, `JwtService` emite un token firmado con el nombre de usuario como sujeto y una fecha de expiración.

En cada petición protegida, el cliente envía `Authorization: Bearer <token>`. `JwtAuthenticationFilter` verifica la firma y expiración mediante `JwtService`, vuelve a cargar el usuario y sus roles desde la base de datos y coloca la autenticación en el contexto de Spring Security. Un token ausente en una ruta protegida produce `401`; uno inválido o expirado también produce `401`.

Autenticación y autorización son distintas. Para borrar un proyecto, `ProjectController` usa `@PreAuthorize` y el bean `ProjectSecurity` para permitir al dueño o a un usuario con rol `ADMIN`. Un usuario autenticado sin permiso recibe `403`. La configuración de JWT está en `src/main/java/com/taskflow/config/SecurityConfig.java`, `src/main/java/com/taskflow/security/JwtAuthenticationFilter.java` y `src/main/java/com/taskflow/security/JwtService.java`; el acceso a usuarios y la emisión del token se coordinan en `src/main/java/com/taskflow/service/JpaUserDetailsService.java` y `src/main/java/com/taskflow/service/AuthService.java`.

## Organización de los tests

Los tests están bajo `src/test/java/com/taskflow/` y se separan por alcance:

- `unit`: pruebas aisladas de dominio y servicios, con JUnit y Mockito, sin levantar Spring. Por ejemplo, `TaskServiceTest` comprueba la coordinación del servicio y la traducción de errores; `TaskValidationTest` se centra en reglas de validación.
- `slice`: pruebas de una capa concreta. `TaskControllerTest` usa `@WebMvcTest` y `MockMvc` para comprobar el contrato HTTP, validación y respuestas del controlador con servicios simulados. `TaskRepositoryTest` usa `@DataJpaTest` y H2 en memoria para probar consultas y mapeo JPA.
- `integration`: pruebas con el contexto completo, seguridad y persistencia. `FlujoCompletoE2ETest` recorre registro, login, creación y consulta usando el perfil `test`; otras clases cubren autenticación, autorización y arranque.

`TaskRepositoryPostgresIT` es una prueba adicional del repositorio contra PostgreSQL con Testcontainers. No forma parte de la ejecución normal: el perfil `docker-it` en `pom.xml` hace que Surefire incluya `*IT.java` al activar `-Ddocker.tests=true`, y requiere Docker. Las pruebas ordinarias se ejecutan con `mvn test`.
Las fechas límite se validan en `Task.crear` (`src/main/java/com/taskflow/model/Task.java`).
