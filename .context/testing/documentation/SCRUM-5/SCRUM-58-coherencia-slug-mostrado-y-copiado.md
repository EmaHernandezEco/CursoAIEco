# Caso de Prueba: Coherencia exacta entre slug asignado, URL mostrada y URL copiada

**ID:** SCRUM-58
**Historia:** SCRUM-5
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard` con `slug` con sufijo asignado (`qa-curso-eco-2026-147`).

## Datos de Prueba
* Cuenta descartable configurada en `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Revisar la etiqueta `Slug:` y el campo URL en `"Tu enlace público de reservas"` | Ambos coinciden exactamente con el `slug` activo del profesional |
| 2 | Pulsar `"Copiar enlace"` y comparar el texto copiado con la ruta de `"Abrir perfil"` | La URL copiada coincide carácter por carácter con el `slug` activo |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | SCRUM-58 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4
