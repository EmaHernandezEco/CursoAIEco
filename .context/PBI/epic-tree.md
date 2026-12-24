# Índice del Backlog

**Origen:** `.context/architecture/prd.md`
**Fuentes del backlog:** documentación local (`.context/Confluence-corporativo/`, incluida `documentacion para QA/`, y entregables de `.context/`) y consulta a Jira/Confluence (`https://hernandezemanuel11.atlassian.net/`, proyecto `SCRUM`)
**Tipo de proyecto:** Brownfield
**Fecha:** 23/12/2026

| Epic | Stories | Sin verificar | Estado de sincronización |
| :--- | :--- | :--- | :--- |
| [SCRUM-1] [Epic] Cuenta y acceso del profesional | 4 | 4 | Sincronizado con Jira |
| [SCRUM-6] [Epic] Disponibilidad, agenda y gestión de turnos | 4 | 4 | Sincronizado con Jira |
| [SCRUM-7] [Epic] Página pública y auto-reserva del cliente | 3 | 3 | Sincronizado con Jira |
| [SCRUM-8] [Epic] Cancelación pública y notificaciones por correo | 3 | 3 | Sincronizado con Jira |
| [SCRUM-9] [Epic] Gestión de clientes y límite del plan gratuito | 4 | 4 | Sincronizado con Jira |

## Epics identificadas, pendientes de desglosar

* Ninguna: el backlog está desglosado entero

## Pendiente de subir a Jira

* Ninguna: todo sincronizado (`SCRUM-1` a `SCRUM-23` creados en `https://hernandezemanuel11.atlassian.net/`, proyecto `SCRUM`, con jerarquía `Epic → Historia` y etiqueta `sin-verificar` en todas las historias)

## Pendiente de verificar contra la aplicación

Las **18 historias** nacen en estado `Sin verificar` (etiqueta `sin-verificar` en Jira) y deben contrastarse contra la aplicación real mediante la skill `documentar-historia`:

