# Caso de Prueba: POST /api/appointments/[UUID inexistente]/cancel devuelve 404 Not Found

**ID:** SCRUM-83
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Sesión autenticada del profesional de prueba (`.env`).

## Datos de Prueba
* UUID inexistente `00000000-0000-0000-0000-000000000000`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/appointments/00000000-0000-0000-0000-000000000000/cancel` autenticado | Devuelve HTTP `404 Not Found` (y no un falso positivo `200 {"success":true}`) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-83 | `SCRUM-42` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 5
