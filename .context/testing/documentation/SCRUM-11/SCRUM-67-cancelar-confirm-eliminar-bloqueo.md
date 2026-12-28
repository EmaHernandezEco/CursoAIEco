# Caso de Prueba: Cancelar diálogo confirm al eliminar bloqueo preserva el registro sin llamadas HTTP

**ID:** SCRUM-67
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/availability` con al menos un bloqueo en `"Bloqueos Activos"`.

## Datos de Prueba
* Bloqueo activo existente en la cuenta de `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Hacer clic en el botón eliminar de un bloqueo activo | Se muestra el diálogo de confirmación `"¿Estás seguro de eliminar este bloqueo?"` |
| 2 | Seleccionar `"Cancelar"` (`dismiss`) | No se dispara `DELETE /api/availability/blocks` y el bloqueo continúa visible e intacto |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-67 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (resguardo UX)
