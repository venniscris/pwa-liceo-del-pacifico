# Modelos de Datos (Backend - Node.js / Mongoose)

Este directorio contiene la definición de los esquemas y modelos de datos en **MongoDB** gestionados mediante **Mongoose**.

## Entidades Principales
1. **Estudiante:** Almacena la información básica y académica de los alumnos de la institución.
2. **Docente:** Contiene los datos de los profesores vinculados al plantel.
3. **Asignatura:** Representa las materias del plan de estudios.
4. **Asignación académica:** Relaciona a un docente con una asignatura específica y su grupo/período.
5. **Calificación:** Registra las notas obtenidas por cada estudiante en una asignación académica.
6. **Asistencia:** Controla los registros de asistencia (presente, ausente, tarde o con excusa).
7. **Usuario:** Gestiona las cuentas de acceso y sus roles (`administrador`, `coordinador`, `docente` y `rector`).

## Relaciones
Las entidades se vinculan mediante referencias lógicas usando identificadores `ObjectId` de MongoDB, permitiendo mantener la trazabilidad entre estudiantes, asignaturas, docentes, calificaciones y asistencias, además de registrar qué usuario efectuó cada operación[cite: 23].
