Updated todo list

Voy a extraer y estructurar todas las historias de usuario del MVP de FlowSync directamente desde tu PRD, agrupadas por épicas y con criterios Given/When/Then, marcando como `(asumido)` cualquier inferencia no explícita. A continuación te entrego el backlog completo en formato listo para refinamiento.

**Épica: Autenticación y Cuenta**

**US-01: Registro de cuenta**
- **Como** visitante,
- **Quiero** crear una cuenta con email y contraseña,
- **Para** acceder a FlowSync con mis propios datos y tareas.

*Criterios de Aceptación:*
1. **Given** que estoy en la pantalla de registro, **When** ingreso un email válido y una contraseña de al menos 8 caracteres, **Then** el sistema crea mi cuenta.
2. **Given** que el email ya existe, **When** intento registrarme, **Then** el sistema muestra que el email ya está registrado y ofrece ir a inicio de sesión.
3. **Given** que la contraseña tiene menos de 8 caracteres, **When** envío el formulario, **Then** el sistema rechaza el registro y muestra un mensaje de validación claro.
4. **Given** que el registro fue exitoso, **When** finaliza el proceso, **Then** el sistema me redirige a la pantalla de bienvenida (onboarding mínimo).

---

**US-02: Inicio y cierre de sesión**
- **Como** usuario registrado,
- **Quiero** iniciar y cerrar sesión,
- **Para** entrar de forma segura a mi cuenta y finalizar mi acceso cuando lo necesite.

*Criterios de Aceptación:*
1. **Given** que tengo una cuenta registrada, **When** ingreso email y contraseña correctos, **Then** el sistema inicia mi sesión.
2. **Given** que ingreso credenciales inválidas, **When** intento iniciar sesión, **Then** el sistema muestra un error comprensible sin exponer detalles técnicos.
3. **Given** que estoy autenticado, **When** selecciono cerrar sesión, **Then** el sistema invalida mi sesión y me saca del área autenticada.
4. **Given** que ya inicié sesión correctamente, **When** navego por la aplicación, **Then** la sesión se mantiene activa mediante token de acceso.

---

**US-03: Onboarding mínimo post-registro**
- **Como** usuario nuevo,
- **Quiero** ver una bienvenida breve tras registrarme,
- **Para** entender rápidamente el valor de FlowSync y crear mi primera tarea.

*Criterios de Aceptación:*
1. **Given** que acabo de registrarme, **When** ingreso por primera vez, **Then** veo una pantalla de bienvenida con una frase de valor del producto.
2. **Given** que estoy en la bienvenida, **When** reviso las acciones disponibles, **Then** veo una invitación clara a crear mi primera tarea.
3. **Given** que avanzo desde la bienvenida, **When** selecciono continuar/crear tarea, **Then** llego al flujo de creación de tarea.

---

**Épica: Gestión de Tareas (CRUD)**

**US-04: Crear tarea**
- **Como** usuario autenticado,
- **Quiero** crear tareas con título obligatorio y campos opcionales,
- **Para** registrar pendientes de forma simple.

*Criterios de Aceptación:*
1. **Given** que estoy autenticado, **When** creo una tarea con título, **Then** el sistema la guarda en estado `pending`.
2. **Given** que no ingreso título, **When** intento crear la tarea, **Then** el sistema bloquea la acción y muestra validación clara.
3. **Given** que ingreso descripción y/o fecha límite, **When** guardo la tarea, **Then** el sistema persiste esos campos correctamente.
4. **Given** que creo una tarea válida, **When** se confirma el guardado, **Then** la tarea aparece en mi listado.

---

**US-05: Ver listado de tareas propias**
- **Como** usuario autenticado,
- **Quiero** ver el listado de mis tareas,
- **Para** gestionar mis pendientes en un solo lugar.

