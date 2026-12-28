# Caso de Prueba: Validación en UI de campos vacíos, rango igual y rango invertido en bloqueos

**ID:** SCRUM-68
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/availability` (sección `"Bloqueos de Tiempo"`).

## Datos de Prueba
* Campos vacíos; rango igual `10:00–10:00`; rango invertido `15:00–14:00`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Pulsar `"Crear Bloqueo"` con fechas vacías | El formulario bloquea el envío (`0` peticiones HTTP) |
| 2 | Ingresar inicio igual a fin (`10:00–10:00`) y luego fin anterior a inicio (`15:00–14:00`) | En ambos casos muestra `"La fecha de fin debe ser posterior a la de inicio"` sin guardar |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-68 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
