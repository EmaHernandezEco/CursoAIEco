# Reporte de Inspección de Requisitos: Cancelación de turno por el profesional

**Historia:** SCRUM-13 (Epic SCRUM-6)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema y al PRD — Bloqueante (Análisis 4 y 5) | `prd.md` §3 Feature 4 y Escenario 1 exigen avisar por correo al cliente al cancelar, pero tras `POST /api/appointments/.../cancel` (`200`) el 24/12/2026, el buzón Mailinator del cliente (`qa-cliente-20261223@mailinator.com`) quedó completamente vacío (`0` correos). | Bloquear aprobación hasta diagnosticar y reparar el envío transaccional en Producción (Resend / dominio remitente). |
| 2 | Contradice al sistema (Análisis 5) | Tras cancelar exitosamente el turno, `"Próximas Citas"` se vació pero los KPI `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` en `/dashboard` permanecieron sin actualizarse. | Exigir sincronización/revalidación completa del estado del panel al completar `POST /api/appointments/[id]/cancel`. |
| 3 | Ambigüedad / Observado sin documento (Análisis 1 y 5) | Producción usa `window.confirm` nativo (`"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."`) sin campo de motivo; ningún documento decidió si se requiere motivo (`TBD` en v0.3 §6.3) ni si existe ventana mínima de aviso. | Confirmar con Producto si se mantiene el flujo sin motivo y si se reemplaza `confirm` nativo por un modal integrado. |
| 4 | Casos Borde sin verificar (Análisis 2 y 6) | No se especifican los códigos HTTP ni mensajes exactos ante intento de cancelar un turno pasado, un turno ya cancelado, un turno de otro profesional (RLS) o cuando falla el proveedor de correo mientras la BD sí actualiza el estado. | Definir contrato HTTP (`400`/`403`/`404`/`409`) y política de resiliencia ante fallo de correo (hipótesis a confirmar). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Cancelación exitosa de turno futuro sin bloqueo
**Given** que el profesional tiene sesión activa y un turno futuro `confirmed` fuera de un `time_block`
**When** pulsa `"Cancelar"` y confirma la acción (confirmación nativa o modal y motivo opcional según defina Producto)
**Then** `POST /api/appointments/[id]/cancel` devuelve HTTP `200`, actualiza `status = 'cancelled'`, remueve el turno de `"Próximas Citas"` y actualiza `"Citas Hoy"` / `"Próxima Cita"`
**And** el horario vuelve a ofrecerse en `/<slug>` y el cliente recibe el correo de aviso de cancelación

### Escenario 2: Turno cancelado dentro de un rango bloqueado
**Given** que el turno futuro coincide con un bloqueo activo en `time_blocks`
**When** el profesional cancela ese turno
**Then** el turno pasa a `cancelled` y se notifica al cliente, pero el slot sigue oculto en `/<slug>` mientras el bloqueo permanezca activo

### Escenario 3: Rechazo ante cancelación del diálogo, turno pasado, ya cancelado o ajeno
**Given** que el profesional cancela el diálogo, o intenta invocar `POST /api/appointments/[id]/cancel` sobre un turno pasado, ya `cancelled` o perteneciente a otro profesional
**Then** no se modifica ningún registro ni se envían correos (devolviendo HTTP `400`/`403`/`404` según corresponda en API — hipótesis)
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — fallo de entrega de correo de cancelación confirmado en Producción (deja al cliente sin aviso) y KPIs desincronizados en `/dashboard`.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-13-cancelacion-turno-por-profesional/story.md` |
| Aviso obligatorio a la contraparte al cancelar | `.context/architecture/prd.md` · §3 Feature 4, §4 Cancelación |
| `POST /api/appointments/.../cancel` (`200`), diálogo nativo sin motivo, KPIs desincronizados, slot `10:00` oculto por bloqueo y bandeja Mailinator vacía | **Observado** — Producción (`https://cita-ai.vercel.app/`) y Mailinator, 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-13-cancelacion-turno-por-profesional/evidence/2026-12-24-mailinator-aviso-cancelacion.png` |
| Contratos HTTP de error (`400`/`403`/`404`) y política ante fallo de envío de correo | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Entrega de aviso al cliente:** exigida por `prd.md` §3 Feature 4 y v0.3 §6.3/§7, incumplida en Producción el 24/12/2026 (`0` correos en Mailinator).

## Preguntas abiertas
* ¿Cuál es la causa raíz del fallo de envío de correos transaccionales en Producción y qué debe ocurrir si la BD cancela pero el proveedor de correo falla?
* ¿Se requiere motivo de cancelación opcional (`TBD` en v0.3 §6.3) y ventana mínima de aviso?
* ¿Se corregirá la desincronización de `"Citas Hoy"` y `"Próxima Cita"` tras cancelar?
