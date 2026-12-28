# Caso de Prueba: Estado vacío en día sin disponibilidad configurada (Sábado)

**ID:** SCRUM-89
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional con reglas solo de Lunes a Viernes (sin atención los sábados).

## Datos de Prueba
* Sábado futuro (p. ej. `2026-12-26`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/qa-curso-eco-2026-147` y seleccionar un sábado | `GET /api/public/availability` responde `200 []` y la UI muestra `"No hay horarios disponibles para este día."` sin errores |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-89 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.1
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4
