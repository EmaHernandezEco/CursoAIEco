# Bug: [Correos Transaccionales] No se entregan correos de confirmación, aviso ni cancelación en Producción, bloqueando el enlace de cancelación pública (#55, #66)

**ID:** SCRUM-43
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Los correos transaccionales disparados por el backend (confirmación de reserva con enlace de cancelación al cliente, aviso de reserva al profesional y aviso de cancelación a la contraparte) no llegan a casillas en Mailinator en Producción, aunque `/booking/success` le indica al usuario que revise su correo y la API responde HTTP `201`/`200` sin error. Este defecto impide utilizar el flujo público de cancelación y bloquea la verificación completa de `SCRUM-17`, `SCRUM-18` y `SCRUM-19`, agravando los incidentes previos `#55` y `#66`.

## Pasos para Reproducir
1. Abrir `https://cita-ai.vercel.app/qa-curso-eco-2026-147` (profesional descartable `qa-eco-20261223@mailinator.com`).
2. Confirmar una reserva de turno con el cliente descartable `qa-cliente-20261223@mailinator.com` (`POST /api/public/appointments` → `201 Created`).
3. Confirmar en `/booking/success` el mensaje que refiere al correo enviado con el enlace de cancelación.
4. Inspeccionar las casillas públicas de Mailinator del cliente y del profesional durante más de 18 minutos.
5. Repetir la comprobación tras cancelar un turno desde el panel profesional (`SCRUM-13`).

## Resultados
* **Esperado:** El sistema debería entregar el correo de confirmación con enlace de cancelación al cliente, el aviso al profesional y el aviso de cancelación — según `.context/architecture/prd.md` · §3 Feature 4 y §5 Correo, `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` (28/02/2026: envíos por Resend funcionando) y `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` (21/05/2026: uso explícito de Mailinator para recibir el correo con el link de cancelación).
* **Real:** No se recibió ningún correo en Mailinator ni para el cliente ni para el profesional en las verificaciones del 23/12/2026 (>18 min tras `201 Created`) ni del 24/12/2026 (tras cancelación desde panel). Probable restricción de destinatarios en el dominio de prueba no verificado de Resend o fallo silencioso de credenciales/cuota sin propagación de error en la API.

## Evidencia
* `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/evidence/2026-12-23-confirmacion-reserva-aviso-link-cancelacion.png`
* `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/evidence/2026-12-23-mailinator-sin-correo-confirmacion.png`
* `.context/testing/inspections/inspeccion-SCRUM-17.md`
* `.context/PBI/epic-tree.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17`, `SCRUM-18`, `SCRUM-19` | Envío y recepción de correo de confirmación con link de cancelación, aviso al profesional y aviso de cancelación en Mailinator | `SCRUM-43` | `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/evidence/2026-12-23-mailinator-sin-correo-confirmacion.png` |

## Referencia Cruzada
* **Origen:** `.context/testing/inspections/inspeccion-SCRUM-17.md` y verificación en vivo del 23/12 y 24/12/2026 (`epic-tree.md`)
* **Datos de prueba usados:** casillas descartables `qa-eco-20261223@mailinator.com` y `qa-cliente-20261223@mailinator.com`
* **IDs de traza:** No emitido en la exploración de 23/12/2026 (ver trazas de `POST /api/public/appointments` en `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`)
