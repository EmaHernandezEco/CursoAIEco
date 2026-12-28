# Caso de Prueba: Protección contra doble clic rápido ("Confirmar Reserva") sin duplicar turnos

**ID:** SCRUM-93
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Alta
**Automatizable:** No

## Precondiciones
* Visitante en `/qa-curso-eco-2026-147` con horario futuro libre y pestaña de red monitoreada.

## Datos de Prueba
* Cliente descartable `QA Cliente Eco` (`qa-cliente-20261223@mailinator.com`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Completar nombre y correo y ejecutar doble clic rápido en `"Confirmar Reserva"` | El botón bloquea el segundo envío, se dispara exactamente `1` petición `POST /api/public/appointments` (`201`) y no se generan reservas duplicadas |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-93 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.5
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (resiliencia UI)
