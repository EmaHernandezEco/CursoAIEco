# Caso de Prueba: Rechazo 400 en POST /api/public/appointments/[id]/cancel para turno ya pasado

**ID:** SCRUM-100
**Historia:** SCRUM-17
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Existe un turno en fecha pasada (`2025-12-18`) con enlace/token de cancelación.

## Datos de Prueba
* Turno descartable pasado `bc2cccca-830a-4015-acc1-519d5ae3c17b`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Invocar `POST /api/public/appointments/<id-pasado>/cancel` | El servidor rechaza con HTTP `400 Bad Request` indicando que no pueden cancelarse turnos ya pasados, sin modificar el registro |

## Escenario Gherkin
```gherkin
Feature: Restricción temporal en cancelación pública

  @Automate @Priority:High @API @SCRUM-17 @SCRUM-38
  Scenario: POST /api/public/appointments/[id]/cancel rechaza turnos cuyo horario ya pasó
    Given un turno cuya fecha y hora de inicio ya transcurrieron
    When se invoca POST "/api/public/appointments/<id-pasado>/cancel"
    Then el servidor responde HTTP 400 Bad Request sin modificar el turno
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | SCRUM-100 | `SCRUM-38` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
