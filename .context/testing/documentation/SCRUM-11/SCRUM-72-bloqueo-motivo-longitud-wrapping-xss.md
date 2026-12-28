# Caso de Prueba: Límite de longitud, wrapping de texto y escape XSS en Motivo (Opcional) de bloqueos

**ID:** SCRUM-72
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/availability`.

## Datos de Prueba
* Cadena continua de `260` caracteres sin espacios incluyendo `<img src=x onerror=alert(1)>` y `<script>alert(1)</script>`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Intentar ingresar 260 caracteres continuos + payload XSS en `"Motivo (Opcional)"` y guardar | El campo respeta `maxLength` o envuelve el texto (`break-words`) sin desbordar la tarjeta, sin pisar la columna derecha, manteniendo visible el botón eliminar y escapando el payload XSS |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-72 | `SCRUM-25` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 8, score 2.3
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (validación y layout de `reason`)
