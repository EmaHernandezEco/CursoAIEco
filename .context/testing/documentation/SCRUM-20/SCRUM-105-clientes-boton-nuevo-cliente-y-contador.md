# Caso de Prueba: Operatividad/accesibilidad de "+ Nuevo Cliente" y concordancia singular en contador (#50)

**ID:** SCRUM-105
**Historia:** SCRUM-20
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Alta
**Automatizable:** No

## Precondiciones
* Profesional autenticado en `/dashboard/clients` con `1` cliente registrado.

## Datos de Prueba
* Cuenta descartable `.env` con `1` cliente (`QA Cliente Eco`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Revisar el contador de clientes con `1` registro | Muestra concordancia singular correcta (`"1 cliente registrado"` en lugar de `"1 clientes registrados"`) |
| 2 | Inspeccionar y pulsar `"+ Nuevo Cliente"` | Abre el formulario de carga manual operativo (o, si Producto decide deshabilitarlo, posee `disabled="true"` / `aria-disabled="true"` y mensaje explicativo claro) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | SCRUM-105 | `SCRUM-33` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.5
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (#50)
