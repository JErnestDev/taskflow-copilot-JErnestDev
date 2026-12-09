# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `24872911-9676-4c75-bef1-b13af3e3bac0`  
> - **Started:** 9/12/2026, 10:50:38 a.m.  
> - **Duration:** 22s  
> - **Exported:** 9/12/2026, 10:51:01 a.m.  

---

<sub>2s</sub>

### User

Revisa evidencia/dia4/summary.diff contra la especificación specs/summary.md.

---

<sub>3s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\evidencia\\dia4\\summary.diff.**

`C:\Users\contr\taskflow-copilot-JErnestDev\evidencia\dia4\summary.diff`

<details>
<summary>273 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/ProjectController.java b/src/main/java/com/taskflow/controller/ProjectController.java
index bef609e..388d80e 100644
--- a/src/main/java/com/taskflow/controller/ProjectController.java
+++ b/src/main/java/com/taskflow/controller/ProjectController.java
@@ -2,6 +2,7 @@ package com.taskflow.controller;
 
 import com.taskflow.dto.ProjectRequest;
 import com.taskflow.dto.ProjectResponse;
+import com.taskflow.dto.ProjectSummaryResponse;
 import com.taskflow.dto.TaskResponse;
 import com.taskflow.exception.ProjectNotFoundException;
 import com.taskflow.mapper.ProjectMapper;
@@ -86,6 +87,16 @@ public class ProjectController {
         return tareas.stream().map(TaskMapper::aResponse).toList();
     }
 
+    /** GET /projects/{id}/summary — resumen de tareas; 404 uniforme si el proyecto no existe. */
+    @Operation(summary = "Resume las tareas de un proyecto",
+            description = "Devuelve el total, el conteo por estado y las tareas vencidas; 404 si el proyecto no existe.")
+    @GetMapping("/projects/{id}/summary")
+    public ProjectSummaryResponse getSummary(@PathVariable("id") Long id) {
+        Project proyecto = projectService.buscarPorId(id)
+                .orElseThrow(() -> new ProjectNotFoundException(id));
+        return projectService.resumen(proyecto);
+    }
+
     /**
      * POST /projects — 201 + Location a /projects/{id}. @Valid dispara Bean Validation (400 si falla).
      * El owner sale del JWT — el Authentication (inyectado por Spring Security) trae el username
diff --git a/src/main/java/com/taskflow/dto/ProjectSummaryResponse.java b/src/main/java/com/taskflow/dto/ProjectSummaryResponse.java
new file mode 100644
index 0000000..38c95ac
--- /dev/null
+++ b/src/main/java/com/taskflow/dto/ProjectSummaryResponse.java
@@ -0,0 +1,14 @@
+package com.taskflow.dto;
+
+import com.taskflow.model.TaskStatus;
+
+import java.util.Map;
+
+public record ProjectSummaryResponse(
+        Long projectId,
+        String projectName,
+        long totalTasks,
+        Map<TaskStatus, Long> byStatus,
+        long overdue
+) {
+}
diff --git a/src/main/java/com/taskflow/mapper/ProjectMapper.java b/src/main/java/com/taskflow/mapper/ProjectMapper.java
index 38f44a0..ec75290 100644
--- a/src/main/java/com/taskflow/mapper/ProjectMapper.java
+++ b/src/main/java/com/taskflow/mapper/ProjectMapper.java
@@ -1,7 +1,11 @@
 package com.taskflow.mapper;
 
 import com.taskflow.dto.ProjectResponse;
+import com.taskflow.dto.ProjectSummaryResponse;
 import com.taskflow.model.Project;
+import com.taskflow.model.TaskStatus;
+
+import java.util.Map;
 
 /**
  * ProjectMapper — puente DTO &lt;-&gt; dominio del lado Project. Estático, a mano, sin MapStruct.
@@ -21,4 +25,10 @@ public final class ProjectMapper {
         return new ProjectResponse(p.getId(), p.getName(), p.getDescription(),
                 p.getOwnerId(), p.getCreatedAt());
     }
+
+    /** Conteos del proyecto -> DTO de salida del resumen. */
+    public static ProjectSummaryResponse aResumen(Long projectId, String projectName, long totalTasks,
+                                                   Map<TaskStatus, Long> byStatus, long overdue) {
+        return new ProjectSummaryResponse(projectId, projectName, totalTasks, byStatus, overdue);
+    }
 }
diff --git a/src/main/java/com/taskflow/service/ProjectService.java b/src/main/java/com/taskflow/service/ProjectService.java
index b3e9d0f..34eb53e 100644
--- a/src/main/java/com/taskflow/service/ProjectService.java
+++ b/src/main/java/com/taskflow/service/ProjectService.java
@@ -1,9 +1,12 @@
 package com.taskflow.service;
 
 import com.taskflow.dto.ProjectRequest;