* **SCRUM-2** — Registro de profesional y generación automática de URL pública (`slug`): confirmar validaciones reales, redirección, colisiones de `slug`, correo de bienvenida y mensajes ante correos rechazados (#15).
* **SCRUM-3** — Inicio de sesión, cierre de sesión y protección de acceso al panel: confirmar mensaje ante credenciales inválidas, cookies/`middleware.ts` y si persiste el acceso al panel tras cerrar sesión (#69).
* **SCRUM-4** — Recuperación de contraseña del profesional: confirmar mensaje uniforme sin enumeración, vigencia de 1 hora (PKCE) y manejo de enlaces vencidos o reutilizados.
* **SCRUM-5** — Visualización y copia de la URL pública del profesional en el panel: comprobar si la URL pública ya se muestra y se puede copiar o continúa ausente (#38, #44).
* **SCRUM-10** — Configuración de disponibilidad recurrente y duración estándar: confirmar validaciones de solapamiento, reemplazo completo al guardar y cálculo de slots.
* **SCRUM-11** — Bloqueo de días y horarios puntuales: confirmar alta/consulta/eliminación de bloqueos, uso real de `reason` y comportamiento frente a turnos ya confirmados (#52, #58).
* **SCRUM-12** — Consulta de la agenda de turnos del profesional: confirmar vista disponible (diaria/semanal/mensual #57), datos mostrados, aislamiento por profesional y zonas horarias.
* **SCRUM-13** — Cancelación de turno por el profesional: confirmar restricción de turnos pasados, liberación del slot y envío de aviso al cliente.
* **SCRUM-14** — Consulta pública de disponibilidad semanal sin cuenta: confirmar acceso sin login en `https://cita-ai.vercel.app/<slug>`, exclusión de turnos/bloqueos/pasado y uso móvil.
* **SCRUM-15** — Creación de reserva sin cuenta y confirmación inmediata: confirmar validaciones del formulario público, estado `confirmed` y pantalla de confirmación.
* **SCRUM-16** — Prevención de superposición, control de concurrencia y zonas horarias: confirmar mensaje ante colisión (#41), conservación de datos y reservas desde otros husos horarios (#33, #35).
* **SCRUM-17** — Cancelación pública por enlace del correo: confirmar que el enlace ya no devuelve 404/error de permisos (#19, #24, #26), liberación del slot y casos borde (turno ya cancelado/pasado/inexistente).
* **SCRUM-18** — Correos de confirmación al cliente y aviso al profesional al reservar: confirmar llegada, contenido con enlace funcional de cancelación, latencia síncrona y entregabilidad/spam (#66).
* **SCRUM-19** — Correo de aviso de cancelación a la contraparte: confirmar disparo en ambos sentidos (cliente y profesional), destinatario único y entregabilidad/spam (#55).
* **SCRUM-20** — Listado y carga manual de clientes por el profesional: confirmar listado en panel, flujo de alta manual y bloqueo por límite (#50).
* **SCRUM-21** — Conteo y aplicación del límite de 10 clientes únicos del plan gratuito: confirmar conteo por correo (no por turnos), continuidad para clientes existentes (#46) y respuesta `LIMIT_REACHED` (403) al cliente #11.
* **SCRUM-22** — Experiencia del cliente final número 11 bloqueado: confirmar mensaje real mostrado al cliente (#61) y que el horario no quede ocupado.
* **SCRUM-23** — Correo celebratorio y banner de límite en el panel del profesional: confirmar texto del correo, presencia del banner, etiqueta real del botón y acción al hacer clic.

## Contradicciones detectadas

* **URL de la plataforma y páginas públicas:** `01-minuta-kickoff.md`, `03-especificacion-funcional-v0.3.md` (§3.4) y `04-notas-tecnicas.md` usan `cita.ai/<slug>`, mientras que `nota-ambientes-y-accesos.md` (21/05/2026) y `business-model.md` (15/10/2026) indican que `cita.ai` está comprado pero sin apuntar y que la URL efectiva es `https://cita-ai.vercel.app/<slug>`. **Se tomó `nota-ambientes-y-accesos.md`** por ser la fuente más reciente sobre la operación real.
* **Ambientes de prueba (UAT vs. Producción):** `03-especificacion-funcional-v0.3.md` (§11) y `04-notas-tecnicas.md` (30/10/2025) describen UAT y Producción separados; `nota-ambientes-y-accesos.md` (21/05/2026) aclara que UAT dejó de usarse y que existe un único ambiente con datos reales, sin backups propios ni restauración. **Se tomó `nota-ambientes-y-accesos.md`** por ser posterior y desdecir las notas previas.
* **Organización del producto en áreas / Epics:** `resumen-automatico-reunion-2026-05-19.md` propone 3 áreas (cuenta, agenda, página pública); `transcripcion-reunion-2026-05-19.md` (fuente primaria del mismo día) registra 4 áreas de Sol (cuenta, agenda, página pública, correos) más una quinta aparte para el límite del plan gratuito pedida por Fernando. **Se tomó la transcripción** como fuente primaria, consolidando 5 Epics.
* **Recordatorio del día anterior:** `01-minuta-kickoff.md`, `03-especificacion-funcional-v0.3.md` (§7) y `resumen-automatico-reunion-2026-05-19.md` lo presentan como requisito o incluido en la próxima iteración; `04-notas-tecnicas.md`, `05-hilo-mail-cambio-de-alcance.md` y `transcripcion-reunion-2026-05-19.md` (`00:14:24`) confirman que no está implementado y queda afuera por tercera vez. **Se tomó la transcripción** como decisión más reciente y fuente primaria, dejando el recordatorio fuera de las Epics activas.
* **Turnos duplicados:** `06-tickets-soporte-resumen.md` (#33) y `resumen-automatico-reunion-2026-05-19.md` atribuyen ambos casos a zona horaria y los dan por resueltos; `transcripcion-reunion-2026-05-19.md` (`00:03:16`–`00:03:58`) aclara que en el primer caso uno de los turnos se cargó a mano y Diego solo asumió la causa. **Se tomó la transcripción:** segundo caso resuelto, causa del primero sin confirmar.
* **Proveedor de correo:** `01-minuta-kickoff.md` menciona SendGrid, `04-notas-tecnicas.md` el servicio integrado de Supabase y `05-hilo-mail-cambio-de-alcance.md` (28/02/2026) Resend. **Sin resolver definitivamente en ejecución**, aunque `05-hilo-mail-cambio-de-alcance.md` es la fuente más reciente (sin dominio propio verificado).
* **Nombre del botón del límite del plan gratuito:** `01-minuta-kickoff.md` dice «Solicitar Upgrade», `03-especificacion-funcional-v0.3.md` dice «Ver Opciones» y `05-hilo-mail-cambio-de-alcance.md` decide «Más información sobre el Plan Pro». **Se prioriza `05-hilo-mail-cambio-de-alcance.md`** como decisión más reciente, manteniendo la discrepancia abierta hasta verificar en la aplicación.
* **Vigencia de la especificación v0.3:** `03-especificacion-funcional-v0.3.md` sigue marcada como borrador y fue declarada desactualizada en `05-hilo-mail-cambio-de-alcance.md`, `transcripcion-reunion-2026-05-19.md` y `prd.md`. Sus reglas detalladas se toman como referencia histórica sujeta a verificación contra la aplicación.

## Preguntas abiertas

* **Limitación de exploración en esta corrida:** no se recorrió la aplicación en vivo (`https://cita-ai.vercel.app`) con el MCP de Playwright. Tal como advierte `hilo-mail-alcance-qa.md`, pueden existir funcionalidades o cambios introducidos desde mayo de 2026 que ningún documento menciona y que aún no están reflejados en este backlog.
* **Fuente faltante:** en `transcripcion-reunion-2026-05-19.md`, Sol menciona una lista de puntos sin definir que enviaría ese mismo día; ese documento no existe en el repositorio ni en Confluence.
* **Cuenta y acceso (`SCRUM-1`):** política de bloqueo por intentos fallidos de login (`TBD`), estado actual del ticket #69 (acceso al panel tras cerrar sesión), dominios de correo rechazados y texto exacto de error (#15), flujo ante enlace de recuperación vencido o reutilizado, ubicación/diseño del control para mostrar y copiar la URL pública en el panel (`SCRUM-5`) y si el profesional podrá editar su `slug`.
* **Disponibilidad, agenda y turnos (`SCRUM-6`):** qué debe ocurrir con turnos ya confirmados al bloquear un período (#52, #58); si la duración debe restringirse a múltiplos de 5 o 15 minutos (`TBD`); si el profesional debe indicar un motivo al cancelar y si se muestra al cliente (`TBD`); soporte para horarios que cruzan medianoche; necesidad de vista mensual (#57) y estado *No se presentó* (#71); existencia/flujo de carga manual de turnos por el profesional.
* **Página pública y auto-reserva (`SCRUM-7`):** anticipación máxima para reservar (#63); validaciones y textos de error exactos del formulario público; causa del primer caso de turno duplicado (#33) y adopción de transacción atómica en PostgreSQL; matriz de navegadores/dispositivos móviles soportados; reserva para un tercero (#40, entrevista 6); rate limiting en `/api/public/appointments`.
* **Cancelación pública y correos (`SCRUM-8`):** ventana mínima para cancelar (hoy hasta un minuto antes); mecanismo seguro de autorización para cancelaciones públicas sin depender solo del ID con *service role*; proveedor de correo efectivamente activo y verificación de dominio propio para evitar spam (#55, #66); paso a envío asíncrono; prioridad y financiamiento del recordatorio del día anterior.
* **Clientes y límite del plan gratuito (`SCRUM-9`):** aislamiento real de `clients` por profesional dado `clients.email` único global; endpoint y validaciones de carga manual de clientes; texto mejorado para el cliente #11 (#61); etiqueta definitiva y feedback al hacer clic en el botón del banner; precio, alcance y cobro del futuro Plan Pro.
* **Dominio, landing y entorno de pruebas:** cuándo se apuntará `cita.ai` al hosting, si existirá landing pública en `/` (hoy redirige a `/login`), y si existe un entorno aislado con backups para verificar historias sin impactar datos ni enviar correos reales.
