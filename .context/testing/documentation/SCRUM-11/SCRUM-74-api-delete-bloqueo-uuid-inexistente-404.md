# Caso de Prueba: DELETE /api/availability/blocks con UUID inexistente devuelve 404 Not Found

**ID:** SCRUM-74
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Sesión autenticada del profesional de prueba (`.env`).

## Datos de Prueba
* UUID inexistente: `00000000-0000-0000-0000-000000000000`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `DELETE /api/availability/blocks?id=00000000-0000-0000-0000-000000000000` | El endpoint devuelve HTTP `404 Not Found` (en lugar de falso positivo `200 {"success":true}`) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-74 | `SCRUM-42` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 10, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (contrato REST `DELETE`)
