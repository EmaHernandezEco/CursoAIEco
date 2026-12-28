# Caso de Prueba: Límite de anticipación máxima (#63) y feedback visual en "Compartir perfil"

**ID:** SCRUM-87
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Visitante en `https://cita-ai.vercel.app/qa-curso-eco-2026-147` en navegador de escritorio.

## Datos de Prueba
* Fecha a un año vista (`2027-12-23`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Inspeccionar el atributo `max` de `input[type="date"]` e intentar consultar `2027-12-23` | El selector y el backend restringen el horizonte máximo conforme al límite `N` días definido por Producto (`#63`) |
| 2 | Pulsar `"Compartir perfil"` en escritorio | Muestra feedback visual claro (toast/copiado o diálogo) confirmando la acción |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-87 | `SCRUM-35` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3 (#63)
