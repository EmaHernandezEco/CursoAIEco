# Caso de Prueba: Verificación de latencia de GET /api/public/availability bajo umbral objetivo (< 500 ms)

**ID:** SCRUM-90
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Entorno con tráfico estable y profesional con reglas semanales configuradas.

## Datos de Prueba
* `GET /api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=<fecha-futura>`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Medir el tiempo de respuesta en 5 invocaciones consecutivas (excluyendo cold start inicial) | Las respuestas cálidas se mantienen por debajo del objetivo exploratorio de `500 ms` sin degradación sostenida |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-90 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 8, score 2.1
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (`system-design.md` §6 rendimiento)
