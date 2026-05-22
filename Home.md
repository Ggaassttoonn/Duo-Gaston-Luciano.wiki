<!-- BackPlanificar API Documentation -->
<div align="center">
  <h1>📋 BackPlanificar API</h1>
  <p><strong>Base URL:</strong> <code>http://localhost:8000/api</code></p>
  <br>
</div>
---
## 📖 ¿Qué es un endpoint?
Cada **endpoint** es una combinación de:
- **Método HTTP**: `GET` · `POST` · `PUT` · `DELETE`
- **URL**: `/api/{recurso}/{id?}`
que juntos realizan una operación específica en el sistema.
<br>
## 🧩 Métodos HTTP
<div align="center">
| Método | Para qué sirve | Modifica datos? |
|:------:|----------------|:---------------:|
| <span style="color:#49CC90;font-weight:bold">GET</span> | Obtener / Leer información | ❌ No |
| <span style="color:#FCA130;font-weight:bold">POST</span> | Crear un nuevo registro | ✅ Sí |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | Actualizar un registro existente | ✅ Sí |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | Eliminar un registro | ✅ Sí |
</div>
> **Regla nemotécnica:** GET no modifica nada. POST crea. PUT actualiza. DELETE borra.
---
## 🗂️ Recursos
<details>
<summary><strong>1. Áreas</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas` | Obtener todas las áreas |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/create` | Preparar creación de área |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/areas` | Crear una nueva área |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/{id}` | Ver un área específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/areas/{id}/edit` | Preparar edición de área |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/areas/{id}` | Actualizar un área existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/areas/{id}` | Eliminar un área |
**Ejemplo:** `POST /api/areas` → `{ "nombre": "Matemática" }` → Crea una nueva área.
</details>
<details>
<summary><strong>2. Cargos</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos` | Obtener todos los cargos |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/create` | Preparar creación de cargo |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cargos` | Crear un nuevo cargo |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/{id}` | Ver un cargo específico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cargos/{id}/edit` | Preparar edición de cargo |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cargos/{id}` | Actualizar un cargo existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cargos/{id}` | Eliminar un cargo |
</details>
<details>
<summary><strong>3. Personas</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas` | Obtener todas las personas |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/create` | Preparar creación de persona |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/personas` | Crear una nueva persona |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/{id}` | Ver una persona específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/personas/{id}/edit` | Preparar edición de persona |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/personas/{id}` | Actualizar una persona existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/personas/{id}` | Eliminar una persona |
</details>
<details>
<summary><strong>4. Persona-Cargos</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos` | Obtener todas las relaciones persona-cargo |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/create` | Preparar nueva relación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/persona-cargos` | Crear una nueva relación |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/{id}` | Ver una relación específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargos/{id}/edit` | Preparar edición de relación |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/persona-cargos/{id}` | Actualizar una relación existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/persona-cargos/{id}` | Eliminar una relación |
</details>
<details>
<summary><strong>5. Situaciones de Revista</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas` | Obtener todas las situaciones de revista |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/sit-revistas` | Crear una nueva situación |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/{id}` | Ver una situación específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/sit-revistas/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/sit-revistas/{id}` | Actualizar una situación existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/sit-revistas/{id}` | Eliminar una situación |
</details>
<details>
<summary><strong>6. Planificaciones Diarias</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias` | Obtener todas las planificaciones diarias |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/planificaciones-diarias` | Crear una nueva planificación diaria |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/{id}` | Ver una planificación específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-diarias/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/planificaciones-diarias/{id}` | Actualizar una planificación existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/planificaciones-diarias/{id}` | Eliminar una planificación |
</details>
<details>
<summary><strong>7. Planificaciones Anuales</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales` | Obtener todas las planificaciones anuales |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/planificaciones-anuales` | Crear una nueva planificación anual |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/{id}` | Ver una planificación específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/planificaciones-anuales/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/planificaciones-anuales/{id}` | Actualizar una planificación existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/planificaciones-anuales/{id}` | Eliminar una planificación |
</details>
<details>
<summary><strong>8. Persona-Cargo-Cursados</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados` | Obtener todas las relaciones |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/create` | Preparar nueva relación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/persona-cargo-cursados` | Crear una nueva relación |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/{id}` | Ver una relación específica |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/persona-cargo-cursados/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/persona-cargo-cursados/{id}` | Actualizar una relación existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/persona-cargo-cursados/{id}` | Eliminar una relación |
</details>
<details>
<summary><strong>9. Estados Diarios</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias` | Obtener todos los estados diarios |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/estados-diarias` | Crear un nuevo estado diario |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/{id}` | Ver un estado específico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-diarias/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/estados-diarias/{id}` | Actualizar un estado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/estados-diarias/{id}` | Eliminar un estado |
</details>
<details>
<summary><strong>10. Cursados</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados` | Obtener todos los cursados |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cursados` | Crear un nuevo cursado |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/{id}` | Ver un cursado específico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursados/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cursados/{id}` | Actualizar un cursado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cursados/{id}` | Eliminar un cursado |
</details>
<details>
<summary><strong>11. Estados Anuales</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales` | Obtener todos los estados anuales |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/estados-anuales` | Crear un nuevo estado anual |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/{id}` | Ver un estado específico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/estados-anuales/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/estados-anuales/{id}` | Actualizar un estado existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/estados-anuales/{id}` | Eliminar un estado |
</details>
<details>
<summary><strong>12. Cursos</strong></summary>
<br>
| Método | URL | Descripción |
|:------:|-----|-------------|
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos` | Obtener todos los cursos |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/create` | Preparar creación |
| <span style="color:#FCA130;font-weight:bold">POST</span> | `/cursos` | Crear un nuevo curso |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/{id}` | Ver un curso específico |
| <span style="color:#49CC90;font-weight:bold">GET</span> | `/cursos/{id}/edit` | Preparar edición |
| <span style="color:#FCA130;font-weight:bold">PUT</span> | `/cursos/{id}` | Actualizar un curso existente |
| <span style="color:#F93E3E;font-weight:bold">DELETE</span> | `/cursos/{id}` | Eliminar un curso |
</details>
---
## 📊 Resumen
| # | Recurso | Endpoints |
|:-:|---------|:---------:|
| 1 | Áreas | `/areas` |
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
