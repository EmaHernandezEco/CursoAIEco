# Caso de Prueba: Recepción de correos de confirmación al cliente y aviso al profesional tras reservar

**ID:** SCRUM-96
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Alta
**Automatizable:** No

## Precondiciones
* Servicio de correo transaccional operativo (`SCRUM-43` corregido).
* Casillas descartables `qa-cliente-20261223@mailinator.com` y `qa-eco-20261223@mailinator.com`.

## Datos de Prueba
* Reserva futura válida en `/qa-curso-eco-2026-147`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Confirmar una reserva futura en `/qa-curso-eco-2026-147` (`201 Created`) | Muestra `/booking/success` |
| 2 | Revisar buzones Mailinator del cliente y del profesional | El cliente recibe correo de confirmación con enlace de cancelación y el profesional recibe correo de aviso de nueva reserva |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-96 | `SCRUM-43` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 6, score 2.5
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (correos de confirmación/aviso)
