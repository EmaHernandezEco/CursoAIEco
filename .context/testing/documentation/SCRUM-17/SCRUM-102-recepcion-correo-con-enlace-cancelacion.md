# Caso de Prueba: Recepción del correo de confirmación con enlace público de cancelación válido

**ID:** SCRUM-102
**Historia:** SCRUM-17
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Alta
**Automatizable:** No

## Precondiciones
* Servicio de correo transaccional operativo (`SCRUM-43` corregido).
* Casilla descartable de cliente `qa-cliente-20261223@mailinator.com`.

## Datos de Prueba
* Reserva futura confirmada en `/qa-curso-eco-2026-147`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Completar una reserva pública válida (`201 Created`) | `/booking/success` anuncia el envío del correo |
| 2 | Revisar el buzón `qa-cliente-20261223@mailinator.com` dentro de los primeros minutos | Llega el correo de confirmación con un enlace público de cancelación funcional y no roto (`!= 404`) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | SCRUM-102 | `SCRUM-43` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.5
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (recepción del enlace de cancelación)
