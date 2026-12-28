# Caso de Prueba: Rechazo 400 al intentar cancelar un turno pasado vía POST /api/appointments/[id]/cancel

**ID:** SCRUM-82
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado con un turno cuya fecha ya pasó (`2025-12-18`).

## Datos de Prueba
* `appointment_id` de turno pasado descartable (`bc2cccca-830a-4015-acc1-519d5ae3c17b`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/appointments/<id-pasado>/cancel` autenticado | El servidor rechaza la operación con HTTP `400 Bad Request` informando que no se pueden cancelar turnos pasados (nunca `200 {"success":true}`) |

## Escenario Gherkin
```gherkin
Feature: Restricción temporal de cancelación de turnos

  @Automate @Priority:High @API @SCRUM-13 @SCRUM-28
  Scenario: No se permite cancelar un turno cuyo horario ya pasó
    Given que el profesional autenticado posee un turno en una fecha pasada
    When invoca POST "/api/appointments/<id-pasado>/cancel"
    Then recibe HTTP 400 Bad Request sin modificar el registro
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-82 | `SCRUM-28` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4
