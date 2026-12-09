# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `788403b1-8e90-48a1-be86-10bc0f773d70`  
> - **Started:** 9/12/2026, 11:19:05 a.m.  
> - **Duration:** 54s  
> - **Exported:** 9/12/2026, 11:20:00 a.m.  

---

<sub>2s</sub>

### User

Lee specs/summary.md, la sección Casos sin test de evidencia/dia4/revision.md y los tests de GET /projects/{id}/summary. Escribe los tests que falten y corre mvn -q test.

---

<sub>3s</sub>

### `skill`

**verificar-taskflow**

<details>
<summary>Arguments</summary>

```json
{
  "skill": "verificar-taskflow"
}
```

</details>

```
Skill "verificar-taskflow" loaded successfully. Follow the instructions in the skill context.

[cost: 0% used · $0.30 left]
```


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\specs\\summary.md.**

`C:\Users\contr\taskflow-copilot-JErnestDev\specs\summary.md`

<details>
<summary>53 lines</summary>

````
## Qué se pide

Un endpoint nuevo, `GET /projects/{id}/summary`, que resume un proyecto: **cuántas tareas tiene en
cada estado y cuántas están vencidas**. Sirve para pintar un tablero sin descargar todas las tareas del
proyecto. Pide el token de `POST /auth/login`, como todo lo que no es público.

## Respuesta 200

```json
{
  "projectId": 2,
  "projectName": "App Móvil",
  "totalTasks": 4,
  "byStatus": { "TODO": 1, "IN_PROGRESS": 2, "DONE": 1 },
  "overdue": 1
}
```

| Campo | Tipo | Qué es |
|---|---|---|
| `projectId` | número | el `id` del proyecto pedido |
| `projectName` | texto | el `name` del proyecto |
| `totalTasks` | número | cuántas tareas tiene el proyecto |
| `byStatus` | objeto | una clave por cada valor de `TaskStatus` (`TODO`, `IN_PROGRESS`, `DONE`), **siempre las tres**, aunque valgan 0 |
| `overdue` | número | cuántas tareas del proyecto cumplen `Task.estaVencida()` |

## Reglas

1. **Vencida** es exactamente lo que ya dice `Task.estaVencida()`: tiene fecha límite, la fecha ya pasó y
   el estado no es `DONE`. Se reutiliza ese método; no se reescribe la regla en el servicio.
2. Un proyecto **sin tareas** responde 200 con `totalTasks` 0, las tres claves de `byStatus` en 0 y `overdue` 0.
3. Un proyecto **que no existe** responde **404** con el `ErrorResponse` uniforme de siempre
   (`ProjectNotFoundException`, igual que `GET /projects/{id}`).
4. **Sin token** responde **401**, como todo lo que no es público.
5. Cualquier usuario autenticado puede pedir el resumen de cualquier proyecto (igual que `GET /projects/{id}/tasks`).

## Resultado esperado con la semilla del perfil `h2`

| Petición | `totalTasks` | `byStatus` | `overdue` |
|---|---|---|---|
| `GET /projects/1/summary` | 5 | `TODO` 3 · `IN_PROGRESS` 1 · `DONE` 1 | 0 (la tarea 2 tiene fecha pasada, pero está `DONE`) |
| `GET /projects/2/summary` | 4 | `TODO` 1 · `IN_PROGRESS` 2 · `DONE` 1 | 1 (la tarea 7) |
| `GET /projects/3/summary` | 0 | `TODO` 0 · `IN_PROGRESS` 0 · `DONE` 0 | 0 |
| `GET /projects/99/summary` | — | — | 404 |

Si antes de probar creaste tareas en un proyecto (por la UI o con el servidor MCP), `totalTasks` y
`TODO` de ese proyecto suben en la misma cantidad. Al reiniciar la app con el perfil `h2` vuelven a
ser los de la tabla.

## Cómo se construye (convenciones de TaskFlow)

- DTO de salida: un `record` en `com.taskflow.dto`, `ProjectSummaryResponse`.
- La lógica de conteo va en el servicio (`ProjectService`), no en el controller.
- El controller solo traduce HTTP: busca el proyecto (404 si no existe) y delega.
- Tests:
  - **unit** del servicio con Mockito: un proyecto con tareas en los tres estados y una vencida; un proyecto sin tareas.
  - **slice** `@WebMvcTest` del controller: 200 con el JSON de arriba y 404 con un proyecto inexistente.
- `mvn -q test` en verde al terminar, sin modificar tests existentes.

## Criterios de aceptación

- [ ] `GET /projects/2/summary` con el token de `ana` devuelve el JSON del ejemplo.
- [ ] `GET /projects/3/summary` devuelve ceros en los cinco números.
- [ ] `GET /projects/99/summary` devuelve 404.
- [ ] `mvn -q test` en verde: los tests de antes más los nuevos.


[cost: 1% used · $0.30 left]
````

</details>


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\evidencia\\dia4\\revision.md.**

`C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md`

```
File too large to read at once (56.8 KB). Consider using the rg tool to search within the file, or view with view_range to read specific sections.

[cost: 1% used · $0.30 left]
```


---

<sub>6s</sub>

### `glob`

**src/test/java/\*\*/\*Project\*Summary\***

`"src/test/java/**/*Project*Summary*"`

```
.\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java
.\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java

[cost: 1% used · $0.30 left]
```


---

<sub>6s</sub>

### `glob`

**src/test/java/\*\*/\*Summary\***

`"src/test/java/**/*Summary*"`

```
.\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java
.\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java

[cost: 1% used · $0.30 left]
```


---

<sub>8s</sub>

### `rg`

**Casos sin test**

`"Casos sin test" (evidencia\dia4\revision.md)`

<details>
<summary>13 matches</summary>