+import com.taskflow.dto.ProjectSummaryResponse;
 import com.taskflow.exception.ProjectNotFoundException;
 import com.taskflow.model.Project;
 import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.mapper.ProjectMapper;
 import com.taskflow.model.User;
 import com.taskflow.repository.ProjectRepository;
 import com.taskflow.repository.TaskRepository;
@@ -12,7 +15,9 @@ import org.springframework.security.core.userdetails.UsernameNotFoundException;
 import org.springframework.stereotype.Service;
 
 import java.time.LocalDate;
+import java.util.EnumMap;
 import java.util.List;
+import java.util.Map;
 import java.util.Optional;
 
 /**
@@ -60,6 +65,20 @@ public class ProjectService {
         return taskRepository.findByProjectId(projectId);
     }
 
+    /** Resume por estado y vencimiento las tareas de un proyecto ya encontrado. */
+    public ProjectSummaryResponse resumen(Project proyecto) {
+        List<Task> tareas = taskRepository.findByProjectId(proyecto.getId());
+        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
+        for (TaskStatus status : TaskStatus.values()) {
+            byStatus.put(status, 0L);
+        }
+        tareas.forEach(tarea -> byStatus.merge(tarea.getStatus(), 1L, Long::sum));
+        long overdue = tareas.stream().filter(Task::estaVencida).count();
+
+        return ProjectMapper.aResumen(proyecto.getId(), proyecto.getName(), tareas.size(),
+                byStatus, overdue);
+    }
+
     /**
      * Crea un proyecto (POST): el request trae name y description; el ownerId NO es una constante
      * — se resuelve del USERNAME AUTENTICADO (el que puso el JWT en el
diff --git a/src/test/java/com/taskflow/slice/ProjectSummaryControllerTest.java b/src/test/java/com/taskflow/slice/ProjectSummaryControllerTest.java
new file mode 100644
index 0000000..311c8d9
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/ProjectSummaryControllerTest.java
@@ -0,0 +1,69 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.ProjectController;
+import com.taskflow.dto.ProjectSummaryResponse;
+import com.taskflow.model.Project;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.security.JwtAuthenticationFilter;
+import com.taskflow.service.ProjectService;
+import org.junit.jupiter.api.Test;
+import org.springframework.beans.factory.annotation.Autowired;
+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.EnumMap;
+import java.util.Map;
+import java.util.Optional;
+
+import static org.mockito.ArgumentMatchers.any;
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+@WebMvcTest(ProjectController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class ProjectSummaryControllerTest {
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
+    void getSummary_existente_devuelve200ConCadaCampo() throws Exception {
+        when(projectService.buscarPorId(2L))
+                .thenReturn(Optional.of(new Project(2L, "App Móvil", "d", 1L, null)));
+        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
+        byStatus.put(TaskStatus.TODO, 1L);
+        byStatus.put(TaskStatus.IN_PROGRESS, 2L);
+        byStatus.put(TaskStatus.DONE, 1L);
+        when(projectService.resumen(any(Project.class)))
+                .thenReturn(new ProjectSummaryResponse(2L, "App Móvil", 4, byStatus, 1));
+
+        mockMvc.perform(get("/projects/2/summary"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$.projectId").value(2))
+                .andExpect(jsonPath("$.projectName").value("App Móvil"))
+                .andExpect(jsonPath("$.totalTasks").value(4))
+                .andExpect(jsonPath("$.byStatus.TODO").value(1))
+                .andExpect(jsonPath("$.byStatus.IN_PROGRESS").value(2))
+                .andExpect(jsonPath("$.byStatus.DONE").value(1))
+                .andExpect(jsonPath("$.overdue").value(1));
+    }
+
+    @Test
+    void getSummary_proyectoInexistente_devuelve404() throws Exception {
+        when(projectService.buscarPorId(99L)).thenReturn(Optional.empty());
+
+        mockMvc.perform(get("/projects/99/summary"))
+                .andExpect(status().isNotFound())
+                .andExpect(jsonPath("$.status").value(404));
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/ProjectSummaryServiceTest.java b/src/test/java/com/taskflow/unit/ProjectSummaryServiceTest.java
new file mode 100644
index 0000000..4e51f0e
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/ProjectSummaryServiceTest.java
@@ -0,0 +1,75 @@
+package com.taskflow.unit;
+
+import com.taskflow.dto.ProjectSummaryResponse;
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
+import java.time.LocalDate;
+import java.util.EnumMap;
+import java.util.List;
+import java.util.Map;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.mockito.Mockito.when;
+
+@ExtendWith(MockitoExtension.class)
+class ProjectSummaryServiceTest {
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
+    private final Project proyecto = new Project(2L, "App Móvil", "d", 1L, null);
+
+    @Test
+    void resumen_cuentaEstadosYVencidas() throws TaskValidationException {
+        when(taskRepository.findByProjectId(2L)).thenReturn(List.of(
+                tarea(1L, TaskStatus.TODO, LocalDate.now().minusDays(1)),
+                tarea(2L, TaskStatus.IN_PROGRESS, null),
+                tarea(3L, TaskStatus.IN_PROGRESS, null),
+                tarea(4L, TaskStatus.DONE, LocalDate.now().minusDays(1))));
+
+        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
+        byStatus.put(TaskStatus.TODO, 1L);
+        byStatus.put(TaskStatus.IN_PROGRESS, 2L);
+        byStatus.put(TaskStatus.DONE, 1L);
+        assertEquals(new ProjectSummaryResponse(2L, "App Móvil", 4, byStatus, 1),
+                service.resumen(proyecto));
+    }
+
+    @Test
+    void resumen_proyectoSinTareas_todosLosConteosEnCero() {
+        when(taskRepository.findByProjectId(2L)).thenReturn(List.of());
+
+        Map<TaskStatus, Long> byStatus = new EnumMap<>(TaskStatus.class);
+        byStatus.put(TaskStatus.TODO, 0L);
+        byStatus.put(TaskStatus.IN_PROGRESS, 0L);
+        byStatus.put(TaskStatus.DONE, 0L);
+        assertEquals(new ProjectSummaryResponse(2L, "App Móvil", 0, byStatus, 0),
+                service.resumen(proyecto));
+    }
+
+    private Task tarea(Long id, TaskStatus status, LocalDate dueDate) throws TaskValidationException {
+        return new Task(id, "Tarea " + id, "d", status, Priority.MED, 2L, 1L, dueDate);
+    }
+}


[cost: 0% used · $0.30 left]
```

</details>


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

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\dto\\ProjectSummaryResponse.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\dto\ProjectSummaryResponse.java`

<details>
<summary>12 lines</summary>

```
package com.taskflow.dto;

import com.taskflow.model.TaskStatus;

import java.util.Map;

public record ProjectSummaryResponse(
        Long projectId,
        String projectName,
        long totalTasks,
        Map<TaskStatus, Long> byStatus,
        long overdue
) {
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\mapper\\ProjectMapper.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\mapper\ProjectMapper.java`

<details>
<summary>29 lines</summary>

```
package com.taskflow.mapper;

import com.taskflow.dto.ProjectResponse;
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
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\contr\\taskflow-copilot-JErnestDev\\src\\main\\java\\com\\taskflow\\service\\ProjectService.java.**

`C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\service\ProjectService.java`

<details>
<summary>109 lines</summary>

```
package com.taskflow.service;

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

<sub>6s</sub>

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

<sub>6s</sub>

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

<sub>6s</sub>

### `rg`

**SIN\_ASIGNAR|ES\_PENDIENTE|estaVencida|buscarPorId|resumen\\(**

`"SIN_ASIGNAR|ES_PENDIENTE|estaVencida|buscarPorId|resumen\(" in *.java (src\main\java)`

<details>
<summary>31 matches</summary>

```
[grep content: 22 matches across 7 file(s) under C:/Users/contr/taskflow-copilot-JErnestDev/src/main/java/com/taskflow; delimited groups]

controller/TaskController.java (2 match(es)):
  96:         Task task = taskService.buscarPorId(id)
  112:         projectService.buscarPorId(projectId)

controller/ProjectController.java (4 match(es)):
  65:         Project proyecto = projectService.buscarPorId(id)
  81:         projectService.buscarPorId(id)
  95:         Project proyecto = projectService.buscarPorId(id)
  97:         return projectService.resumen(proyecto);

service/ProjectService.java (4 match(es)):
  53:     public Optional<Project> buscarPorId(Long id) {
  61:      * controller con buscarPorId; ESTE método, si el proyecto existe pero no tiene tareas, devuelve
  69:     public ProjectSummaryResponse resumen(Project proyecto) {
  76:         long overdue = tareas.stream().filter(Task::estaVencida).count();

service/ReportService.java (4 match(es)):
  42:     public static final Predicate<Task> ES_PENDIENTE = t -> t.getStatus() != TaskStatus.DONE;
  45:     public static final Predicate<Task> SIN_ASIGNAR = t -> t.getAssigneeId() == null;
  104:                 .filter(SIN_ASIGNAR.negate())
  111:                 .filter(SIN_ASIGNAR)

model/Task.java (2 match(es)):
  152:     public boolean estaVencida() {
  261:                 + (estaVencida() ? " *VENCIDA*" : "")

service/TaskOrders.java (3 match(es)):
  39:      *   1) las VENCIDAS primero (estaVencida() == true antes que false),
  44:      * reverseOrder() deja HIGH primero. Y reverseOrder() sobre el boolean de estaVencida() deja
  48:             Comparator.comparing(Task::estaVencida, Comparator.reverseOrder())

service/TaskService.java (3 match(es)):
  110:                 .filter(Task::estaVencida)
  118:                 .filter(ReportService.SIN_ASIGNAR)
  131:     public Optional<Task> buscarPorId(Long id) {

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `rg`

**requestMatchers|anyRequest|permitAll|authenticated**

`"requestMatchers|anyRequest|permitAll|authenticated" in *.java (src\main\java\com\taskflow\security)`

```
No matches found.

[cost: 1% used · $0.30 left]
```


---

<sub>12s</sub>

### `rg`

**getSummary|proyectoSinTareas|proyectoInexistente|addFilters**

`"getSummary|proyectoSinTareas|proyectoInexistente|addFilters" in *.java (src\main\java\com\taskflow\controller\ProjectController.java, src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java, src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java)`

<details>
<summary>6 matches</summary>

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:27:@AutoConfigureMockMvc(addFilters = false)
C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:40:    void getSummary_existente_devuelve200ConCadaCampo() throws Exception {
C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:62:    void getSummary_proyectoInexistente_devuelve404() throws Exception {
C:\Users\contr\taskflow-copilot-JErnestDev\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java:61:    void resumen_proyectoSinTareas_todosLosConteosEnCero() {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\controller\ProjectController.java:94:    public ProjectSummaryResponse getSummary(@PathVariable("id") Long id) {

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `rg`

**enum TaskStatus|enumera|TaskStatus**

`"enum TaskStatus|enumera|TaskStatus" in *.java (src\main\java\com\taskflow\model)`

<details>
<summary>12 matches</summary>

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:63:    private TaskStatus status;                  // texto 'TODO'/'IN_PROGRESS'/'DONE' (nunca 0/1/2)
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:107:    public Task(Long id, String title, String description, TaskStatus status,
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:146:        return new Task(null, title, description, TaskStatus.TODO, priority, projectId, assigneeId, dueDate);
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:153:        return dueDate != null && dueDate.isBefore(LocalDate.now()) && status != TaskStatus.DONE;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:175:    public TaskStatus getStatus() {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:210:    public void setStatus(TaskStatus status) throws TaskValidationException {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:211:        if (status == TaskStatus.DONE && assigneeId == null) {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\Task.java:213:                    "No se puede marcar como " + TaskStatus.DONE
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\TaskStatus.java:4: * TaskStatus — los 3 estados posibles de una tarea. Conjunto CERRADO que vigila el
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\TaskStatus.java:9:public enum TaskStatus {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\model\TaskStatus.java:16:    TaskStatus(String etiqueta) {

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>16s</sub>

### `rg`

**SecurityFilterChain|requestMatchers|authorizeHttpRequests**

`"SecurityFilterChain|requestMatchers|authorizeHttpRequests" in *.java (src\main\java)`

<details>
<summary>11 matches</summary>

```
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:24:import org.springframework.security.web.SecurityFilterChain;
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:30: *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:50:     * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:55:    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:69:                .authorizeHttpRequests(auth -> auth
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:84:                        .requestMatchers(HttpMethod.GET,
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:87:                        .requestMatchers("/auth/**").permitAll()
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:92:                        .requestMatchers("/info").permitAll()
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:93:                        .requestMatchers("/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
C:\Users\contr\taskflow-copilot-JErnestDev\src\main\java\com\taskflow\config\SecurityConfig.java:94:                        .requestMatchers("/h2-console/**").permitAll()

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>17s</sub>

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

<sub>22s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | Sugerencia | `src/test/java/com/taskflow/slice/ProjectSummaryControllerTest.java:27` | Tests que prueban algo | El slice desactiva los filtros (`addFilters = false`), así que no verifica el requisito de que una petición sin token reciba 401. La configuración actual exige autenticación para las rutas no públicas, por lo que no veo un fallo de implementación. | Añadir una prueba con los filtros de seguridad activos para comprobar el 401. |

**Casos sin test:** petición sin token → 401; los valores concretos esperados con la semilla para los proyectos 1, 2 y 3. Sí hay pruebas para proyecto con tareas, proyecto vacío y proyecto inexistente.

Veredicto: APROBADO

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
