# Caso de Prueba: Descartar el diálogo confirm al cancelar mantiene el turno intacto

**ID:** SCRUM-80
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard` con un turno futuro `confirmed`.

## Datos de Prueba
* Turno futuro descartable en la cuenta `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Pulsar `"Cancelar"` en la tarjeta del turno | Se abre el diálogo nativo `"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."` |
| 2 | Pulsar `"Cancelar"` (`dismiss`) en el diálogo | No se envía `POST /api/appointments/[id]/cancel` y el turno permanece visible y confirmado |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-80 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
