# Caso de Prueba: Rechazo en cliente de correo vacío o formato inválido en /forgot-password

**ID:** SCRUM-52
**Historia:** SCRUM-4
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Navegador sin sesión en `https://cita-ai.vercel.app/forgot-password`.

## Datos de Prueba
* Campo vacío `""` y cadena sin `@` (`"sin-arroba"`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Pulsar `"Enviar enlace"` con `"Tu Correo Electrónico"` vacío | Validación nativa impide el envío (`0` peticiones HTTP) |
| 2 | Ingresar `"sin-arroba"` y pulsar `"Enviar enlace"` | El navegador bloquea el envío por formato inválido sin llamar a `POST .../auth/v1/recover` |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | SCRUM-52 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
