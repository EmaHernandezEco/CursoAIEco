# Story: Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente
**ID:** SCRUM-13
**Epic:** SCRUM-6
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de contar con un turno confirmado y sesión activa. |
| Negociable | Sí | El tipo de diálogo de confirmación (nativo vs. modal) y el posible motivo opcional son negociables. |
| Valiosa | Sí | Permite gestionar imprevistos del profesional, liberar el horario y avisar al cliente. |
| Estimable | Parcial | Se verificó `POST /api/appointments/[id]/cancel`, confirmación nativa sin motivo y respeto de `time_blocks`; siguen bloqueados/pendientes la entrega real del correo al cliente (fallo en Producción), el refresco de los KPIs en `/dashboard` y la regla sobre motivo opcional (`TBD` en v0.3 §6.3). |
| Pequeña | Sí | Cubre exclusivamente la acción de cancelar un turno desde el panel (`POST /api/appointments/[id]/cancel`). |
| Testeable | Sí | Verificable por cambio de estado a `cancelled`, actualización de UI/KPIs, cálculo de slots con y sin bloqueo, rechazo de turnos pasados/ajenos y recepción de correo. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Cancelación exitosa de un turno futuro por el profesional (Happy Path)
**Given** que el profesional tiene sesión activa en `/dashboard` y un turno futuro en estado `confirmed` dentro de un rango no bloqueado
**When** pulsa `"Cancelar"` y confirma la acción *(diálogo nativo observado: `"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."`)*
**Then** el sistema invoca `POST /api/appointments/[id]/cancel` (HTTP `200`), cambia el turno a `cancelled` en `appointments` y lo remueve de `"Próximas Citas"` actualizando también los KPI (`"Citas Hoy"` y `"Próxima Cita"`)
**And** el horario vuelve a aparecer como disponible en la página pública `/<slug>`
**And** el sistema entrega un correo de aviso de cancelación al cliente final afectado *(hoy fallando en Producción: `0` correos recibidos en Mailinator)*

### Escenario 2: Cancelar confirmación mantiene el turno intacto (Caso Borde)
**Given** que el profesional tiene un turno futuro `confirmed` en `/dashboard`
**When** pulsa `"Cancelar"` y rechaza/cancela el diálogo de confirmación
**Then** no se invoca `POST /api/appointments/[id]/cancel`, el turno permanece en estado `confirmed` y no se envía ningún correo *(comportamiento pendiente de verificación en vivo — Hipótesis)*

### Escenario 3: Turno cancelado dentro de un rango bloqueado no se reabre al público (Caso Borde)
**Given** que el profesional tiene un turno futuro (`10:00`) dentro de un rango que posee un bloqueo activo en `time_blocks` (`09:00–11:00`)
**When** cancela ese turno desde `/dashboard`
**Then** el turno pasa a `cancelled` y desaparece de `"Próximas Citas"`, pero el slot `10:00` continúa sin ofrecerse en `/<slug>` mientras el bloqueo siga activo

### Escenario 4: Intento de cancelar un turno en el pasado (Regla de Negocio)
**Given** que existe un turno cuya fecha y hora ya pasaron
**When** el profesional intenta cancelarlo desde el panel o invocando directamente `POST /api/appointments/[id]/cancel`
**Then** el sistema rechaza la cancelación con HTTP `400` sin alterar el estado del turno e informa que no se pueden cancelar turnos pasados *(mensaje exacto pendiente de definir — Hipótesis)*

