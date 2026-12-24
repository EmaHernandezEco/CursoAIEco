# Story: Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente
**ID:** SCRUM-13
**Epic:** SCRUM-6
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de contar con un turno confirmado y sesión activa. |
| Negociable | Sí | Confirmación modal y presentación del botón de cancelación son negociables. |
| Valiosa | Sí | Permite gestionar imprevistos del profesional y liberar el horario automáticamente. |
| Estimable | Parcial | Falta definir si el profesional debe indicar un motivo de cancelación y si se envía al cliente (`TBD` en `03` §6.3). |
| Pequeña | Sí | Cubre únicamente la acción de cancelar un turno desde el panel (`POST /api/appointments/[id]/cancel`). |
| Testeable | Sí | Verificable por cambio de estado a `cancelled`, reaparición del slot público, rechazo de turnos pasados/ajenos y correo al cliente. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Cancelación exitosa de un turno futuro por el profesional (Happy Path)
**Given** que el profesional tiene sesión activa y un turno futuro en estado `confirmed` en su agenda
**When** ejecuta la cancelación de ese turno desde su panel (`POST /api/appointments/[id]/cancel`)
**Then** el turno cambia a estado `cancelled` en `appointments`
**And** el horario vuelve a aparecer como disponible en la página pública (si corresponde a la disponibilidad recurrente y no está bloqueado)
**And** el sistema envía un correo de aviso de cancelación al cliente final afectado

### Escenario 2: Intento de cancelar un turno en el pasado (Regla de Negocio)
**Given** que el profesional visualiza un turno cuya fecha y hora ya pasaron
**When** intenta cancelar ese turno desde el panel o vía `POST /api/appointments/[id]/cancel`
**Then** el sistema rechaza la cancelación y mantiene intacto el estado del turno, informando que no se pueden cancelar turnos pasados

### Escenario 3: Intento de cancelar un turno ya cancelado o perteneciente a otro profesional (Caso Borde)
**Given** que un turno ya está en estado `cancelled` o pertenece a un `professional_id` diferente
**When** el profesional intenta invocar `POST /api/appointments/[id]/cancel` sobre ese ID
**Then** el sistema rechaza la operación (por validación de estado o política RLS) sin alterar datos ajenos ni disparar correos duplicados

### Escenario 4: Turno cancelado dentro de un rango bloqueado no se reabre al público (Caso Borde)
**Given** que el profesional tiene un turno futuro dentro de un rango que también posee un bloqueo activo en `time_blocks`
**When** cancela ese turno desde su panel
**Then** el turno pasa a `cancelled` y se notifica al cliente, pero el horario continúa sin ofrecerse en la página pública mientras el bloqueo siga activo

## Notas de QA
* **Verificación de correo:** usar una casilla descartable como correo del cliente para confirmar recepción del aviso de cancelación (revisando carpeta de spam).
* **Dependencia con `SCRUM-19`:** la validación detallada del contenido y destinatario único del correo de cancelación se coordina con `SCRUM-19`.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Cancelación por el profesional, restricción de no cancelar turnos pasados, cambio a `cancelled`, liberación del horario y aviso a la otra parte | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.2, §6.3, §7 (borrador histórico) |
| Endpoint `POST /api/appointments/[id]/cancel`, política RLS de update solo al dueño, recálculo de slots y correo de cancelación | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `row level security`, `slots`, `endpoints`, `mails` |
| Agrupación de la cancelación del profesional dentro del área de agenda | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:09:37`–`00:09:54` |
| Confirmación visual en UI, mensaje ante turno pasado y rechazo idempotente de turno ya cancelado | **Hipótesis** — ningún documento detalla la UX de confirmación ni los mensajes de error en esta acción |

## Contradicciones detectadas
* Ninguna detectada.

## Preguntas abiertas
* ¿Debe el profesional indicar un motivo al cancelar un turno y mostrarse dicho motivo en el correo al cliente (`TBD` en `03-especificacion-funcional-v0.3.md` §6.3)?
* ¿Se requiere un diálogo de confirmación antes de ejecutar la cancelación desde el panel para evitar cancelaciones accidentales?
* ¿Existe alguna ventana mínima de aviso para que el profesional cancele un turno o puede hacerlo hasta el momento de inicio?