*Criterios de Aceptación:*
1. **Given** que estoy autenticado, **When** ingreso al listado, **Then** veo únicamente mis tareas.
2. **Given** que existen tareas de otros usuarios, **When** consulto mi listado, **Then** no se muestran tareas ajenas.
3. **Given** que tengo tareas registradas, **When** cargo el listado, **Then** el sistema muestra título, estado, descripción opcional y fecha límite opcional de cada tarea.
4. **Given** un usuario con hasta 200 tareas, **When** abre el listado, **Then** este carga en menos de 1 segundo.

---

**US-06: Editar tarea**
- **Como** usuario autenticado,
- **Quiero** editar cualquier campo de una tarea existente,
- **Para** mantener mi información actualizada.

*Criterios de Aceptación:*
1. **Given** que tengo una tarea existente, **When** edito título, descripción, fecha límite o estado, **Then** el sistema guarda los cambios.
2. **Given** que intento dejar el título vacío al editar, **When** guardo, **Then** el sistema rechaza la edición y muestra validación clara.
3. **Given** que guardé cambios válidos, **When** regreso al listado/detalle, **Then** veo la información actualizada.
4. **Given** que la tarea no me pertenece, **When** intento editarla, **Then** el sistema deniega el acceso.

---

**US-07: Eliminar tarea**
- **Como** usuario autenticado,
- **Quiero** borrar una tarea,
- **Para** quitar pendientes que ya no necesito gestionar.

*Criterios de Aceptación:*
1. **Given** que tengo una tarea propia, **When** ejecuto la acción de borrar, **Then** la tarea deja de aparecer en mi listado.
2. **Given** que una tarea no me pertenece, **When** intento borrarla, **Then** el sistema bloquea la operación.
3. **Given** que borro una tarea con fecha límite y Google conectado, **When** se completa la operación, **Then** el sistema inicia la acción de sincronización correspondiente con Google Calendar.

---

**US-08: Cambiar estado de tarea**
- **Como** usuario autenticado,
- **Quiero** cambiar el estado de una tarea,
- **Para** reflejar su avance real.

*Criterios de Aceptación:*
1. **Given** que tengo una tarea en `pending`, **When** la marco como `completed`, **Then** el nuevo estado se guarda.
2. **Given** que tengo una tarea, **When** la cambio a `archived`, **Then** el estado actualizado se refleja en el listado.
3. **Given** que intento asignar un estado fuera de `pending`, `completed` o `archived`, **When** guardo, **Then** el sistema rechaza el cambio con error claro.

---

**Épica: Organización y Filtrado**

**US-09: Filtrar tareas por estado**
- **Como** usuario autenticado,
- **Quiero** filtrar tareas por estado,
- **Para** enfocarme en el tipo de tareas que necesito revisar.

*Criterios de Aceptación:*
1. **Given** que tengo tareas en distintos estados, **When** filtro por `pending`, **Then** solo veo tareas `pending`.
2. **Given** que filtro por `completed`, **When** se aplica el filtro, **Then** solo veo tareas `completed`.
3. **Given** que retiro el filtro, **When** vuelvo a vista general, **Then** el sistema muestra nuevamente todas mis tareas visibles.

---

**US-10: Orden por relevancia para hoy**
- **Como** usuario autenticado,
- **Quiero** que el listado se ordene por relevancia para hoy,
- **Para** priorizar rápidamente lo más importante del día.

*Criterios de Aceptación:*
1. **Given** que accedo al listado sin filtros manuales de orden, **When** carga la vista, **Then** las tareas se muestran con una ordenación por relevancia para hoy.
2. **Given** que el criterio exacto de relevancia no está definido en el PRD, **When** se implementa el orden, **Then** el equipo documenta la regla elegida durante refinamiento *(asumido)*.
3. **Given** que recargo la pantalla, **When** vuelvo al listado, **Then** se mantiene la misma lógica de ordenación por defecto.

---

**US-11: Estado vacío**
- **Como** usuario autenticado sin tareas activas,
- **Quiero** ver un estado vacío orientado a la acción,
- **Para** saber qué hacer a continuación.

