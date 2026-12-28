# Caso de Prueba: Resiliencia ante doble clic rápido en "Enviar enlace" (/forgot-password)

**ID:** SCRUM-53
**Historia:** SCRUM-4
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Navegador en `https://cita-ai.vercel.app/forgot-password` con pestaña de red abierta.

## Datos de Prueba
* Correo descartable sintético: `qa-superuser-20261226@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Ingresar el correo descartable | Botón `"Enviar enlace"` habilitado |
| 2 | Hacer doble clic rápido en `"Enviar enlace"` | El botón se deshabilita en el primer clic y se dispara exactamente `1` solicitud `POST .../auth/v1/recover` (`200`) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | SCRUM-53 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.2
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (resiliencia UI)
