# Caso de Prueba: Rechazo 400 en POST /api/public/appointments para fecha/horario pasado (RN-03)

**ID:** SCRUM-94
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional descartable `b309e773-b0d9-439a-96c2-c6aff2346da7` activo.

## Datos de Prueba
* `startTime`: `"2025-12-18T12:00:00.000Z"` (fecha pasada), cliente descartable `qa-cliente-20261223@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/public/appointments` con `startTime` en fecha pasada (`2025-12-18T12:00:00.000Z`) | El servidor rechaza con HTTP `400 Bad Request` sin crear ningún registro en `appointments` (nunca `201 Created`) |

## Escenario Gherkin
```gherkin
Feature: Prevención de reservas en el pasado (RN-03)

  @Automate @Priority:High @API @SCRUM-15 @SCRUM-29
  Scenario: POST /api/public/appointments rechaza crear reservas en fechas u horas pasadas
    Given un cliente anónimo que intenta reservar un horario pasado "2025-12-18T12:00:00.000Z"
    When envía la solicitud a POST "/api/public/appointments"
    Then el servidor responde HTTP 400 Bad Request y no crea ninguna cita
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-94 | `SCRUM-29` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4 (`RN-03`)
