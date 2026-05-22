# BackPlanificar API
**Base URL:** `http://localhost:8000/api`
---
## Metodos HTTP
| Metodo | Para que sirve | Modifica datos? |
|:------:|----------------|:---------------:|
| <span style="color:#49CC90;font-weight:bold">GET</span> | Obtener / Leer informacion | No |
| <span style="color:#FCA130;font-weight:bold">POST</span> | Crear un nuevo registro | Si |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | Actualizar un registro existente | Si |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | Eliminar un registro | Si |
> GET no modifica nada. POST crea. PUT actualiza. DELETE borra.
---
## Recursos
<details>
<summary><strong>1. Areas</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas` | Obtener todas las areas |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/create` | Preparar creacion de area |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/areas` | Crear una nueva area |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/{id}` | Ver un area especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/{id}/edit` | Preparar edicion de area |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/areas/{id}` | Actualizar un area existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/areas/{id}` | Eliminar un area |
**Ejemplo:** `POST /api/areas` con body `{ "nombre": "Matematica" }` crea un area nueva.
</details>
<details>
<summary><strong>2. Cargos</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos` | Obtener todos los cargos |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/create` | Preparar creacion de cargo |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cargos` | Crear un nuevo cargo |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/{id}` | Ver un cargo especifico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/{id}/edit` | Preparar edicion de cargo |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cargos/{id}` | Actualizar un cargo existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cargos/{id}` | Eliminar un cargo |
</details>
<details>
<summary><strong>3. Personas</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas` | Obtener todas las personas |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/create` | Preparar creacion de persona |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/personas` | Crear una nueva persona |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/{id}` | Ver una persona especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/{id}/edit` | Preparar edicion de persona |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/personas/{id}` | Actualizar una persona existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/personas/{id}` | Eliminar una persona |
</details>
<details>
<summary><strong>4. Persona-Cargos</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos` | Obtener todas las relaciones persona-cargo |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/create` | Preparar nueva relacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/persona-cargos` | Crear una nueva relacion |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/{id}` | Ver una relacion especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/{id}/edit` | Preparar edicion de relacion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/persona-cargos/{id}` | Actualizar una relacion existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/persona-cargos/{id}` | Eliminar una relacion |
</details>
<details>
<summary><strong>5. Situaciones de Revista</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas` | Obtener todas las situaciones de revista |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/sit-revistas` | Crear una nueva situacion |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/{id}` | Ver una situacion especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/sit-revistas/{id}` | Actualizar una situacion existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/sit-revistas/{id}` | Eliminar una situacion |
</details>
<details>
<summary><strong>6. Planificaciones Diarias</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias` | Obtener todas las planificaciones diarias |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/planificaciones-diarias` | Crear una nueva planificacion diaria |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/{id}` | Ver una planificacion especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/planificaciones-diarias/{id}` | Actualizar una planificacion existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/planificaciones-diarias/{id}` | Eliminar una planificacion |
</details>
<details>
<summary><strong>7. Planificaciones Anuales</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales` | Obtener todas las planificaciones anuales |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/planificaciones-anuales` | Crear una nueva planificacion anual |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/{id}` | Ver una planificacion especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/planificaciones-anuales/{id}` | Actualizar una planificacion existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/planificaciones-anuales/{id}` | Eliminar una planificacion |
</details>
<details>
<summary><strong>8. Persona-Cargo-Cursados</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados` | Obtener todas las relaciones |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/create` | Preparar nueva relacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/persona-cargo-cursados` | Crear una nueva relacion |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/{id}` | Ver una relacion especifica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/persona-cargo-cursados/{id}` | Actualizar una relacion existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/persona-cargo-cursados/{id}` | Eliminar una relacion |
</details>
<details>
<summary><strong>9. Estados Diarios</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias` | Obtener todos los estados diarios |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/estados-diarias` | Crear un nuevo estado diario |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/{id}` | Ver un estado especifico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/estados-diarias/{id}` | Actualizar un estado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/estados-diarias/{id}` | Eliminar un estado |
</details>
<details>
<summary><strong>10. Cursados</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados` | Obtener todos los cursados |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cursados` | Crear un nuevo cursado |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/{id}` | Ver un cursado especifico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cursados/{id}` | Actualizar un cursado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cursados/{id}` | Eliminar un cursado |
</details>
<details>
<summary><strong>11. Estados Anuales</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales` | Obtener todos los estados anuales |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/estados-anuales` | Crear un nuevo estado anual |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/{id}` | Ver un estado especifico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/estados-anuales/{id}` | Actualizar un estado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/estados-anuales/{id}` | Eliminar un estado |
</details>
<details>
<summary><strong>12. Cursos</strong></summary>
| Metodo | URL | Descripcion |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos` | Obtener todos los cursos |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/create` | Preparar creacion |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cursos` | Crear un nuevo curso |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/{id}` | Ver un curso especifico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/{id}/edit` | Preparar edicion |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cursos/{id}` | Actualizar un curso existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cursos/{id}` | Eliminar un curso |
</details>
---
## Resumen
| # | Recurso | Endpoints |
|:-:|---------|:---------:|
| 1 | Areas | `/areas` |
| 2 | Cargos | `/cargos` |
| 3 | Personas | `/personas` |
| 4 | Persona-Cargos | `/persona-cargos` |
| 5 | Situaciones de Revista | `/sit-revistas` |
| 6 | Planificaciones Diarias | `/planificaciones-diarias` |
| 7 | Planificaciones Anuales | `/planificaciones-anuales` |
| 8 | Persona-Cargo-Cursados | `/persona-cargo-cursados` |
| 9 | Estados Diarios | `/estados-diarias` |
| 10 | Cursados | `/cursados` |
| 11 | Estados Anuales | `/estados-anuales` |
| 12 | Cursos | `/cursos` |
**Total:** 12 recursos x 7 endpoints = **84 endpoints**