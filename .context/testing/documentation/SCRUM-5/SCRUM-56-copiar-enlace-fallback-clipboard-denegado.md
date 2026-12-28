# Caso de Prueba: Fallback controlado al pulsar "Copiar enlace" con portapapeles denegado

**ID:** SCRUM-56
**Historia:** SCRUM-5
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard` con permiso de `navigator.clipboard.writeText` denegado (`NotAllowedError`).

## Datos de Prueba
* Cuenta descartable configurada en `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Restringir el permiso de portapapeles en el navegador | `navigator.clipboard.writeText` rechaza con `NotAllowedError` |
| 2 | Pulsar `"Copiar enlace"` en `/dashboard` | No se produce error no capturado y se muestra `"No se pudo copiar. Selecciona el enlace manualmente."` |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | SCRUM-56 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (`inspeccion-SCRUM-5.md` · Esc. 2)
