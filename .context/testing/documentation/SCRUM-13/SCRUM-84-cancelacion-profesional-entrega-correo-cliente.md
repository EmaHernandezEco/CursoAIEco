# Caso de Prueba: Entrega efectiva del correo de aviso de cancelación al cliente final

**ID:** SCRUM-84
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Alta
**Automatizable:** No

## Precondiciones
* Turno futuro `confirmed` reservado con la casilla descartable `qa-cliente-20261223@mailinator.com`.
* Servicio de correo transaccional operativo (`SCRUM-43` corregido).

## Datos de Prueba
* Cuenta profesional `.env` y casilla cliente `qa-cliente-20261223@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Cancelar el turno desde `/dashboard` confirmando el diálogo | `POST /api/appointments/[id]/cancel` devuelve `200` y persiste `cancelled` |
| 2 | Abrir la casilla Mailinator del cliente (`qa-cliente-20261223@mailinator.com`) | Llega el correo de aviso de cancelación indicando profesional, fecha y horario cancelado |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-84 | `SCRUM-43` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 6, score 2.5
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (notificación por correo)
