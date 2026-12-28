# Caso de Prueba: Pantalla "Email enviado" muestra un único enlace de regreso al login

**ID:** SCRUM-54
**Historia:** SCRUM-4
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Baja
**Automatizable:** No

## Precondiciones
* Solicitud de recuperación completada en `https://cita-ai.vercel.app/forgot-password`.

## Datos de Prueba
* Correo descartable sintético: `qa-superuser-20261226@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar un correo válido en `/forgot-password` | Se muestra la vista `"Email enviado"` |
| 2 | Inspeccionar los enlaces de retorno a `/login` | Existe un único enlace claro en español hacia `/login` (sin duplicar `"Volver al Login"` y `"Volver al inicio de sesión"`) |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | SCRUM-54 | `SCRUM-36` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 1.6
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (UX de confirmación)
