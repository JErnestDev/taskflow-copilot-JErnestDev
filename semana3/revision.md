# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `424c7dde-6369-41d4-a09d-1d54f4202a6f`  
> - **Started:** 9/12/2026, 5:02:48 p.m.  
> - **Duration:** 31s  
> - **Exported:** 9/12/2026, 5:03:20 p.m.  

---

<sub>3s</sub>

### Warning

MCP servers: 1 still pending (taskflow). Open /mcp for details.

---

<sub>3s</sub>

### User

Revisa semana3/proyecto-final.diff contra la especificación specs/progress.md.

---

<sub>5s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\semana3\\proyecto-final.diff.**

`C:\Users\contr\taskflow-copilot-JErnestDev\semana3\proyecto-final.diff`

<details>
<summary>254 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/ReportController.java b/src/main/java/com/taskflow/controller/ReportController.java
new file mode 100644
index 0000000..e177408
--- /dev/null
+++ b/src/main/java/com/taskflow/controller/ReportController.java
@@ -0,0 +1,30 @@
+package com.taskflow.controller;
+
+import com.taskflow.dto.ProjectProgressResponse;
+import com.taskflow.service.ProjectService;
+import io.swagger.v3.oas.annotations.Operation;
+import io.swagger.v3.oas.annotations.tags.Tag;
+import org.springframework.web.bind.annotation.GetMapping;
+import org.springframework.web.bind.annotation.RestController;
+
+import java.util.List;
+
+/** Endpoints de reportes. */
+@RestController
+@Tag(name = "Reports", description = "Reportes de avance de los proyectos.")
+public class ReportController {
+
+    private final ProjectService projectService;
+
+    public ReportController(ProjectService projectService) {
+        this.projectService = projectService;
+    }
+
+    /** GET /reports/progress — avance de todos los proyectos. */
+    @Operation(summary = "Muestra el avance de los proyectos",
+            description = "Devuelve el total de tareas, las tareas terminadas y el porcentaje completado de cada proyecto.")
+    @GetMapping("/reports/progress")
+    public List<ProjectProgressResponse> getProgress() {
+        return projectService.progresoPorProyecto();
+    }
+}
diff --git a/src/main/java/com/taskflow/dto/ProjectProgressResponse.java b/src/main/java/com/taskflow/dto/ProjectProgressResponse.java
new file mode 100644
index 0000000..4c64774
--- /dev/null
+++ b/src/main/java/com/taskflow/dto/ProjectProgressResponse.java
@@ -0,0 +1,13 @@
+package com.taskflow.dto;
+
+/**
+ * Avance de un proyecto: total de tareas, tareas terminadas y porcentaje completado.
+ */
+public record ProjectProgressResponse(
+        Long projectId,
+        String projectName,
+        long totalTasks,
+        long doneTasks,
+        double percentDone
+) {
+}
diff --git a/src/main/java/com/taskflow/mapper/ProjectMapper.java b/src/main/java/com/taskflow/mapper/ProjectMapper.java
index ec75290..13170ae 100644
--- a/src/main/java/com/taskflow/mapper/ProjectMapper.java
+++ b/src/main/java/com/taskflow/mapper/ProjectMapper.java
@@ -1,6 +1,7 @@
 package com.taskflow.mapper;
 
 import com.taskflow.dto.ProjectResponse;
+import com.taskflow.dto.ProjectProgressResponse;
 import com.taskflow.dto.ProjectSummaryResponse;
 import com.taskflow.model.Project;
 import com.taskflow.model.TaskStatus;
@@ -31,4 +32,11 @@ public final class ProjectMapper {
                                                    Map<TaskStatus, Long> byStatus, long overdue) {
         return new ProjectSummaryResponse(projectId, projectName, totalTasks, byStatus, overdue);
     }
+
+    /** Conteos del proyecto -> DTO de salida del progreso. */
+    public static ProjectProgressResponse aProgreso(Project proyecto, long totalTasks, long doneTasks,
+                                                     double percentDone) {
+        return new ProjectProgressResponse(proyecto.getId(), proyecto.getName(),
+                totalTasks, doneTasks, percentDone);
+    }
 }
diff --git a/src/main/java/com/taskflow/service/ProjectService.java b/src/main/java/com/taskflow/service/ProjectService.java
index 34eb53e..dbf8cf3 100644
--- a/src/main/java/com/taskflow/service/ProjectService.java
+++ b/src/main/java/com/taskflow/service/ProjectService.java
@@ -1,5 +1,6 @@
 package com.taskflow.service;
 
+import com.taskflow.dto.ProjectProgressResponse;
 import com.taskflow.dto.ProjectRequest;
 import com.taskflow.dto.ProjectSummaryResponse;
 import com.taskflow.exception.ProjectNotFoundException;
@@ -15,6 +16,7 @@ import org.springframework.security.core.userdetails.UsernameNotFoundException;
 import org.springframework.stereotype.Service;
 
 import java.time.LocalDate;
+import java.util.Comparator;
 import java.util.EnumMap;
 import java.util.List;
 import java.util.Map;
@@ -79,6 +81,24 @@ public class ProjectService {
                 byStatus, overdue);
     }
 
