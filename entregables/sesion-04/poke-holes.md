**4 hallazgos genuinos de alto impacto** que representan vacíos reales de negocio y alcance en la User Story:

Updated todo list

Análisis de brechas para **US-04: Crear tarea** (sin reescribir la historia):

**Edge cases no cubiertos**
1. Título con solo espacios en blanco — ¿se trata como vacío o se acepta?
2. Longitud máxima del título y de la descripción — el PRD no define límites de caracteres.
3. Título duplicado (misma persona crea dos tareas con el mismo texto) — ¿se permite?
4. Fecha límite en el pasado — ¿se bloquea, se advierte, o se acepta sin restricción?
5. Formato/zona horaria de la fecha límite al guardar — el PRD marca esto como riesgo general (sección 7), pero US-04 no lo aborda explícitamente.
6. Caracteres especiales, HTML o scripts en título/descripción (riesgo de XSS/inyección si no se sanitiza al renderizar).
7. Doble envío del formulario (doble clic) — ¿se crean tareas duplicadas?
8. Pérdida de conexión a mitad de la creación — ¿se informa error o queda en estado ambiguo?
9. Creación de tarea cuando ya existen 200 tareas — no se especifica límite máximo de tareas por usuario (el NFR de rendimiento asume "hasta 200", pero no dice qué pasa después).

**Supuestos implícitos no declarados en la historia**
1. Que el título tiene un mínimo de 1 carácter no vacío tras trim.
2. Que la tarea creada queda automáticamente asociada al usuario autenticado (aislamiento por `user_id`), no mencionado en los AC.
3. Que si el usuario tiene Google conectado y la tarea nace con fecha límite, se dispara sincronización (US-14) — no está referenciado como dependencia en US-04.
4. Que el mensaje de validación por título vacío es distinto de un error técnico genérico (alineado con el NFR de "errores claros", pero no citado).
5. Que la fecha límite, si se ingresa, debe tener un formato/validación de fecha válida (no solo "opcional").

**Escenarios faltantes**
1. AC para creación de tarea con fecha límite + Google conectado (disparo de sincronización) — falta un criterio que conecte con US-14.
2. AC de autorización: qué pasa si un token expira/inválido durante la creación (sesión caída).
3. AC de accesibilidad/responsive al crear (formulario en móvil) — mencionado como NFR general pero no verificado aquí.
4. AC de comportamiento cuando falla el guardado en backend (error 500, timeout) — actualmente solo se cubre el "happy path" y la validación de título vacío.
5. No hay AC de límite de longitud para descripción (campo opcional podría no tener tope definido).

**Dependencias y riesgos no mencionados**
1. Depende de US-01/US-02 (autenticación) para que "usuario autenticado" tenga sentido — no se declara como precondición explícita.
2. Depende de la definición de zona horaria del sistema (riesgo transversal del PRD, sección 7) si la fecha límite luego debe convertirse en evento de calendario.
3. Riesgo de seguridad: si el título/descripción se muestran sin sanitizar en el frontend, hay riesgo de XSS (OWASP) — no cubierto por ningún AC.
4. Riesgo de performance: no hay AC que valide tiempo de respuesta de la operación de creación en sí (solo el listado tiene NFR de <1s).
5. No se define si existe un límite de tasa (rate limiting) para creación de tareas, relevante si se automatizan pruebas o hay abuso.