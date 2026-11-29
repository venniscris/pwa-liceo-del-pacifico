# Módulo Offline y Sincronización (Frontend - IndexedDB)

Este módulo gestiona la persistencia local en el navegador mediante **IndexedDB** y el soporte de **Service Workers** para operar en escenarios con conectividad limitada o sin acceso a internet.

## Flujo de Funcionamiento Offline
1. **Detección de estado de red:** La aplicación identifica cuando el dispositivo pierde conexión con el servidor central.
2. **Almacenamiento temporal local:** Las operaciones realizadas sin internet (como registro de asistencias o consulta de datos cacheados) se guardan en **IndexedDB**.
3. **Identificación con UUID:** Cada registro generado localmente recibe un identificador único universal (**UUID**) y queda marcado en estado `pendiente de sincronización`.
4. **Sincronización con MongoDB Atlas:** Al restablecerse la conexión, los registros pendientes se envían al backend en Node.js, donde son validados y almacenados en **MongoDB Atlas**, marcándose luego como sincronizados en el dispositivo local[cite: 24].