*Criterios de Aceptación:*
1. **Given** que mi cuenta no tiene tareas o todas están archivadas, **When** abro el listado, **Then** el sistema muestra un estado vacío.
2. **Given** que se muestra el estado vacío, **When** reviso la pantalla, **Then** veo una invitación clara para crear la primera tarea.
3. **Given** que selecciono la acción principal del estado vacío, **When** continúo, **Then** llego al flujo de creación de tareas.

---

**Épica: Exportación de Datos**

**US-12: Exportar tareas a CSV**
- **Como** usuario autenticado,
- **Quiero** exportar mis tareas a CSV,
- **Para** llevarme mis datos y usarlos fuera de FlowSync.

*Criterios de Aceptación:*
1. **Given** que tengo tareas registradas, **When** ejecuto exportar, **Then** el sistema genera un archivo CSV descargable.
2. **Given** un archivo CSV exportado, **When** lo abro, **Then** contiene como mínimo título, descripción, estado y fecha límite.
3. **Given** que existen tareas de otros usuarios, **When** exporto mis datos, **Then** el CSV incluye únicamente mis tareas.

---

**Épica: Integración con Google Calendar**

**US-13: Conectar cuenta de Google (OAuth)**
- **Como** usuario autenticado,
- **Quiero** conectar mi cuenta de Google,
- **Para** habilitar la sincronización entre tareas y calendario.

*Criterios de Aceptación:*
1. **Given** que estoy autenticado en FlowSync, **When** inicio la conexión con Google y autorizo permisos, **Then** mi cuenta queda conectada.
2. **Given** que cancelo o falla la autorización, **When** termina el flujo OAuth, **Then** el sistema informa que la conexión no se completó.
3. **Given** que la conexión es exitosa, **When** regreso a FlowSync, **Then** el estado de integración aparece como conectado.

---

**US-14: Crear eventos en Google desde tareas con fecha**
- **Como** usuario con Google conectado,
- **Quiero** que las tareas con fecha límite creen eventos en mi Google Calendar,
- **Para** no duplicar manualmente mis pendientes en dos herramientas.

*Criterios de Aceptación:*
1. **Given** que tengo Google conectado, **When** creo una tarea con fecha límite, **Then** FlowSync crea el evento correspondiente en mi Google Calendar.
2. **Given** que creo una tarea sin fecha límite, **When** se guarda la tarea, **Then** no se crea evento en Google Calendar.
3. **Given** que el evento fue creado, **When** consulto mi calendario, **Then** veo el evento asociado a la tarea.

---

**US-15: Actualizar evento al cambiar fecha de tarea**
- **Como** usuario con Google conectado,
- **Quiero** que al cambiar la fecha de una tarea se actualice su evento,
- **Para** mantener calendario y tareas alineados.

*Criterios de Aceptación:*
1. **Given** una tarea con fecha ya sincronizada, **When** cambio la fecha límite en FlowSync, **Then** el evento correspondiente en Google Calendar se actualiza.
2. **Given** que quito la fecha límite de una tarea previamente sincronizada, **When** guardo el cambio, **Then** se elimina o ajusta el evento según la regla de producto definida para MVP *(asumido)*.
3. **Given** que la actualización fue exitosa, **When** abro Google Calendar, **Then** la fecha del evento coincide con la fecha de la tarea.

---

**US-16: Gestionar evento al completar o borrar tarea**
- **Como** usuario con Google conectado,
- **Quiero** que completar o borrar una tarea impacte su evento asociado,
- **Para** evitar información desactualizada en el calendario.

*Criterios de Aceptación:*
1. **Given** una tarea sincronizada, **When** la marco como `completed`, **Then** el evento en Google Calendar se elimina o se marca según la regla definida para MVP.
2. **Given** una tarea sincronizada, **When** la borro en FlowSync, **Then** el evento correspondiente en Google Calendar se elimina.
3. **Given** que no existe evento asociado, **When** completo o borro la tarea, **Then** la operación en FlowSync finaliza sin bloquear al usuario *(asumido)*.

---

