# Caso de Prueba: Rechazo en UI de rango invertido y cruce de medianoche en horario semanal

**ID:** SCRUM-60
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/availability` (sección `"Horario Semanal Recurrente"`).

## Datos de Prueba
* `Sábado` con intervalo invertido `15:00–12:00` e intervalo con cruce de medianoche `22:00–02:00`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Activar `Sábado`, añadir intervalo `15:00–12:00` y pulsar `"Guardar Cambios"` | Rechaza en cliente (`0` HTTP) mostrando `"La hora de inicio debe ser anterior a la de fin en Sábado"` |
| 2 | Cambiar el intervalo a `22:00–02:00` y pulsar `"Guardar Cambios"` | Rechaza en cliente (`0` HTTP) con el mismo mensaje sin sobrescribir reglas vigentes |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-60 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4
