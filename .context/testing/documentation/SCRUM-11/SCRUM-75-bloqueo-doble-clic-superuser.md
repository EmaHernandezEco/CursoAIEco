# Caso de Prueba: Resiliencia ante doble clic rápido ("Crear Bloqueo") sin duplicar registros

**ID:** SCRUM-75
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/availability` con pestaña de red monitoreada.

## Datos de Prueba
* Rango futuro libre `10:00–11:00`, motivo `"QA doble clic"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Completar un bloqueo futuro válido y ejecutar doble clic rápido en `"Crear Bloqueo"` | Se dispara exactamente `1` petición `POST /api/availability/blocks` y aparece un solo registro en `"Bloqueos Activos"` |
| 2 | Eliminar el bloqueo temporal al terminar | El entorno vuelve a su estado inicial |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-75 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 11, score 1.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (resiliencia UI)
