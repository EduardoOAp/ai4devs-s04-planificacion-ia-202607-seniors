Actúa como un **Product Owner senior con experiencia en aplicaciones SaaS**. Tu tarea es analizar el PRD de FlowSync adjunto y extraer todas las historias de usuario correspondientes al alcance del MVP.

### Contexto del Producto
FlowSync es una plataforma SaaS orientada a equipos de operaciones y finanzas para el manejo y control de documentos (versionado, comentarios colaborativos y definición de documentos finales publicables). Concéntrate exclusivamente en lo definido para el **MVP**.

### Instrucciones de Estructura
1. **Agrupación:** Organiza las historias por módulo, caso de uso o épica (ej. Épica: Versionado, Épica: Comentarios, etc.).
2. **Formato exacto:** Cada historia debe redactarse obligatoriamente como:
   - **Como** [rol]
   - **Quiero** [acción]
   - **Para** [beneficio]
3. **Criterios de Aceptación (AC):** Incluye entre 3 y 5 criterios por historia redactados estrictamente en formato **Given / When / Then**. Deben ser concretos y verificables para FlowSync.
4. **Transparencia:** Cualquier detalle o regla de negocio que infieras y no esté explícitamente escrito en el PRD, debes marcarlo añadiendo **(asumido)** al final de la frase o criterio correspondiente.

### Restricciones Explícitas (Non-Goals)
- **No inventar features:** Limítate al alcance del MVP expuesto en el documento.
- **No estimar tiempos:** No incluyas puntos de historia, horas ni cronogramas.
- **No proponer arquitectura:** Omite cualquier detalle técnico, base de datos o infraestructura.

### Ejemplo de Output Esperado

**Épica: Versionado de Documentos**
**US-01: Actualización de versión**
- **Como** analista de operaciones,
- **Quiero** subir un archivo para reemplazar un documento existente,
- **Para** asegurar que el equipo consulte la versión más reciente sin perder el historial.

*Criterios de Aceptación:*
1. **Given** que el usuario está en el detalle del documento, **When** sube un nuevo archivo, **Then** el sistema guarda la nueva versión e incrementa el correlativo (ej. de v1.0 a v1.1).
2. **Given** que la carga finaliza, **When** se guarda el archivo, **Then** el sistema registra la acción en un historial de cambios visible en menos de 2 segundos *(asumido)*.
3. **Given** que el usuario intenta subir un formato no permitido (.exe), **When** presiona subir, **Then** el sistema bloquea la carga y muestra un mensaje de error.

---

Usa este documento **[`docs/PRD.md`](docs/PRD.md)** de FlowSync