**US-17: Desconectar cuenta de Google**
- **Como** usuario con Google conectado,
- **Quiero** desconectar mi cuenta cuando lo necesite,
- **Para** detener la sincronización sin perder mis tareas.

*Criterios de Aceptación:*
1. **Given** que mi cuenta de Google está conectada, **When** selecciono desconectar y confirmo, **Then** FlowSync detiene nuevas operaciones de sincronización.
2. **Given** que desconecté Google, **When** reviso mis tareas en FlowSync, **Then** siguen disponibles sin borrado.
3. **Given** que la desconexión fue exitosa, **When** consulto el estado de integración, **Then** aparece como no conectado.

---

**US-18: Tolerancia a fallos de la API de Google**
- **Como** usuario con Google conectado,
- **Quiero** que mis tareas se guarden aunque falle Google Calendar,
- **Para** no perder trabajo por errores externos.

*Criterios de Aceptación:*
1. **Given** que Google Calendar API está caída o responde error, **When** creo/edito una tarea en FlowSync, **Then** la tarea se guarda correctamente en FlowSync.
2. **Given** que una sincronización falla, **When** termina la operación de tarea, **Then** el sistema marca esa sincronización para reintento posterior.
3. **Given** que ocurre una falla de sincronización, **When** el usuario finaliza su acción, **Then** recibe un mensaje claro de que la tarea se guardó pero la sincronización quedó pendiente *(asumido)*.
4. **Given** que el sistema recupera conectividad con Google, **When** se ejecuta el proceso de reintento, **Then** intenta sincronizar las operaciones pendientes.

---

**Épica: Calidad, Privacidad y Usabilidad MVP**

**US-19: Privacidad y aislamiento de datos**
- **Como** usuario autenticado,
- **Quiero** que mis tareas y credenciales de integración sean privadas,
- **Para** confiar en que nadie más accede a mi información.

*Criterios de Aceptación:*
1. **Given** dos usuarios distintos, **When** uno consulta tareas o exporta datos, **Then** nunca obtiene información del otro usuario.
2. **Given** que un usuario intenta acceder a recursos de otro por manipulación de identificadores, **When** el backend valida permisos, **Then** rechaza la solicitud.
3. **Given** que existen tokens de Google vinculados a usuarios, **When** se almacenan y usan, **Then** se tratan de forma segura y no se exponen en respuestas de cliente.

---

**US-20: Experiencia responsive y errores comprensibles**
- **Como** usuario final,
- **Quiero** usar FlowSync en escritorio y móvil con mensajes claros,
- **Para** operar sin fricción técnica en cualquier dispositivo.

*Criterios de Aceptación:*
1. **Given** que ingreso desde navegador móvil o escritorio, **When** uso las vistas principales (auth, listado, creación/edición), **Then** la interfaz es usable y funcional.
2. **Given** que cometo un error de validación (email inválido, contraseña corta, campo obligatorio), **When** envío el formulario, **Then** veo un mensaje comprensible orientado a la corrección.
3. **Given** que ocurre un error funcional, **When** el sistema responde, **Then** no muestra trazas técnicas ni mensajes crípticos al usuario.

---

**US-21: Trazabilidad de sincronización para diagnóstico**
- **Como** equipo de soporte/producto,
- **Quiero** registrar las operaciones de sincronización con Google,
- **Para** diagnosticar fallos y medir fiabilidad del MVP.

*Criterios de Aceptación:*
1. **Given** que se ejecuta una operación de sincronización, **When** finaliza (éxito o error), **Then** el sistema registra el resultado en logs.
2. **Given** que una sincronización falla, **When** se revisan logs, **Then** existe información suficiente para identificar la causa funcional del fallo *(asumido)*.
3. **Given** que hay reintentos de sincronización, **When** se procesan, **Then** cada intento también queda registrado.

---

Si quieres, en el siguiente paso puedo convertir estas historias en un backlog priorizado (Must/Should) y con dependencias funcionales para que ingeniería y QA puedan planificar el Sprint 1 del MVP.