```
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-|---|---|---|---|---|---|
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-| 1 | Sugerencia | `src/test/java/com/taskflow/slice/ProjectSummaryControllerTest.java:27` | Tests que prueban algo | El slice desactiva los filtros (`addFilters = false`), así que no verifica el requisito de que una petición sin token reciba 401. La configuración actual exige autenticación para las rutas no públicas, por lo que no veo un fallo de implementación. | Añadir una prueba con los filtros de seguridad activos para comprobar el 401. |
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md:**Casos sin test:** petición sin token → 401; los valores concretos esperados con la semilla para los proyectos 1, 2 y 3. Sí hay pruebas para proyecto con tareas, proyecto vacío y proyecto inexistente.
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-Veredicto: APROBADO
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md----
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-
C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\revision.md-<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\unit\\ProjectSummaryServiceTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java`

<details>
<summary>62 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Project;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.ProjectRepository;
import com.taskflow.repository.TaskRepository;
import com.taskflow.repository.UserRepository;
import com.taskflow.service.ProjectService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDate;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class ProjectSummaryServiceTest {

    @Mock
    private ProjectRepository projectRepository;

    @Mock
    private TaskRepository taskRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private ProjectService service;

    private final Project proyecto = new Project(2L, "App Móvil", "d", 1L, null);

    @Test
    void resumen_cuentaEstadosYVencidas() throws TaskValidationException {
        when(taskRepository.findByProjectId(2L)).thenReturn(List.of(
                tarea(1L, TaskStatus.TODO, LocalDate.now().minusDays(1)),
                tarea(2L, TaskStatus.IN_PROGRESS, null),
                tarea(3L, TaskStatus.IN_PROGRESS, null),
                tarea(4L, TaskStatus.DONE, LocalDate.now().minusDays(1))));

        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
        byStatus.put(TaskStatus.TODO, 1L);
        byStatus.put(TaskStatus.IN_PROGRESS, 2L);
        byStatus.put(TaskStatus.DONE, 1L);
        assertEquals(new ProjectSummaryResponse(2L, "App Móvil", 4, byStatus, 1),
                service.resumen(proyecto));
    }

    @Test
    void resumen_proyectoSinTareas_todosLosConteosEnCero() {
        when(taskRepository.findByProjectId(2L)).thenReturn(List.of());

        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
        byStatus.put(TaskStatus.TODO, 0L);
        byStatus.put(TaskStatus.IN_PROGRESS, 0L);
        byStatus.put(TaskStatus.DONE, 0L);
        assertEquals(new ProjectSummaryResponse(2L, "App Móvil", 0, byStatus, 0),
                service.resumen(proyecto));
    }

    private Task tarea(Long id, TaskStatus status, LocalDate dueDate) throws TaskValidationException {
        return new Task(id, "Tarea " + id, "d", status, Priority.MED, 2L, 1L, dueDate);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\slice\\ProjectSummaryControllerTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java`

<details>
<summary>59 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.ProjectController;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.model.Project;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.EnumMap;
import java.util.Map;
import java.util.Optional;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(ProjectController.class)
@AutoConfigureMockMvc(addFilters = false)
class ProjectSummaryControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void getSummary_existente_devuelve200ConCadaCampo() throws Exception {
        when(projectService.buscarPorId(2L))
                .thenReturn(Optional.of(new Project(2L, "App Móvil", "d", 1L, null)));
        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
        byStatus.put(TaskStatus.TODO, 1L);
        byStatus.put(TaskStatus.IN_PROGRESS, 2L);
        byStatus.put(TaskStatus.DONE, 1L);
        when(projectService.resumen(any(Project.class)))
                .thenReturn(new ProjectSummaryResponse(2L, "App Móvil", 4, byStatus, 1));

        mockMvc.perform(get("/projects/2/summary"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.projectId").value(2))
                .andExpect(jsonPath("$.projectName").value("App Móvil"))
                .andExpect(jsonPath("$.totalTasks").value(4))
                .andExpect(jsonPath("$.byStatus.TODO").value(1))
                .andExpect(jsonPath("$.byStatus.IN_PROGRESS").value(2))
                .andExpect(jsonPath("$.byStatus.DONE").value(1))
                .andExpect(jsonPath("$.overdue").value(1));
    }

    @Test
    void getSummary_proyectoInexistente_devuelve404() throws Exception {
        when(projectService.buscarPorId(99L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/projects/99/summary"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.status").value(404));
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `glob`

**src/test/java/com/taskflow/\*\*/\*Test.java**

`"src/test/java/com/taskflow/**/*Test.java"`

<details>
<summary>13 matches</summary>

```
.\src\test\java\com\taskflow\integration\FlujoCompletoE2ETest.java
.\src\test\java\com\taskflow\integration\AuthControllerTest.java
.\src\test\java\com\taskflow\integration\InfoControllerTest.java
.\src\test\java\com\taskflow\integration\SecurityRulesTest.java
.\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java
.\src\test\java\com\taskflow\slice\ProjectControllerTest.java
.\src\test\java\com\taskflow\slice\TaskControllerTest.java
.\src\test\java\com\taskflow\slice\TaskRepositoryTest.java
.\src\test\java\com\taskflow\unit\TaskServiceTest.java
.\src\test\java\com\taskflow\unit\TaskValidationTest.java
.\src\test\java\com\taskflow\unit\ReportServiceTest.java
.\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `rg`

**@SpringBootTest|@WithMockUser|unauthorized|unauthenticated|JwtAuthenticationFilter|/projects/.\*/summary|DataSeeder|profile**

`"@SpringBootTest|@WithMockUser|unauthorized|unauthenticated|JwtAuthenticationFilter|/projects/.*/summary|DataSeeder|profile" in *.java (src\test\java)`

<details>
<summary>31 matches</summary>

```
[grep content: 22 matches across 9 file(s) under C:/Users/contr/taskflow-copilot-JErnestDev/src/test/java/com/taskflow; delimited groups]

slice/TaskRepositoryTest.java:  * datasource), Hibernate y TestEntityManager. NO carga el DataSeeder ni los @Service: la BD empieza

integration/InfoControllerTest.java (2 match(es)):
    * @SpringBootTest + MockMvc, perfil test (H2 en memoria). Se escribe PRIMERO, con la expectativa
   @SpringBootTest

slice/TaskControllerTest.java (5 match(es)):
   import com.taskflow.security.JwtAuthenticationFilter;
    * TaskControllerTest — SLICE web. El CRUD no necesita un @SpringBootTest lento: le basta
    * Tropiezo típico: el slice ESCANEA los Filter @Component, y JwtAuthenticationFilter arrastra
    * @MockitoBean JwtAuthenticationFilter (se mockea el filtro para que el slice no cargue sus dependencias).
       private JwtAuthenticationFilter jwtAuthenticationFilter;

integration/FlujoCompletoE2ETest.java (2 match(es)):
    * FlujoCompletoE2ETest — el test de INTEGRACIÓN de verdad. @SpringBootTest levanta TODO el contexto
   @SpringBootTest

integration/AuthControllerTest.java (2 match(es)):
    * seguridad + JPA + advice reales; por eso VIVEN en integration/. @SpringBootTest + MockMvc, perfil
   @SpringBootTest

integration/TaskflowApiApplicationTests.java: @SpringBootTest

slice/ProjectSummaryControllerTest.java (4 match(es)):
   import com.taskflow.security.JwtAuthenticationFilter;
       private JwtAuthenticationFilter jwtAuthenticationFilter;
           mockMvc.perform(get("/projects/2/summary"))
           mockMvc.perform(get("/projects/99/summary"))

integration/SecurityRulesTest.java (2 match(es)):
    * @WithMockUser porque brincaría el filtro JWT, justo la pieza que se quiere probar.
   @SpringBootTest

slice/ProjectControllerTest.java (3 match(es)):
   import com.taskflow.security.JwtAuthenticationFilter;
    * así que aquí se inyecta el principal directo en el request con .principal(...). (@WithMockUser sería
       private JwtAuthenticationFilter jwtAuthenticationFilter;

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `glob`

**src/main/java/com/taskflow/\*\*/\*Seeder\***

`"src/main/java/com/taskflow/**/*Seeder*"`

```
.\src\main\java\com\taskflow\config\DataSeeder.java

[cost: 1% used · $0.30 left]
```


---

<sub>10s</sub>

### `glob`

**src/test/resources/\***

`"src/test/resources/*"`

```
No files matched the pattern.

[cost: 1% used · $0.30 left]
```


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\integration\\SecurityRulesTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\integration\SecurityRulesTest.java`

<details>
<summary>95 lines</summary>

```
package com.taskflow.integration;

import com.jayway.jsonpath.JsonPath;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/**
 * SecurityRulesTest — INTEGRACIÓN: la seguridad se prueba DONDE VIVE (decisión de diseño: el
 * slice NO prueba seguridad — la prueba el contexto completo con token real). Patrón: TOKEN
 * REAL en el setup (login vía MockMvc contra los usuarios semilla) con el helper tokenDe. NO se usa
 * @WithMockUser porque brincaría el filtro JWT, justo la pieza que se quiere probar.
 *
 * Cierra la tabla 401 vs 403 con evidencia (sin token 401; con token 200; luis no-owner 403; owner/admin
 * 204), más un parametrizado de rutas protegidas sin token.
 */
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class SecurityRulesTest {

    @Autowired
    private MockMvc mockMvc;

    /** Helper: login real contra un usuario semilla; devuelve su JWT. */
    private String tokenDe(String username, String password) throws Exception {
        String body = """
                { "username": "%s", "password": "%s" }
                """.formatted(username, password);
        String json = mockMvc.perform(post("/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(body))
                .andExpect(status().isOk())
                .andReturn().getResponse().getContentAsString();
        return JsonPath.read(json, "$.token");
    }

    /**
     * Rutas protegidas SIN token -> 401, en un solo parametrizado. Cada ruta
     * es un test independiente en el reporte; añadir una ruta protegida = añadir un string, no un método.
     */
    @ParameterizedTest(name = "GET {0} sin token → 401")
    @ValueSource(strings = {"/projects", "/tasks", "/projects/1/tasks"})
    void rutaProtegida_sinToken_devuelve401(String ruta) throws Exception {
        mockMvc.perform(get(ruta))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void getProjects_conTokenDeAna_devuelve200() throws Exception {
        String token = tokenDe("ana", "ana123");
        mockMvc.perform(get("/projects").header("Authorization", "Bearer " + token))
                .andExpect(status().isOk());
    }

    @Test
    void deleteProject_comoLuisNoOwner_devuelve403() throws Exception {
        // luis (USER) no es owner del proyecto 1 (es de ana) ni ADMIN -> 403 (NO 401: la API sabe quién es).
        String token = tokenDe("luis", "luis123");
        mockMvc.perform(delete("/projects/1").header("Authorization", "Bearer " + token))
                .andExpect(status().isForbidden());
    }

    @Test
    void deleteProject_comoAnaOwner_devuelve204() throws Exception {
        String token = tokenDe("ana", "ana123");
        mockMvc.perform(delete("/projects/1").header("Authorization", "Bearer " + token))
                .andExpect(status().isNoContent());
    }

    @Test
    void deleteProject_comoAdmin_devuelve204() throws Exception {
        String token = tokenDe("admin", "admin123");
        mockMvc.perform(delete("/projects/1").header("Authorization", "Bearer " + token))
                .andExpect(status().isNoContent());
    }

    /**
     * Token MANIPULADO: se altera un carácter de la firma. El parser lanza DENTRO del filtro
     * JWT; el try/catch del filtro responde 401 (no 500).
     */
    @Test
    void getProjects_conTokenManipulado_devuelve401() throws Exception {
        String token = tokenDe("ana", "ana123");
        String[] parts = token.split("\\.");
        char[] firma = parts[2].toCharArray();
        firma[0] = (firma[0] == 'A') ? 'B' : 'A';
        String manipulado = parts[0] + "." + parts[1] + "." + new String(firma);
        mockMvc.perform(get("/projects").header("Authorization", "Bearer " + manipulado))
                .andExpect(status().isUnauthorized());
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\integration\\InfoControllerTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\integration\InfoControllerTest.java`

<details>
<summary>38 lines</summary>

```
package com.taskflow.integration;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/**
 * InfoControllerTest — /info es PÚBLICO y dice qué versión corre.
 *
 * Es de INTEGRACIÓN a propósito (contexto completo con la cadena de seguridad REAL), no un slice: lo
 * que se prueba NO es el JSON, es que /info sea PÚBLICO. Mismo patrón que AuthControllerTest:
 * @SpringBootTest + MockMvc, perfil test (H2 en memoria). Se escribe PRIMERO, con la expectativa
 * "200 SIN token"; sin la línea permitAll("/info") en SecurityConfig el endpoint hereda
 * anyRequest().authenticated() y responde 401 -> el test ROJO obliga a añadir el permitAll (TDD
 * relámpago). Con la línea puesta: verde.
 *
 * Sin @Transactional: /info no toca la BD, no hay estado que revertir.
 */
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class InfoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void getInfo_sinToken_devuelve200ConAppYVersion() throws Exception {
        // SIN header Authorization: /info debe ser público (permitAll). Si falta la regla -> 401 y el test cae.
        mockMvc.perform(get("/info"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.app").value("taskflow-api"))
                .andExpect(jsonPath("$.version").value("3.0.0"));   // el assert sigue a la versión del controller
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\integration\\AuthControllerTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\integration\AuthControllerTest.java`

<details>
<summary>89 lines</summary>

```
package com.taskflow.integration;

import com.taskflow.model.User;
import com.taskflow.repository.UserRepository;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.hamcrest.Matchers.matchesPattern;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/**
 * AuthControllerTest — INTEGRACIÓN (register/login sobre el contexto completo). SON integración: tocan
 * seguridad + JPA + advice reales; por eso VIVEN en integration/. @SpringBootTest + MockMvc, perfil
 * test (H2 en memoria), @Transactional.
 */
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class AuthControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @Test
    void register_usuarioNuevo_devuelve201HasheaYNoDevuelvePassword() throws Exception {
        String body = """
                {
                  "username": "carla",
                  "email": "carla@taskflow.dev",
                  "password": "carla123"
                }
                """;

        mockMvc.perform(post("/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(body))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.username").value("carla"))
                .andExpect(jsonPath("$.role").value("USER"))
                .andExpect(jsonPath("$.passwordHash").doesNotExist());

        User guardado = userRepository.findByUsername("carla").orElseThrow();
        assertThat(guardado.getPasswordHash()).startsWith("$2");
        assertThat(guardado.getPasswordHash()).isNotEqualTo("carla123");
    }

    @Test
    void register_usernameDuplicado_devuelve409() throws Exception {
        String body = """
                {
                  "username": "ana",
                  "email": "otra-ana@taskflow.dev",
                  "password": "otro-pass"
                }
                """;

        mockMvc.perform(post("/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(body))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.status").value(409));
    }

    @Test
    void login_credencialesValidas_devuelve200ConToken() throws Exception {
        String body = """
                { "username": "ana", "password": "ana123" }
                """;

        mockMvc.perform(post("/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(body))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.token").value(matchesPattern("[^.]+\\.[^.]+\\.[^.]+")));
    }

    @Test
    void login_passwordMalo_devuelve401() throws Exception {
        String body = """
                { "username": "ana", "password": "password-incorrecto" }
                """;

        mockMvc.perform(post("/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(body))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.status").value(401));
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\config\\DataSeeder.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\DataSeeder.java`

<details>
<summary>117 lines</summary>

```
package com.taskflow.config;

import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Project;
import com.taskflow.model.Role;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.model.User;
import com.taskflow.repository.ProjectRepository;
import com.taskflow.repository.TaskRepository;
import com.taskflow.repository.UserRepository;
import org.springframework.boot.CommandLineRunner;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;

import java.time.LocalDate;

/**
 * DataSeeder — la semilla del proyecto. Escribe en la BD (H2 archivo en runtime) a través de los
 * repositorios JPA, condicionada a count()==0 (con ddl-auto=update los datos SOBREVIVEN al reinicio;
 * sembrar en cada arranque duplicaría todo).
 *
 * Los usuarios llevan passwordHash. Decisión de diseño:
 * sembrar con el PasswordEncoder INYECTADO (no data.sql con hashes a mano) — hashes siempre válidos y
 * el código DOCUMENTA los passwords de prueba. El mismo password produce hashes DISTINTOS cada vez
 * (salt) -> se verifica con matches(), jamás comparando strings.
 *
 * Usuarios semilla (los usan los tests y la colección de Postman):
 *   ana   / ana123   / USER  (id 1) — owner del proyecto 1
 *   luis  / luis123  / USER  (id 2) — owner del proyecto 2 (App Movil), NO del 1 -> por eso es el
 *                                    protagonista del 403: borrar el proyecto 1, que es de ana
 *   admin / admin123 / ADMIN (id 3) — puede borrar cualquier proyecto
 * El proyecto 1 tiene ownerId = ana (id 1), la base de la regla "solo owner o ADMIN borra el proyecto".
 *
 * IMPORTANTE al cambiar una entidad (p.ej. añadir a User una columna como password_hash): con ddl-auto=update, borra
 * data/*.mv.db y deja que este seeder resiembre — si no, la columna vieja no cuadra.
 *
 * IDs por orden de inserción en BD fresca: users ana(1)/luis(2)/admin(3); projects 1..3; tasks 1..9.
 * El ORDEN users -> projects -> tasks lo OBLIGA la FK task.project_id.
 */
@Component
public class DataSeeder implements CommandLineRunner {

    private final UserRepository userRepository;
    private final ProjectRepository projectRepository;
    private final TaskRepository taskRepository;
    private final PasswordEncoder passwordEncoder;   // para hashear los passwords semilla

    public DataSeeder(UserRepository userRepository, ProjectRepository projectRepository,
                      TaskRepository taskRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.projectRepository = projectRepository;
        this.taskRepository = taskRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    public void run(String... args) {
        if (taskRepository.count() > 0) {
            return;   // ya hay datos (arranque posterior con ddl-auto=update): no re-sembrar
        }
        try {
            sembrarUsuarios();
            sembrarProyectos();
            sembrarTareas();
        } catch (TaskValidationException e) {
            // La semilla es válida por construcción: si falla, es un error de programación, no de negocio.
            throw new IllegalStateException("La semilla inicial no pudo construirse: " + e.getMessage(), e);
        }
    }

    /**
     * 3 usuarios semilla con passwordHash (BCrypt vía el encoder inyectado): ana (id 1, USER, owner
     * del proyecto 1), luis (id 2, USER), admin (id 3, ADMIN). En H2 se ve la columna password_hash
     * con prefijo $2a$.
     */
    private void sembrarUsuarios() {
        userRepository.save(new User(null, "ana", passwordEncoder.encode("ana123"),
                "ana@taskflow.dev", Role.USER));      // -> id 1, owner del proyecto 1
        userRepository.save(new User(null, "luis", passwordEncoder.encode("luis123"),
                "luis@taskflow.dev", Role.USER));     // -> id 2, protagonista del 403
        userRepository.save(new User(null, "admin", passwordEncoder.encode("admin123"),
                "admin@taskflow.dev", Role.ADMIN));   // -> id 3, borra cualquier proyecto
    }

    /** 3 proyectos (ids 1..3). El proyecto 1 pertenece a ana (id 1); el 3 se queda SIN tareas. */
    private void sembrarProyectos() {
        projectRepository.save(new Project(null, "Plataforma TaskFlow",
                "El backend REST de TaskFlow", 1L, LocalDate.now().minusDays(30)));    // -> id 1, owner ana
        projectRepository.save(new Project(null, "App Móvil",
                "Cliente móvil que consume la API", 2L, LocalDate.now().minusDays(20))); // -> id 2, owner luis
        projectRepository.save(new Project(null, "Migración Legacy",
                "Aún sin tareas cargadas", 1L, LocalDate.now().minusDays(5)));           // -> id 3, sin tareas
    }

    /**
     * 9 tareas por el CONSTRUCTOR de rehidratación (id = null -> la BD lo asigna). El orden de
     * inserción fija los ids 1..9. Reparto: proyecto 1 = tareas 1..5; proyecto 2 = tareas 6..9;
     * proyecto 3 = 0. Fechas RELATIVAS a hoy. La tarea 7 es la única VENCIDA; la 6 es la única sin
     * responsable elegible para el 422; DONE = tareas 2 y 8.
     */
    private void sembrarTareas() throws TaskValidationException {
        // --- Proyecto 1: Plataforma TaskFlow (tareas 1..5) ---
        taskRepository.save(new Task(null, "Diseñar esquema de BD", "Tablas projects/tasks/users",
                TaskStatus.TODO, Priority.HIGH, 1L, 1L, LocalDate.now().plusDays(5)));           // id 1
        taskRepository.save(new Task(null, "Configurar Spring Boot", "Initializr + starter-web",
                TaskStatus.DONE, Priority.MED, 1L, 1L, LocalDate.now().minusDays(2)));           // id 2 (DONE)
        taskRepository.save(new Task(null, "Endpoint de login", "POST /auth/login con JWT",
                TaskStatus.IN_PROGRESS, Priority.HIGH, 1L, 2L, LocalDate.now().plusDays(3)));    // id 3
        taskRepository.save(new Task(null, "Escribir tests MockMvc", "Capa web con @SpringBootTest",
                TaskStatus.TODO, Priority.MED, 1L, null, LocalDate.now().plusDays(7)));          // id 4 (SIN assignee)
        taskRepository.save(new Task(null, "Optimizar consultas de la API", "Índices y paginación",
                TaskStatus.TODO, Priority.LOW, 1L, 1L, null));                                   // id 5

        // --- Proyecto 2: App Móvil (tareas 6..9) ---
        taskRepository.save(new Task(null, "Publicar en la tienda", "Alta en App Store / Play",
                TaskStatus.TODO, Priority.HIGH, 2L, null, LocalDate.now().plusDays(10)));        // id 6 (SIN assignee -> 422)
        taskRepository.save(new Task(null, "Corregir bug de fechas", "Zona horaria en el cliente",
                TaskStatus.IN_PROGRESS, Priority.LOW, 2L, 2L, LocalDate.now().minusDays(1)));    // id 7 (VENCIDA)
        taskRepository.save(new Task(null, "Integrar pasarela de pago", "Checkout con Stripe",
                TaskStatus.DONE, Priority.HIGH, 2L, 1L, LocalDate.now().minusDays(5)));          // id 8 (DONE)
        taskRepository.save(new Task(null, "Documentar la API con Swagger", "OpenAPI 3",
                TaskStatus.IN_PROGRESS, Priority.MED, 2L, 2L, null));                            // id 9
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `glob`

**src/main/resources/application\***

`"src/main/resources/application*"`

<details>
<summary>5 matches</summary>

```
.\src\main\resources\application-test.yml
.\src\main\resources\application.yml
.\src\main\resources\application-h2.yml
.\src\main\resources\application-docker.yml

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\resources\\application-test.yml.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\resources\application-test.yml`

<details>
<summary>26 lines</summary>

```
# application-test.yml — perfil 'test' (se activa con @ActiveProfiles("test")).
#
# Regla: los tests NO tocan los datos reales. El runtime usa H2 en ARCHIVO
# (data/taskflow.mv.db); los @SpringBootTest usan H2 en MEMORIA, efímera y con esquema fresco, así
# NADA se escribe en el archivo.
#
# ${random.uuid} en el nombre de la BD: cada contexto de Spring (el de los MockMvc y el de contextLoads
# se cachean por separado) recibe una BD en memoria DISTINTA -> no se contaminan entre sí. DB_CLOSE_DELAY=-1
# mantiene viva la BD mientras el contexto exista (aunque el pool cierre conexiones).
#
# NOTA: @DataJpaTest NO usa este perfil — trae su propia BD embebida (auto-reemplazo del datasource).
# Este perfil es para la suite @SpringBootTest (los tests de integration/: MockMvc + contextLoads).
spring:
  datasource:
    url: jdbc:h2:mem:taskflow-test-${random.uuid};DB_CLOSE_DELAY=-1
    username: sa
    password: ""
  jpa:
    hibernate:
      ddl-auto: create-drop   # crea el esquema al arrancar el contexto, lo BORRA al pararlo (efímero)
    show-sql: false           # el log de los tests no se ahoga en SQL
    open-in-view: false
  h2:
    console:
      enabled: false


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\resources\\application.yml.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\resources\application.yml`

<details>
<summary>46 lines</summary>

```
# application.yml — config del proyecto (YAML: jerarquía por INDENTACIÓN de 2 espacios, nunca tabs).
# Bloques: persistencia H2 en ARCHIVO (los datos sobreviven al reinicio) y JWT (secret + expiración).
server:
  port: 8080                 # el puerto donde escucha Tomcat

spring:
  application:
    name: taskflow-api
  main:
    banner-mode: "off"       # sin el banner ASCII de Spring al arrancar (log más limpio)

  # ---- Virtual threads (Java 21 / Loom) ----
  # Con UNA línea, el pool de Tomcat deja de atarse a threads del SO (1 request = 1 virtual thread
  # barato). Resuelve "muchos requests que solo esperan I/O" SIN reescribir
  # a WebFlux — el código imperativo queda INTACTO. NO resuelve backpressure/streaming (eso sigue siendo
  # territorio reactivo). Se deja COMENTADO a propósito: v3.0 corre sin él; para probarlo, descomenta
  # las tres líneas de abajo.
  # threads:
  #   virtual:
  #     enabled: true

  # ---- Persistencia ----
  datasource:
    # H2 en ARCHIVO: la BD es el archivo ./data/taskflow.mv.db (ruta relativa al working directory).
    # La consola H2 usa ESTA URL, letra por letra (con otra, abre una BD vacía distinta).
    url: jdbc:h2:file:./data/taskflow
    username: sa
    password: ""
  jpa:
    hibernate:
      ddl-auto: update       # dev local: ajusta el esquema sin borrar datos. Si cambias una entidad
                             # (p. ej. User gana password_hash) -> borra data/*.mv.db y deja resembrar.
    show-sql: true           # el SQL generado se LEE, no se ignora
    open-in-view: false      # la sesión JPA NO vive durante todo el request -> DTOs siempre.
  h2:
    console:
      enabled: true          # consola web SQL en /h2-console (útil para ver la columna password_hash)
      path: /h2-console

# ---- Seguridad JWT ----
# El JwtService lee estas dos claves.
jwt:
  # Secret de 64 chars (>= 256 bits): HS256 lo exige o lanza WeakKeyException.
  # EN PRODUCCIÓN esto NUNCA se commitea: va en una VARIABLE DE ENTORNO (12-factor; así lo hace el
  # perfil docker con JWT_SECRET). Aquí en claro, a propósito, para que el arranque local no pida nada.
  secret: "cambiame-en-produccion-taskflow-jwt-secret-de-64-caracteres-min!"
  # Vigencia del token en milisegundos: 3600000 = 1 hora. (Para ver un ExpiredJwtException a propósito,
  # bájalo a 60000 = 60 s.)
  expiration-ms: 3600000


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\controller\\ProjectController.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java`

<details>
<summary>134 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.ProjectRequest;
import com.taskflow.dto.ProjectResponse;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.dto.TaskResponse;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.mapper.ProjectMapper;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Project;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.service.ProjectService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

/**
 * ProjectController — la puerta HTTP de los proyectos: CRUD completo, en DTOs
 * (ProjectRequest / ProjectResponse); las tareas de un proyecto salen como TaskResponse.
 *
 * Repetición deliberada del patrón de TaskController: mismos gestos (201 + Location, @Valid, 404 vía
 * orElseThrow -> advice). Con el lado Project queda completa la tabla de endpoints de la API (menos /auth/*).
 */
@RestController
@Tag(name = "Projects", description = "CRUD de proyectos y sus tareas. Borrar un proyecto arrastra sus tareas (cascada).")
public class ProjectController {

    private final ProjectService projectService;

    public ProjectController(ProjectService projectService) {
        this.projectService = projectService;
    }

    /** GET /projects — todos los proyectos como ProjectResponse. */
    @Operation(summary = "Lista todos los proyectos",
            description = "Devuelve todos los proyectos como ProjectResponse (lista vacía si no hay ninguno).")
    @GetMapping("/projects")
    public List<ProjectResponse> getProjects() {
        return projectService.listar().stream()
                .map(ProjectMapper::aResponse)
                .toList();
    }

    /** GET /projects/{id} — 200 con ProjectResponse; 404 uniforme si no existe. */
    @Operation(summary = "Obtiene un proyecto por id",
            description = "200 con el ProjectResponse; 404 uniforme si el id no existe.")
    @GetMapping("/projects/{id}")
    public ProjectResponse getProject(@PathVariable("id") Long id) {
        Project proyecto = projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        return ProjectMapper.aResponse(proyecto);
    }

    /**
     * GET /projects/{id}/tasks — las tareas de un proyecto como TaskResponse. Distinción clave:
     * proyecto inexistente -> 404 (orElseThrow); proyecto sin tareas -> 200 con []. El filtro
     * ?status= es opcional (mismo enum que /tasks). Delega en ProjectService.tareasDe.
     */
    @Operation(summary = "Lista las tareas de un proyecto",
            description = "Tareas del proyecto como TaskResponse; 404 si el proyecto no existe, 200 con [] si no tiene tareas. Filtro opcional ?status=.")
    @GetMapping("/projects/{id}/tasks")
    public List<TaskResponse> getTareasDeProyecto(
            @PathVariable("id") Long id,
            @RequestParam(name = "status", required = false) TaskStatus status) {   // status: opcional
        projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        List<Task> tareas = projectService.tareasDe(id);
        if (status != null) {                          // filtro opcional por estado
            tareas = tareas.stream().filter(t -> t.getStatus() == status).toList();
        }
        return tareas.stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /projects/{id}/summary — resumen de tareas; 404 uniforme si el proyecto no existe. */
    @Operation(summary = "Resume las tareas de un proyecto",
            description = "Devuelve el total, el conteo por estado y las tareas vencidas; 404 si el proyecto no existe.")
    @GetMapping("/projects/{id}/summary")
    public ProjectSummaryResponse getSummary(@PathVariable("id") Long id) {
        Project proyecto = projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        return projectService.resumen(proyecto);
    }

    /**
     * POST /projects — 201 + Location a /projects/{id}. @Valid dispara Bean Validation (400 si falla).
     * El owner sale del JWT — el Authentication (inyectado por Spring Security) trae el username
     * del token; el service lo resuelve a ownerId. El dueño es QUIEN crea, no una constante.
     */
    @Operation(summary = "Crea un proyecto",
            description = "El owner se toma del usuario autenticado (el username del JWT).")
    @PostMapping("/projects")
    public ResponseEntity<ProjectResponse> createProject(@Valid @RequestBody ProjectRequest request,
                                                         Authentication authentication) {
        Project creado = projectService.crear(request, authentication.getName());
        URI location = ServletUriComponentsBuilder.fromCurrentContextPath()
                .path("/projects/{id}")
                .buildAndExpand(creado.getId())
                .toUri();
        return ResponseEntity.created(location).body(ProjectMapper.aResponse(creado));
    }

    /** PUT /projects/{id} — reemplazo COMPLETO. 200 con ProjectResponse; 404 si no existe. */
    @Operation(summary = "Reemplaza un proyecto",
            description = "Conserva id, owner y createdAt; name y description vienen del cuerpo.")
    @PutMapping("/projects/{id}")
    public ProjectResponse updateProject(@PathVariable("id") Long id,
                                         @Valid @RequestBody ProjectRequest request) {
        Project actualizado = projectService.reemplazar(id, request);
        return ProjectMapper.aResponse(actualizado);
    }

    /**
     * DELETE /projects/{id} — 204 No Content; 404 si no existe. Borra en cascada las tareas del
     * proyecto (regla "no Task sin Project").
     *
     * La regla de negocio, aplicada: @PreAuthorize se evalúa ANTES del método: pasa si el
     * usuario es ADMIN o es el owner del proyecto (bean @projectSecurity, data-driven). Un USER que no
     * es owner -> 403 (la API SÍ sabe quién es, por eso 403 y no 401). Proyecto inexistente ->
     * esOwner devuelve true a propósito para que hable el 404 del servicio.
     */
    @Operation(summary = "Borra un proyecto y sus tareas",
            description = "Solo ADMIN o el owner. Un USER no-owner recibe 403.")
    @PreAuthorize("hasRole('ADMIN') or @projectSecurity.esOwner(#id, authentication.name)")
    @DeleteMapping("/projects/{id}")
    public ResponseEntity<Void> deleteProject(@PathVariable("id") Long id) {
        projectService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `rg`

**ProjectSummaryResponse|resumen\\(**

`"ProjectSummaryResponse|resumen\(" in *.java (src\main\java)`

<details>
<summary>60 matches</summary>

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-package com.taskflow.service;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-import com.taskflow.dto.ProjectRequest;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java:import com.taskflow.dto.ProjectSummaryResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-import com.taskflow.exception.ProjectNotFoundException;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-import com.taskflow.model.Project;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-import com.taskflow.model.Task;
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-    }
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-    /** Resume por estado y vencimiento las tareas de un proyecto ya encontrado. */
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java:    public ProjectSummaryResponse resumen(Project proyecto) {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-        List<Task> tareas = taskRepository.findByProjectId(proyecto.getId());
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java-        for (TaskStatus status : TaskStatus.values()) {
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-package com.taskflow.mapper;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-import com.taskflow.dto.ProjectResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java:import com.taskflow.dto.ProjectSummaryResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-import com.taskflow.model.Project;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-import com.taskflow.model.TaskStatus;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-    }
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-    /** Conteos del proyecto -> DTO de salida del resumen. */
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java:    public static ProjectSummaryResponse aResumen(Long projectId, String projectName, long totalTasks,
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-                                                   Map<TaskStatus, Long> byStatus, long overdue) {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java:        return new ProjectSummaryResponse(projectId, projectName, totalTasks, byStatus, overdue);
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-    }
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java-}
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-import com.taskflow.dto.ProjectRequest;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-import com.taskflow.dto.ProjectResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java:import com.taskflow.dto.ProjectSummaryResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-import com.taskflow.dto.TaskResponse;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-import com.taskflow.exception.ProjectNotFoundException;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-import com.taskflow.mapper.ProjectMapper;
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-    @Operation(summary = "Resume las tareas de un proyecto",
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-            description = "Devuelve el total, el conteo por estado y las tareas vencidas; 404 si el proyecto no existe.")
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-    @GetMapping("/projects/{id}/summary")
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java:    public ProjectSummaryResponse getSummary(@PathVariable("id") Long id) {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-        Project proyecto = projectService.buscarPorId(id)
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-                .orElseThrow(() -> new ProjectNotFoundException(id));
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java:        return projectService.resumen(proyecto);
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-    }
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java-    /**
--
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-import java.util.Map;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java:public record ProjectSummaryResponse(
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-        Long projectId,
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-        String projectName,
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java-        long totalTasks,

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>25s</sub>

### `apply_patch`

<details>
<summary>Arguments</summary>

```json
"*** Begin Patch\n*** Add File: src/test/java/com/taskflow/integration/ProjectSummaryApiTest.java\n+package com.taskflow.integration;\n+\n+import com.jayway.jsonpath.JsonPath;\n+import org.junit.jupiter.params.ParameterizedTest;\n+import org.junit.jupiter.params.provider.Arguments;\n+import org.junit.jupiter.params.provider.MethodSource;\n+import org.junit.jupiter.api.Test;\n+import org.springframework.beans.factory.annotation.Autowired;\n+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;\n+import org.springframework.boot.test.context.SpringBootTest;\n+import org.springframework.http.MediaType;\n+import org.springframework.test.context.ActiveProfiles;\n+import org.springframework.test.web.servlet.MockMvc;\n+\n+import java.util.stream.Stream;\n+\n+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;\n+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;\n+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;\n+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;\n+\n+@SpringBootTest\n+@AutoConfigureMockMvc\n+@ActiveProfiles(\"test\")\n+class ProjectSummaryApiTest {\n+\n+    @Autowired\n+    private MockMvc mockMvc;\n+\n+    @Test\n+    void getSummary_sinToken_devuelve401() throws Exception {\n+        mockMvc.perform(get(\"/projects/1/summary\"))\n+                .andExpect(status().isUnauthorized());\n+    }\n+\n+    @ParameterizedTest\n+    @MethodSource(\"resumenesDeSemilla\")\n+    void getSummary_conTokenDeAna_devuelveValoresDeSemilla(\n+            long projectId, String projectName, int totalTasks,\n+            int todo, int inProgress, int done, int overdue) throws Exception {\n+        String token = tokenDe(\"ana\", \"ana123\");\n+\n+        mockMvc.perform(get(\"/projects/{id}/summary\", projectId)\n+                        .header(\"Authorization\", \"Bearer \" + token))\n+                .andExpect(status().isOk())\n+                .andExpect(jsonPath(\"$.projectId\").value(projectId))\n+                .andExpect(jsonPath(\"$.projectName\").value(projectName))\n+                .andExpect(jsonPath(\"$.totalTasks\").value(totalTasks))\n+                .andExpect(jsonPath(\"$.byStatus.TODO\").value(todo))\n+                .andExpect(jsonPath(\"$.byStatus.IN_PROGRESS\").value(inProgress))\n+                .andExpect(jsonPath(\"$.byStatus.DONE\").value(done))\n+                .andExpect(jsonPath(\"$.overdue\").value(overdue));\n+    }\n+\n+    private static Stream<Arguments> resumenesDeSemilla() {\n+        return Stream.of(\n+                Arguments.of(1L, \"Plataforma TaskFlow\", 5, 3, 1, 1, 0),\n+                Arguments.of(2L, \"App Móvil\", 4, 1, 2, 1, 1),\n+                Arguments.of(3L, \"Migración Legacy\", 0, 0, 0, 0, 0));\n+    }\n+\n+    private String tokenDe(String username, String password) throws Exception {\n+        String body = \"\"\"\n+                { \"username\": \"%s\", \"password\": \"%s\" }\n+                \"\"\".formatted(username, password);\n+        String json = mockMvc.perform(post(\"/auth/login\")\n+                        .contentType(MediaType.APPLICATION_JSON)\n+                        .content(body))\n+                .andExpect(status().isOk())\n+                .andReturn().getResponse().getContentAsString();\n+        return JsonPath.read(json, \"$.token\");\n+    }\n+}\n*** End Patch\n"
```

</details>

```
Added 1 file(s): C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\integration\ProjectSummaryApiTest.java

[cost: 2% used · $0.29 left]
```


---

<sub>51s</sub>

### `powershell`

**Ejecuta la suite de pruebas Maven**

<details>
<summary>Arguments</summary>

```json
{
  "command": "mvn -q test",
  "description": "Ejecuta la suite de pruebas Maven",
  "initial_wait": 180,
  "mode": "sync"
}
```

</details>

<details>
<summary>7 lines</summary>

```
Output too large to read at once (29.8 KB). Saved to: C:\Users\contr\AppData\Local\Temp\1796836796067-copilot-tool-output-44124-3857e57a-2412-4dcb-8ec7-d1f3ed16e16a.txt
Consider using tools like rg (for searching), head/tail (for viewing start/end), view with view_range (for specific sections), or jq (for JSON) to examine portions of the output.

Preview (first 500 chars):
11:19:41.043 [main] INFO org.springframework.test.context.support.AnnotationConfigContextLoaderUtils -- Could not detect default configuration classes for test class [com.taskflow.integration.AuthControllerTest]: AuthControllerTest does not declare any static, non-private, non-final, nested classes annotated with @Configuration.
11:19:41.327 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper -- Found @SpringBootConfiguration com.taskflow.TaskflowApiApplication fo
<shellId: 0 completed with exit code 0>

[cost: 2% used · $0.29 left]
```

</details>


---

<sub>54s</sub>

### Copilot

Añadí `ProjectSummaryApiTest`: `getSummary_sinToken_devuelve401` verifica el 401 sin token, y `getSummary_conTokenDeAna_devuelveValoresDeSemilla` comprueba los valores esperados para los proyectos 1, 2 y 3.

`mvn -q test` pasó.

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