### Escenario 5: Intento de cancelar un turno ya cancelado o perteneciente a otro profesional (Caso Borde / Seguridad)
**Given** que un turno ya está en estado `cancelled` o pertenece a un `professional_id` diferente
**When** el profesional intenta invocar `POST /api/appointments/[id]/cancel` sobre ese ID
**Then** el sistema rechaza la operación (HTTP `400`/`403`/`404` según política RLS y validación de estado) sin alterar datos ajenos ni enviar correos duplicados *(códigos HTTP exactos a validar en Capa API — Hipótesis)*

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Al pulsar `"Cancelar"` sobre el turno `QA Cliente Eco` (`24 de diciembre`, `10:00`) en `/dashboard`, aparece un diálogo nativo `confirm` con el texto literal `"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."` (sin campo de motivo). Al aceptar, invoca `POST /api/appointments/38c990de-ab86-44f2-a6b1-37ea59fa59e1/cancel` (HTTP `200`), desaparece la cita de `"Próximas Citas"` mostrando `"No tienes citas próximas"`, pero los KPI superiores permanecen en `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` | `evidence/2026-12-24-cancelacion-completada.png` | Coincide con `POST /api/appointments/[id]/cancel` (`04-notas-tecnicas.md`); **ningún documento especificaba** este texto de confirmación ni la ausencia de motivo (`TBD` en `03` §6.3), y la permanencia de `"Citas Hoy: 1"` / `"Próxima Cita: 10:00"` sugiere un defecto de refresco/filtro |
| Con el bloqueo `09:00–11:00` aún activo para el `24/12/2026`, la página pública `/qa-curso-eco-2026-147` sigue ocultando las `10:00` (ofrece solo `11:00` a `16:00`), evitando reabrir un horario bloqueado | `evidence/2026-12-24-cancelacion-slot-sigue-bloqueado.png` | Consistente con el cálculo de slots descontando `time_blocks` (`04-notas-tecnicas.md` · `slots`) y el Escenario 3 |
| Al revisar el buzón público de Mailinator del cliente (`qa-cliente-20261223@mailinator.com`) tras la cancelación exitosa (`HTTP 200`), la bandeja permaneció vacía (`"[ This Inbox is Currently Empty ]"`) — **no se recibió ningún correo de aviso de cancelación** | `evidence/2026-12-24-mailinator-aviso-cancelacion.png` | **Contradice** `03-especificacion-funcional-v0.3.md` §6.3/§7 y `04-notas-tecnicas.md` · `mails`, que exigen notificar por correo al cliente al cancelar (coincide con el fallo general de entrega de correos observado el 23/12/2026 en `SCRUM-17`/`SCRUM-18`) |

## Notas de QA
* **Pendiente por verificar:** liberación del slot en ausencia de bloqueo (Escenario 1 completo), rechazo al cancelar confirmación (Escenario 2), rechazo al intentar cancelar un turno en el pasado (Escenario 4), rechazo ante turno ya cancelado o ajeno vía API (Escenario 5), y entrega real del correo de aviso cuando se corrija el proveedor de correo (Resend).
* **Dependencia con `SCRUM-19`:** la validación detallada del contenido y entrega del correo de cancelación depende de resolver el fallo de correo transaccional en Producción.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Cancelación por el profesional, restricción de no cancelar turnos pasados, cambio a `cancelled`, liberación del horario y aviso a la otra parte | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.2, §6.3, §7 (borrador histórico) |
| Endpoint `POST /api/appointments/[id]/cancel`, política RLS de update solo al dueño, recálculo de slots y correo de cancelación | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `row level security`, `slots`, `endpoints`, `mails` |
| Agrupación de la cancelación del profesional dentro del área de agenda | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:09:37`–`00:09:54` |
| Confirmación nativa `"¿Estás seguro de que deseas cancelar esta cita?..."`, llamada `POST /api/appointments/.../cancel` (`200`), vaciado de `"Próximas Citas"` y desincronización de KPIs | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-cancelacion-completada.png` |
| Mantenimiento del horario `10:00` oculto en `/qa-curso-eco-2026-147` al seguir activo el bloqueo `09:00–11:00` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-cancelacion-slot-sigue-bloqueado.png` |
| Ausencia de correo de aviso de cancelación en Mailinator (`qa-cliente-20261223@mailinator.com`) tras cancelar el turno | **Observado** — Producción (`https://cita-ai.vercel.app/`) y Mailinator, 24/12/2026. Evidencia: `evidence/2026-12-24-mailinator-aviso-cancelacion.png` |
| Cancelar diálogo sin efecto, actualización inmediata de KPIs y códigos HTTP exactos ante turno pasado/ya cancelado/ajeno | **Hipótesis** — aún no verificado en vivo ni especificado en documentos |

## Contradicciones detectadas
* **Envío de correo de aviso al cliente:** `03-especificacion-funcional-v0.3.md` (§6.3, §7) y `04-notas-tecnicas.md` (`mails`) establecen envío automático de correo al cliente al cancelar, mientras en Producción (24/12/2026) no llegó ningún correo al buzón Mailinator del cliente tras recibir `200 OK` en `POST /api/appointments/[id]/cancel`.

## Preguntas abiertas
* ¿Por qué los correos transaccionales (tanto reserva como cancelación) no llegan a Mailinator desde Producción?
* ¿Es un defecto que los KPI `"Citas Hoy"` y `"Próxima Cita"` no se actualicen tras cancelar una cita en `/dashboard`?
* ¿Debe el profesional indicar un motivo al cancelar un turno y mostrarse dicho motivo en el correo al cliente (`TBD` en `03-especificacion-funcional-v0.3.md` §6.3), o queda definitivo el diálogo nativo sin motivo?
* ¿Existe alguna ventana mínima de aviso para que el profesional cancele un turno o puede hacerlo hasta el momento de inicio?
