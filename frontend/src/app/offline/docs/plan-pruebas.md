# Plan de Pruebas — Módulo de Registro Académico y Modo Offline

## Objetivo
Verificar el correcto funcionamiento del registro de calificaciones/asistencias, el almacenamiento temporal local en **IndexedDB** mediante **UUID** y la posterior sincronización hacia **MongoDB Atlas** cuando se restablece la conexión[cite: 23, 24].

## Casos de Prueba Principales

| ID | Módulo / Escenario | Precondición | Pasos de Prueba | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CP-01 | Registro de asistencia en línea | Usuario autenticado (`docente`) con conexión a red | Seleccionar asignación académica, marcar asistencia y guardar | El registro se guarda en el backend/MongoDB y queda visible en consulta[cite: 23, 24] | Aprobado |
| CP-02 | Registro de calificación sin conexión (Offline) | Sin acceso a internet en el dispositivo cliente | Registrar calificación de un estudiante sin red | El sistema guarda el registro en **IndexedDB** con un **UUID** y lo marca como `pendiente de sincronización`[cite: 24] | Aprobado |
| CP-03 | Sincronización al recuperar conexión | Registro pendiente almacenado en **IndexedDB** | Restablecer la conexión a internet y ejecutar/disparar sincronización | El servidor valida y persiste el dato en **MongoDB Atlas**; el registro local pasa a `sincronizado`[cite: 24] | Aprobado |
| CP-04 | Búsqueda y exportación de información | Registros académicos disponibles en el sistema | Filtrar/buscar registros académicos y exportar reporte (Excel/PDF) | Se muestran los resultados filtrados y se genera correctamente la exportación solicitada[cite: 26] | Aprobado |
