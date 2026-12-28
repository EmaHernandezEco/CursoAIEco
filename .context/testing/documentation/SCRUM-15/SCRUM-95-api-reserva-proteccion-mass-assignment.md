# Caso de Prueba: Protección contra mass assignment (status: "cancelled") en POST /api/public/appointments

**ID:** SCRUM-95
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional descartable con un horario ocupado (o libre en entorno aislado).

## Datos de Prueba
* Payload de reserva incluyendo campo no permitido `"status": "cancelled"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/public/appointments` inyectando `"status": "cancelled"` sobre slot ocupado | Rechaza con `409 SLOT_OCCUPIED` sin alterar el estado del turno existente ni permitir manipular el campo `status` |

## Escenario Gherkin
```gherkin
Feature: Seguridad de payload en reserva pública

  @Automate @Priority:High @API @Security @SCRUM-15
  Scenario: POST /api/public/appointments ignora campos de estado inyectados (mass assignment)
    When un cliente anónimo envía POST "/api/public/appointments" incluyendo status "cancelled" sobre un slot ocupado
    Then el servidor responde HTTP 409 SLOT_OCCUPIED sin modificar el turno existente
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-95 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.6
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (`system-design.md` §4 seguridad)