+    /** Avance de todos los proyectos, incluso los que no tienen tareas, ordenados por id. */
+    public List<ProjectProgressResponse> progresoPorProyecto() {
+        return projectRepository.findAll().stream()
+                .sorted(Comparator.comparing(Project::getId))
+                .map(proyecto -> {
+                    List<Task> tareas = taskRepository.findByProjectId(proyecto.getId());
+                    long totalTasks = tareas.size();
+                    long doneTasks = tareas.stream()
+                            .filter(tarea -> tarea.getStatus() == TaskStatus.DONE)
+                            .count();
+                    double percentDone = totalTasks == 0
+                            ? 0.0
+                            : Math.round(doneTasks * 1000.0 / totalTasks) / 10.0;
+                    return ProjectMapper.aProgreso(proyecto, totalTasks, doneTasks, percentDone);
+                })
+                .toList();
+    }
+
     /**
      * Crea un proyecto (POST): el request trae name y description; el ownerId NO es una constante
      * — se resuelve del USERNAME AUTENTICADO (el que puso el JWT en el
diff --git a/src/test/java/com/taskflow/slice/ProgresoProyectosControllerTest.java b/src/test/java/com/taskflow/slice/ProgresoProyectosControllerTest.java
new file mode 100644
index 0000000..aa498ec
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/ProgresoProyectosControllerTest.java
@@ -0,0 +1,54 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.ReportController;
+import com.taskflow.dto.ProjectProgressResponse;
+import com.taskflow.security.JwtAuthenticationFilter;
+import com.taskflow.service.ProjectService;
+import org.junit.jupiter.api.Test;
+import org.springframework.beans.factory.annotation.Autowired;
+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.List;
+
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+/** Slice web de GET /reports/progress: verifica el contrato HTTP. */
+@WebMvcTest(ReportController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class ProgresoProyectosControllerTest {
+
+    @Autowired
+    private MockMvc mockMvc;
+
+    @MockitoBean
+    private ProjectService projectService;
+
+    @MockitoBean
+    private JwtAuthenticationFilter jwtAuthenticationFilter;
+
+    @Test
+    void getProgreso_devuelve200ConCadaCampoDeLosDosPrimerosProyectos() throws Exception {
+        when(projectService.progresoPorProyecto()).thenReturn(List.of(
+                new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
+                new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3)));
+
+        mockMvc.perform(get("/reports/progress"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$[0].projectId").value(1))
+                .andExpect(jsonPath("$[0].projectName").value("Plataforma TaskFlow"))
+                .andExpect(jsonPath("$[0].totalTasks").value(5))
+                .andExpect(jsonPath("$[0].doneTasks").value(1))
+                .andExpect(jsonPath("$[0].percentDone").value(20.0))
+                .andExpect(jsonPath("$[1].projectId").value(2))
+                .andExpect(jsonPath("$[1].projectName").value("App Móvil"))
+                .andExpect(jsonPath("$[1].totalTasks").value(3))
+                .andExpect(jsonPath("$[1].doneTasks").value(1))
+                .andExpect(jsonPath("$[1].percentDone").value(33.3));
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/ProgresoProyectosServiceTest.java b/src/test/java/com/taskflow/unit/ProgresoProyectosServiceTest.java
new file mode 100644
index 0000000..1573944
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/ProgresoProyectosServiceTest.java
@@ -0,0 +1,68 @@
+package com.taskflow.unit;
+
+import com.taskflow.dto.ProjectProgressResponse;
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Project;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.repository.ProjectRepository;
+import com.taskflow.repository.TaskRepository;
+import com.taskflow.repository.UserRepository;
+import com.taskflow.service.ProjectService;
+import org.junit.jupiter.api.Test;
+import org.junit.jupiter.api.extension.ExtendWith;
+import org.mockito.InjectMocks;
+import org.mockito.Mock;
+import org.mockito.junit.jupiter.MockitoExtension;
+
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.mockito.Mockito.when;
+
+/** Unit del avance de proyectos: lógica del servicio sin Spring. */
+@ExtendWith(MockitoExtension.class)
+class ProgresoProyectosServiceTest {
+
+    @Mock
+    private ProjectRepository projectRepository;
+
+    @Mock
+    private TaskRepository taskRepository;
+
+    @Mock
+    private UserRepository userRepository;
+
+    @InjectMocks
+    private ProjectService service;
+
+    @Test
+    void progresoPorProyecto_calculaPorcentajesYOrdenaPorId() throws TaskValidationException {
+        Project proyecto1 = new Project(1L, "Plataforma TaskFlow", "d", 1L, null);
+        Project proyecto2 = new Project(2L, "App Móvil", "d", 1L, null);
+        Project proyecto3 = new Project(3L, "Migración Legacy", "d", 1L, null);
+        when(projectRepository.findAll()).thenReturn(List.of(proyecto3, proyecto1, proyecto2));
+        when(taskRepository.findByProjectId(1L)).thenReturn(List.of(
+                tarea(1L, 1L, TaskStatus.DONE),
+                tarea(2L, 1L, TaskStatus.TODO),
+                tarea(3L, 1L, TaskStatus.TODO),
+                tarea(4L, 1L, TaskStatus.TODO),
+                tarea(5L, 1L, TaskStatus.TODO)));
+        when(taskRepository.findByProjectId(2L)).thenReturn(List.of(
+                tarea(6L, 2L, TaskStatus.DONE),
+                tarea(7L, 2L, TaskStatus.TODO),
+                tarea(8L, 2L, TaskStatus.TODO)));
+        when(taskRepository.findByProjectId(3L)).thenReturn(List.of());
+
+        assertEquals(List.of(
+                new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
+                new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3),
+                new ProjectProgressResponse(3L, "Migración Legacy", 0, 0, 0.0)),
+                service.progresoPorProyecto());
+    }
+
+    private Task tarea(Long id, Long projectId, TaskStatus status) throws TaskValidationException {
+        return new Task(id, "Tarea " + id, "d", status, Priority.MED, projectId, 1L, null);
+    }
+}


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>5s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\specs\\progress.md.**

`C:\Users\contr\taskflow-copilot-JErnestDev\specs\progress.md`

<details>
<summary>78 lines</summary>

````
# Especificación — `GET /reports/progress`

## Qué

Un reporte con el avance de **cada** proyecto: cuántas tareas tiene, cuántas están terminadas y qué
porcentaje representan. Sirve para una pantalla de «cómo vamos» sin pedir las tareas proyecto por
proyecto.

```
GET /reports/progress
Authorization: Bearer <token>
```

## Respuesta 200

```json
[
  { "projectId": 1, "projectName": "Plataforma TaskFlow", "totalTasks": 5, "doneTasks": 1, "percentDone": 20.0 },
  { "projectId": 2, "projectName": "App Móvil",           "totalTasks": 4, "doneTasks": 1, "percentDone": 25.0 },
  { "projectId": 3, "projectName": "Migración Legacy",    "totalTasks": 0, "doneTasks": 0, "percentDone": 0.0 }
]
```

| Campo | Tipo | Qué es |
|---|---|---|
| `projectId` | número | el `id` del proyecto |
| `projectName` | texto | el `name` del proyecto |
| `totalTasks` | número | cuántas tareas tiene el proyecto |
| `doneTasks` | número | cuántas de esas están en `DONE` |
| `percentDone` | número decimal | `doneTasks` entre `totalTasks`, por 100, redondeado a **un decimal** |

## Reglas

1. Aparecen **todos** los proyectos, también los que no tienen tareas.
2. Proyecto sin tareas: `totalTasks` 0, `doneTasks` 0 y `percentDone` **`0.0`**. Nunca `NaN` ni un
   error por dividir entre cero.
3. El porcentaje se calcula en decimal **antes** de dividir (`doneTasks * 100.0 / totalTasks`) y se
   redondea a un decimal: 1 de 3 → `33.3`; 2 de 3 → `66.7`; 1 de 8 → `12.5`. Es la trampa `long/long`
   que ya documenta `ReportService.porcentajeCompletadas()`: con división entera, 1 de 4 da `0`.
4. Orden: por `projectId` ascendente, aunque el repositorio los devuelva en otro orden.
5. Seguridad: cualquier usuario autenticado puede pedirlo (sin token → `401`). No cambies
   `SecurityConfig`.

## Dónde

- DTO de salida nuevo en `com.taskflow.dto`:
  `public record ProjectProgressResponse(Long projectId, String projectName, long totalTasks, long doneTasks, double percentDone)`,
  con su Javadoc.
- Mapper: método nuevo `public static ProjectProgressResponse aProgreso(Project proyecto, long totalTasks, long doneTasks, double percentDone)`
  en `ProjectMapper`.
- Método nuevo en `ProjectService`: `public List<ProjectProgressResponse> progresoPorProyecto()`.
  `ProjectService` ya tiene los dos repositorios que hacen falta (`projectRepository` y
  `taskRepository`): usa `projectRepository.findAll()` y `taskRepository.findByProjectId(Long)`.
  **No agregues métodos a los repositorios.** La cuenta y el redondeo van aquí, no en el controller.
- Controller **nuevo** `ReportController` en `com.taskflow.controller`, con
  `@Tag(name = "Reports", description = …)`, `@GetMapping("/reports/progress")` y `@Operation` en
  español. Recibe `ProjectService` por constructor. Es un controller nuevo, así que ningún slice test
  existente lo conoce y no rompe nada.

## Tests que deben existir al terminar

Los dos en **clases nuevas**:

- **Unit** `src/test/java/com/taskflow/unit/ProgresoProyectosServiceTest.java`, con `@Mock` de
  `ProjectRepository`, `TaskRepository` y `UserRepository` (los tres del constructor de
  `ProjectService`) e `@InjectMocks ProjectService`. Un caso con tres proyectos que el mock devuelve
  en orden `3, 1, 2`:
  - el 1 con 5 tareas y 1 `DONE` → `20.0`;
  - el 2 con 3 tareas y 1 `DONE` → `33.3` (prueba el redondeo);
  - el 3 sin tareas → `0.0`;
  - y la lista sale en orden `1, 2, 3`.
- **Slice** `src/test/java/com/taskflow/slice/ProgresoProyectosControllerTest.java`, con
  `@WebMvcTest(ReportController.class)`, `@AutoConfigureMockMvc(addFilters = false)` y `@MockitoBean`
  de `ProjectService` y `JwtAuthenticationFilter`. Caso: `200` y cada campo del JSON de los dos
  primeros elementos que devuelve el mock (`$[0].projectId`, `$[0].percentDone`, `$[1].totalTasks`…).

## Resultado esperado con la semilla

Con la app recién arrancada con el perfil `h2` y el token de `ana`:

| Petición | Resultado |
|---|---|
| `GET /reports/progress` | `200` con los tres objetos del ejemplo de arriba, en ese orden |
| `PATCH /tasks/1/status` con `{"status": "DONE"}` y luego `GET /reports/progress` | el proyecto 1 pasa a `doneTasks` 2 y `percentDone` `40.0` (la tarea 1 tiene responsable, así que el PATCH responde 200) |
| `GET /reports/progress` sin token | `401` |

## Restricciones para el agente

- No modifiques, borres ni desactives ningún test existente.
- No toques archivos fuera de `ProjectProgressResponse.java` (nuevo), `ProjectMapper.java`,
  `ProjectService.java`, `ReportController.java` (nuevo) y las dos clases de test nuevas.
- Al terminar, `mvn -q test` tiene que pasar completo.

El pull request del proyecto final lleva además `semana3/`, `.github/skills/verificar-taskflow/casos-progress.ps1`
y una línea nueva en `verificar.ps1`. Esos archivos los agregas tú en el proceso (PF-2 a PF-7 de la guía),
no el agente: no cuentan contra esta restricción.


[cost: 0% used · $0.30 left]
````

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\controller\\ReportController.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ReportController.java`

<details>
<summary>25 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.ProjectProgressResponse;
import com.taskflow.service.ProjectService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

/** Endpoints de reportes. */
@RestController
@Tag(name = "Reports", description = "Reportes de avance de los proyectos.")
public class ReportController {

    private final ProjectService projectService;

    public ReportController(ProjectService projectService) {
        this.projectService = projectService;
    }

    /** GET /reports/progress — avance de todos los proyectos. */
    @Operation(summary = "Muestra el avance de los proyectos",
            description = "Devuelve el total de tareas, las tareas terminadas y el porcentaje completado de cada proyecto.")
    @GetMapping("/reports/progress")
    public List<ProjectProgressResponse> getProgress() {
        return projectService.progresoPorProyecto();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\dto\\ProjectProgressResponse.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectProgressResponse.java`

<details>
<summary>13 lines</summary>

```
package com.taskflow.dto;

/**
 * Avance de un proyecto: total de tareas, tareas terminadas y porcentaje completado.
 */
public record ProjectProgressResponse(
        Long projectId,
        String projectName,
        long totalTasks,
        long doneTasks,
        double percentDone
) {
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\mapper\\ProjectMapper.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java`

<details>
<summary>36 lines</summary>

```
package com.taskflow.mapper;

import com.taskflow.dto.ProjectResponse;
import com.taskflow.dto.ProjectProgressResponse;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.model.Project;
import com.taskflow.model.TaskStatus;

import java.util.Map;

/**
 * ProjectMapper — puente DTO &lt;-&gt; dominio del lado Project. Estático, a mano, sin MapStruct.
 *
 * Mapeo trivial: la entidad guarda 'ownerId' directo (no un objeto User), así que aResponse no
 * deriva el id desde un objeto — lee p.getOwnerId() tal cual. Cuando el
 * dominio coincide con el contrato de salida (ProjectResponse con ownerId Long), el mapeo es una línea.
 */
public final class ProjectMapper {

    private ProjectMapper() {
        // no instanciable
    }

    /** Entidad -> DTO de salida. ownerId sale directo del campo (sin puente por objeto). */
    public static ProjectResponse aResponse(Project p) {
        return new ProjectResponse(p.getId(), p.getName(), p.getDescription(),
                p.getOwnerId(), p.getCreatedAt());
    }

    /** Conteos del proyecto -> DTO de salida del resumen. */
    public static ProjectSummaryResponse aResumen(Long projectId, String projectName, long totalTasks,
                                                   Map<TaskStatus, Long> byStatus, long overdue) {
        return new ProjectSummaryResponse(projectId, projectName, totalTasks, byStatus, overdue);
    }

    /** Conteos del proyecto -> DTO de salida del progreso. */
    public static ProjectProgressResponse aProgreso(Project proyecto, long totalTasks, long doneTasks,
                                                     double percentDone) {
        return new ProjectProgressResponse(proyecto.getId(), proyecto.getName(),
                totalTasks, doneTasks, percentDone);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\service\\ProjectService.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java`

<details>
<summary>128 lines</summary>

```
package com.taskflow.service;

import com.taskflow.dto.ProjectProgressResponse;
import com.taskflow.dto.ProjectRequest;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.model.Project;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.mapper.ProjectMapper;
import com.taskflow.model.User;
import com.taskflow.repository.ProjectRepository;
import com.taskflow.repository.TaskRepository;
import com.taskflow.repository.UserRepository;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.Comparator;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

/**
 * ProjectService — la capa de negocio del lado Project. Cero HTTP aquí (el "no existe" se traduce con
 * orElseThrow -> ProjectNotFoundException; el advice le pone el 404).
 *
 * Dos decisiones que se ven aquí:
 *   - Project guarda un ownerId (Long), no un objeto User, así que 'crear' y 'reemplazar' manejan
 *     ese Long. 'crear' construye con id null y la BD asigna el id (IDENTITY).
 *   - 'tareasDe' usa la derived query taskRepository.findByProjectId(id) en vez de filtrar findAll()
 *     con un stream: el filtro lo hace la BD.
 */
@Service
public class ProjectService {

    private final ProjectRepository projectRepository;
    private final TaskRepository taskRepository;
    private final UserRepository userRepository;   // para resolver el owner desde el username del JWT

    public ProjectService(ProjectRepository projectRepository, TaskRepository taskRepository,
                          UserRepository userRepository) {
        this.projectRepository = projectRepository;
        this.taskRepository = taskRepository;
        this.userRepository = userRepository;
    }

    /** Todos los proyectos. */
    public List<Project> listar() {
        return projectRepository.findAll();
    }

    /** Un proyecto por id (el Optional sube tal cual: el controller decide 404 vs 200). */
    public Optional<Project> buscarPorId(Long id) {
        return projectRepository.findById(id);
    }

    /**
     * Las tareas de un proyecto, con la derived query taskRepository.findByProjectId(projectId):
     * el WHERE project_id = ? lo hace
     * la BD (viajan solo las filas del proyecto). "no existe el proyecto" (404) lo decide el
     * controller con buscarPorId; ESTE método, si el proyecto existe pero no tiene tareas, devuelve
     * [] (-> 200 con []). No son lo mismo.
     */
    public List<Task> tareasDe(Long projectId) {
        return taskRepository.findByProjectId(projectId);
    }

    /** Resume por estado y vencimiento las tareas de un proyecto ya encontrado. */
    public ProjectSummaryResponse resumen(Project proyecto) {
        List<Task> tareas = taskRepository.findByProjectId(proyecto.getId());
        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
        for (TaskStatus status : TaskStatus.values()) {
            byStatus.put(status, 0L);
        }
        tareas.forEach(tarea -> byStatus.merge(tarea.getStatus(), 1L, Long::sum));
        long overdue = tareas.stream().filter(Task::estaVencida).count();

        return ProjectMapper.aResumen(proyecto.getId(), proyecto.getName(), tareas.size(),
                byStatus, overdue);
    }

    /** Avance de todos los proyectos, incluso los que no tienen tareas, ordenados por id. */
    public List<ProjectProgressResponse> progresoPorProyecto() {
        return projectRepository.findAll().stream()
                .sorted(Comparator.comparing(Project::getId))
                .map(proyecto -> {
                    List<Task> tareas = taskRepository.findByProjectId(proyecto.getId());
                    long totalTasks = tareas.size();
                    long doneTasks = tareas.stream()
                            .filter(tarea -> tarea.getStatus() == TaskStatus.DONE)
                            .count();
                    double percentDone = totalTasks == 0
                            ? 0.0
                            : Math.round(doneTasks * 1000.0 / totalTasks) / 10.0;
                    return ProjectMapper.aProgreso(proyecto, totalTasks, doneTasks, percentDone);
                })
                .toList();
    }

    /**
     * Crea un proyecto (POST): el request trae name y description; el ownerId NO es una constante
     * — se resuelve del USERNAME AUTENTICADO (el que puso el JWT en el
     * Authentication). El dueño no lo decide el cliente ni una semilla: es QUIEN llama. createdAt = hoy;
     * id == null -> la BD lo asigna (IDENTITY).
     */
    public Project crear(ProjectRequest request, String ownerUsername) {
        User owner = userRepository.findByUsername(ownerUsername)
                .orElseThrow(() -> new UsernameNotFoundException(ownerUsername));
        Project nuevo = new Project(null, request.name(), request.description(),
                owner.getId(), LocalDate.now());
        return projectRepository.save(nuevo);
    }

    /**
     * Reemplazo COMPLETO (PUT): existe -> reconstruye con el MISMO id, conservando ownerId y createdAt
     * (el cliente no los toca); name y description vienen del request. save con id presente = update.
     * No existe -> 404.
     */
    public Project reemplazar(Long id, ProjectRequest request) {
        Project actual = projectRepository.findById(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        Project reemplazo = new Project(actual.getId(), request.name(), request.description(),
                actual.getOwnerId(), actual.getCreatedAt());
        return projectRepository.save(reemplazo);
    }

    /**
     * Elimina un proyecto (DELETE) con CASCADA MANUAL: borra primero sus tareas (regla "no Task sin
     * Project" — y además la FK task.project_id lo EXIGE: borrar el proyecto con tareas colgando daría
     * una violación de integridad) y luego el proyecto. No existe -> 404. La regla owner/ADMIN no
     * vive aquí: la aplica el @PreAuthorize del controller antes de llegar a este método.
     */
    public void eliminar(Long id) {
        projectRepository.findById(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        tareasDe(id).forEach(t -> taskRepository.deleteById(t.getId()));   // cascada manual (la FK obliga el orden)
        projectRepository.deleteById(id);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\slice\\ProgresoProyectosControllerTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\slice\ProgresoProyectosControllerTest.java`

<details>
<summary>46 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.ReportController;
import com.taskflow.dto.ProjectProgressResponse;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** Slice web de GET /reports/progress: verifica el contrato HTTP. */
@WebMvcTest(ReportController.class)
@AutoConfigureMockMvc(addFilters = false)
class ProgresoProyectosControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void getProgreso_devuelve200ConCadaCampoDeLosDosPrimerosProyectos() throws Exception {
        when(projectService.progresoPorProyecto()).thenReturn(List.of(
                new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
                new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3)));

        mockMvc.perform(get("/reports/progress"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].projectId").value(1))
                .andExpect(jsonPath("$[0].projectName").value("Plataforma TaskFlow"))
                .andExpect(jsonPath("$[0].totalTasks").value(5))
                .andExpect(jsonPath("$[0].doneTasks").value(1))
                .andExpect(jsonPath("$[0].percentDone").value(20.0))
                .andExpect(jsonPath("$[1].projectId").value(2))
                .andExpect(jsonPath("$[1].projectName").value("App Móvil"))
                .andExpect(jsonPath("$[1].totalTasks").value(3))
                .andExpect(jsonPath("$[1].doneTasks").value(1))
                .andExpect(jsonPath("$[1].percentDone").value(33.3));
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\test\\java\\com\\taskflow\\unit\\ProgresoProyectosServiceTest.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\unit\ProgresoProyectosServiceTest.java`

<details>
<summary>58 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.dto.ProjectProgressResponse;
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

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

/** Unit del avance de proyectos: lógica del servicio sin Spring. */
@ExtendWith(MockitoExtension.class)
class ProgresoProyectosServiceTest {

    @Mock
    private ProjectRepository projectRepository;

    @Mock
    private TaskRepository taskRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private ProjectService service;

    @Test
    void progresoPorProyecto_calculaPorcentajesYOrdenaPorId() throws TaskValidationException {
        Project proyecto1 = new Project(1L, "Plataforma TaskFlow", "d", 1L, null);
        Project proyecto2 = new Project(2L, "App Móvil", "d", 1L, null);
        Project proyecto3 = new Project(3L, "Migración Legacy", "d", 1L, null);
        when(projectRepository.findAll()).thenReturn(List.of(proyecto3, proyecto1, proyecto2));
        when(taskRepository.findByProjectId(1L)).thenReturn(List.of(
                tarea(1L, 1L, TaskStatus.DONE),
                tarea(2L, 1L, TaskStatus.TODO),
                tarea(3L, 1L, TaskStatus.TODO),
                tarea(4L, 1L, TaskStatus.TODO),
                tarea(5L, 1L, TaskStatus.TODO)));
        when(taskRepository.findByProjectId(2L)).thenReturn(List.of(
                tarea(6L, 2L, TaskStatus.DONE),
                tarea(7L, 2L, TaskStatus.TODO),
                tarea(8L, 2L, TaskStatus.TODO)));
        when(taskRepository.findByProjectId(3L)).thenReturn(List.of());

        assertEquals(List.of(
                new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
                new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3),
                new ProjectProgressResponse(3L, "Migración Legacy", 0, 0, 0.0)),
                service.progresoPorProyecto());
    }

    private Task tarea(Long id, Long projectId, TaskStatus status) throws TaskValidationException {
        return new Task(id, "Tarea " + id, "d", status, Priority.MED, projectId, 1L, null);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `rg`

**requestMatchers|anyRequest|/reports|401|unauthorized**

`"requestMatchers|anyRequest|/reports|401|unauthorized" (src\main\java\com\taskflow\security)`

<details>
<summary>29 matches</summary>

```
[grep content: 26 matches across 1 file(s) under C:/Users/contr/taskflow-copilot-JErnestDev/src/main/java/com/taskflow/security; delimited groups]

JwtAuthenticationFilter.java (26 match(es)):
  25-  *
  26-  * Contraste clave: este filtro corre ANTES del DispatcherServlet, así que el
  27-  * @ControllerAdvice (GlobalExceptionHandler) NO ve las excepciones que aquí se lancen. Por eso un token
  28:  * corrupto se atrapa AQUÍ con try/catch y se responde 401 a mano — si no, el parser lanzaría y el
  29:  * usuario vería un 500 en vez del 401 que corresponde.
  30-  */
  31- @Component
  32- public class JwtAuthenticationFilter extends org.springframework.web.filter.OncePerRequestFilter {
  45-         final String header = request.getHeader(HttpHeaders.AUTHORIZATION);
  46- 
  47-         // 1) Sin header o sin prefijo "Bearer ": request ANÓNIMO. Se deja pasar (chain.doFilter) y que
  48:         //    la cadena decida (los endpoints públicos como /auth/** siguen; los protegidos darán 401).
  49-         //    OJO: si aquí hiciéramos substring sin este guard, un /auth/register sin token daría NPE->500.
  50-         if (header == null || !header.startsWith("Bearer ")) {
  51-             chain.doFilter(request, response);
  72-             }
  73-         } catch (JwtException | UsernameNotFoundException e) {
  74-             // OJO: el advice NO ve esto (corremos antes del DispatcherServlet).
  75:             // Respondemos 401 JSON aquí mismo y CORTAMOS la cadena (no llamamos chain.doFilter).
  76-             SecurityContextHolder.clearContext();
  77-             response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
  78-             response.setContentType(MediaType.APPLICATION_JSON_VALUE);
  79:             response.getWriter().write("{\"status\":401,\"message\":\"Token inválido o expirado.\"}");
  80-             return;
  81-         }
  82- 

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `rg`

**porcentajeCompletadas|Math\\.round|1000\\.0|projectProgress|progresoPorProyecto**

`"porcentajeCompletadas|Math\.round|1000\.0|projectProgress|progresoPorProyecto" (src)`

<details>
<summary>84 matches</summary>

```
[grep content: 35 matches across 6 file(s) under C:/Users/contr/taskflow-copilot-JErnestDev/src; delimited groups]

test/java/com/taskflow/unit/ProgresoProyectosServiceTest.java (2 match(es)):
  38-     private ProjectService service;
  39- 
  40-     @Test
  41:     void progresoPorProyecto_calculaPorcentajesYOrdenaPorId() throws TaskValidationException {
  42-         Project proyecto1 = new Project(1L, "Plataforma TaskFlow", "d", 1L, null);
  43-         Project proyecto2 = new Project(2L, "App Móvil", "d", 1L, null);
  44-         Project proyecto3 = new Project(3L, "Migración Legacy", "d", 1L, null);
  59-                 new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
  60-                 new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3),
  61-                 new ProjectProgressResponse(3L, "Migración Legacy", 0, 0, 0.0)),
  62:                 service.progresoPorProyecto());
  63-     }
  64- 
  65-     private Task tarea(Long id, Long projectId, TaskStatus status) throws TaskValidationException {

test/java/com/taskflow/slice/ProgresoProyectosControllerTest.java (1 match(es)):
  34- 
  35-     @Test
  36-     void getProgreso_devuelve200ConCadaCampoDeLosDosPrimerosProyectos() throws Exception {
  37:         when(projectService.progresoPorProyecto()).thenReturn(List.of(
  38-                 new ProjectProgressResponse(1L, "Plataforma TaskFlow", 5, 1, 20.0),
  39-                 new ProjectProgressResponse(2L, "App Móvil", 3, 1, 33.3)));
  40- 

test/java/com/taskflow/unit/ReportServiceTest.java (28 match(es)):
  25-  *
  26-  * Sin este test, ReportService (los streams del reporte) no tendría test DIRECTO y el reporte JaCoCo lo
  27-  * delataría en rojo; se cubre DONDE ES BARATO: un unit con @Mock TaskRepository. Ojo con
  28:  * porcentajeCompletadas: esconde la trampa long/long (* 100.0 ANTES de dividir).
  29-  *
  30-  * Los DATOS (Task) se construyen reales; solo el repositorio (colaborador) se mockea.
  31-  */
  41-     // ---- % completadas: la trampa long/long ----
  42- 
  43-     @Test
  44:     void porcentajeCompletadas_unaDeCuatro_devuelve25() {
  45-         when(repo.count()).thenReturn(4L);
  46-         when(repo.countByStatus(TaskStatus.DONE)).thenReturn(1L);
  47- 
  48-         // Si fuese división entera (1/4) daría 0.0; el * 100.0 ANTES de dividir salva el cálculo.
  49:         assertEquals(25.0, service.porcentajeCompletadas());
  50-     }
  51- 
  52-     @Test
  53:     void porcentajeCompletadas_sinTareas_devuelveCeroSinDividirPorCero() {
  54-         when(repo.count()).thenReturn(0L);
  55-         // countByStatus NO se stubbea: con total 0 el método regresa antes (evita 0/0 = NaN). Stubearlo
  56-         // dispararía UnnecessaryStubbingException — el strict-stubs vigila que cada stub tenga propósito.
  57- 
  58:         assertEquals(0.0, service.porcentajeCompletadas());
  59-     }
  60- 
  61-     // ---- delegación en derived queries ----

main/java/com/taskflow/controller/ReportController.java (1 match(es)):
  25-             description = "Devuelve el total de tareas, las tareas terminadas y el porcentaje completado de cada proyecto.")
  26-     @GetMapping("/reports/progress")
  27-     public List<ProjectProgressResponse> getProgress() {
  28:         return projectService.progresoPorProyecto();
  29-     }
  30- }

main/java/com/taskflow/service/ProjectService.java (2 match(es)):
  82-     }
  83- 
  84-     /** Avance de todos los proyectos, incluso los que no tienen tareas, ordenados por id. */
  85:     public List<ProjectProgressResponse> progresoPorProyecto() {
  86-         return projectRepository.findAll().stream()
  87-                 .sorted(Comparator.comparing(Project::getId))
  88-                 .map(proyecto -> {
  93-                             .count();
  94-                     double percentDone = totalTasks == 0
  95-                             ? 0.0
  96:                             : Math.round(doneTasks * 1000.0 / totalTasks) / 10.0;
  97-                     return ProjectMapper.aProgreso(proyecto, totalTasks, doneTasks, percentDone);
  98-                 })
  99-                 .toList();

main/java/com/taskflow/service/ReportService.java (1 match(es)):
  85-      * % completadas: DONE respecto al total.
  86-      * derived: contar en la BD (countByStatus/count), no traer todo para contarlo; ojo con la trampa long/long (* 100.0).
  87-      */
  88:     public double porcentajeCompletadas() {
  89-         long total = repo.count();
  90-         if (total == 0) {
  91-             return 0.0;                                  // evita 0/0 = NaN

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `glob`

**src/test/\*\*/\*Security\*Test.java**

`"src/test/**/*Security*Test.java"`

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\integration\SecurityRulesTest.java

[cost: 1% used · $0.30 left]
```


---

<sub>15s</sub>

### `glob`

**src/main/java/com/taskflow/\*\*/\*Security\*.java**

`"src/main/java/com/taskflow/**/*Security*.java"`

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\security\ProjectSecurity.java
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java

[cost: 1% used · $0.30 left]
```


---

<sub>15s</sub>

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

<sub>15s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\service\\ReportService.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ReportService.java (lines 78-105)`

<details>
<summary>27 lines</summary>

```
     * derived: el LIKE lo hace la BD (findByTitleContainingIgnoreCase); viajan menos filas que traer todo y filtrar en memoria.
     */
    public List<Task> buscarPorTitulo(String q) {
        return repo.findByTitleContainingIgnoreCase(q);
    }

    /**
     * % completadas: DONE respecto al total.
     * derived: contar en la BD (countByStatus/count), no traer todo para contarlo; ojo con la trampa long/long (* 100.0).
     */
    public double porcentajeCompletadas() {
        long total = repo.count();
        if (total == 0) {
            return 0.0;                                  // evita 0/0 = NaN
        }
        long completadas = repo.countByStatus(TaskStatus.DONE);
        return completadas * 100.0 / total;             // * 100.0 ANTES de dividir (si no, división entera -> 0)
    }

    /**
     * Tareas por asignado: agrupa por assigneeId (primero descarta las sin responsable: groupingBy
     * lanza NPE si el clasificador da null).
     * streams: es otra agrupación Map&lt;K, List&lt;Task&gt;&gt; que GROUP BY no devuelve; claridad a esta escala.
     */
    public Map<Long, List<Task>> tareasPorAsignado() {
        return repo.findAll().stream()
                .filter(SIN_ASIGNAR.negate())
                .collect(Collectors.groupingBy(Task::getAssigneeId));

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\config\\SecurityConfig.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java`

<details>
<summary>165 lines</summary>

```
package com.taskflow.config;

import com.taskflow.security.JwtAuthenticationFilter;
import jakarta.servlet.DispatcherType;
import java.util.List;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * SecurityConfig — la configuración de seguridad de la API. Reemplaza CADA default de
 * spring-boot-starter-security:
 *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
 *     WebSecurityConfigurerAdapter MURIÓ en Spring Security 6, los tutoriales viejos no compilan);
 *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
 *   - Basic Auth -> JWT stateless (nuestro JwtAuthenticationFilter).
 *
 * @EnableMethodSecurity habilita @PreAuthorize (la regla de owner en el DELETE de proyectos).
 * Decisión de diseño: reglas por URL para lo GRUESO (aquí) + UN @PreAuthorize para lo DATA-DRIVEN.
 */
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    /**
     * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
     * anyRequest().authenticated() SIEMPRE al final (declararlo antes de un permitAll ->
     * IllegalStateException y la app NI ARRANCA).
     */
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // CSRF deshabilitado: protege apps con SESIÓN/cookies (un atacante forja requests que
                // viajan con tu cookie). Con token en header no hay cookie que forjar. En una app
                // server-side con sesión NO se deshabilita.
                .csrf(csrf -> csrf.disable())
                // CORS ANTES que todo lo demas: sin esto, un frontend servido en otro origen
                // (localhost:5173, :3000, :4200...) ni siquiera llega. El navegador manda primero
                // un OPTIONS de preflight, ese OPTIONS no lleva token, cae en
                // anyRequest().authenticated() -> 401, y el navegador cancela la peticion real.
                // El sintoma que ve quien programa el front es un error de CORS que no menciona
                // autenticacion por ningun lado. Con .cors(), Spring Security atiende el preflight
                // ANTES de la cadena de autenticacion.
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))
                .authorizeHttpRequests(auth -> auth
                        // ERROR primero, y no es un detalle: cuando Spring no encuentra un handler
                        // responde 404 y REENVIA a /error. Ese reenvio vuelve a pasar por esta cadena,
                        // /error no estaba permitido, y el resultado era un 401 "No autenticado" para
                        // CUALQUIER ruta mal escrita. Quien se equivocaba en una letra de la URL se
                        // ponia a arreglar su login, que no era el problema. Permitiendo el dispatch
                        // de ERROR, el codigo real (404) llega intacto al cliente.
                        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                        // La UI estática (index.html, register.html,
                        // projects.html, project.html, help.html y sus css/js), que vive
                        // en src/main/resources/static/. Sin esta línea, anyRequest()
                        // .authenticated() devuelve 401 hasta para "/" y el navegador no
                        // llega ni a pintar el login: la UI no se puede servir desde aquí.
                        // Solo GET, y solo la raíz o rutas con extensión — el API no usa
                        // extensiones, así que no hay forma de que choquen.
                        .requestMatchers(HttpMethod.GET,
                                "/", "/*.html", "/css/**", "/js/**", "/favicon.ico").permitAll()
                        // Público: login/registro y las herramientas de doc/consola.
                        .requestMatchers("/auth/**").permitAll()
                        // /info: metadatos del servicio (nombre + versión) — PÚBLICO para el smoke
                        // test de un despliegue (curl http://<host>:8080/info). Sin esta línea
                        // heredaría anyRequest().authenticated() -> 401 sin token, y el smoke test
                        // no podría distinguir "no desplegado" de "desplegado y pidiendo login".
                        .requestMatchers("/info").permitAll()
                        .requestMatchers("/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
                        .requestMatchers("/h2-console/**").permitAll()
                        // Todo lo demás exige autenticación (sin token -> 401).
                        .anyRequest().authenticated())
                // Stateless: el servidor no guarda sesión; cada request se autoexplica con su token.
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                // Sin este entry point, el anónimo recibiría 403; lo forzamos a 401 JSON (la
                // distinción 401 vs 403 depende de esto).
                .exceptionHandling(eh -> eh
                        .authenticationEntryPoint(restAuthenticationEntryPoint())
                        .accessDeniedHandler(restAccessDeniedHandler()))
                // La consola H2 se pinta en un <frame>: permitir same-origin para que no salga en blanco.
                .headers(h -> h.frameOptions(f -> f.sameOrigin()))
                // Nuestro filtro JWT ANTES del de user/password: si hay Bearer válido, ya deja autenticado.
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    /**
     * CORS para frontends servidos en otro origen. Origen abierto A PROPOSITO: cada frontend corre en
     * su propio puerto (Vite 5173, CRA 3000, Angular 4200...) y mantener una lista de orígenes
     * sería pelearse con ella a cada cambio.
     *
     * allowCredentials queda en FALSE, y por eso "*" es admisible: el token viaja en la cabecera
     * Authorization, no en una cookie. Si algun dia se pasara a cookies, "*" dejaria de estar
     * permitido por la propia especificacion y habria que enumerar los origenes.
     */
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();
        cfg.setAllowedOriginPatterns(List.of("*"));
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        cfg.setAllowedHeaders(List.of("*"));
        cfg.setAllowCredentials(false);
        cfg.setMaxAge(3600L);   // el navegador cachea el preflight una hora
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", cfg);
        return source;
    }

    /** BCrypt: salt automático + factor de costo. El mismo password da hashes DISTINTOS -> matches(). */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    /**
     * AuthenticationManager: Spring lo arma a partir de los
     * beans presentes (nuestro UserDetailsService + PasswordEncoder) en un DaoAuthenticationProvider.
     * Lo usa AuthService.login para verificar credenciales.
     */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    /**
     * Entry point: responde 401 JSON cuando un request SIN autenticación toca un endpoint
     * protegido. "No sé quién eres" -> 401 (autenticación), distinto del 403 (autorización).
     */
    @Bean
    public AuthenticationEntryPoint restAuthenticationEntryPoint() {
        return (request, response, authException) -> {
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":401,\"message\":\"No autenticado: falta un token válido.\"}");
        };
    }

    /**
     * Access denied handler: 403 JSON cuando un usuario AUTENTICADO no tiene permiso
     * (la regla @PreAuthorize del owner al borrar un proyecto ajeno). Distinto del 401.
     */
    @Bean
    public AccessDeniedHandler restAccessDeniedHandler() {
        return (request, response, ex) -> {
            response.setStatus(HttpStatus.FORBIDDEN.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":403,\"message\":\"Sin permiso para esta operación.\"}");
        };
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>31s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | Sugerencia | `ProgresoProyectosControllerTest.java:25,36` | 7. Tests | Los tests nuevos cubren los casos unitarios requeridos y el contrato HTTP con servicio mockeado. No comprueban la autenticación ni el flujo con datos semilla. | Añadir pruebas de integración para esos comportamientos si se busca cubrir también los resultados esperados de la especificación. |

**Casos sin test:** `GET /reports/progress` sin token → 401; respuesta con la semilla (incluido el proyecto 2 con 4 tareas y 25 %); actualización tras `PATCH /tasks/1/status` (proyecto 1 con 2 tareas `DONE` y 40 %); ejemplos de redondeo 2/3 → 66.7 y 1/8 → 12.5.

El diff respeta el alcance, no modifica tests existentes y cumple el contrato, el orden, el cálculo y las convenciones revisadas. `SecurityConfig` exige autenticación para esta ruta, aunque el 401 específico no está probado.

Veredicto: APROBADO

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
