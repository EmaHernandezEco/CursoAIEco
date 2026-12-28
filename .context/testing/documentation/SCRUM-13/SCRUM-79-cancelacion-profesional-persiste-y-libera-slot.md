# Caso de Prueba: Cancelación de turno futuro persiste en BD tras F5, actualiza KPIs y libera horario

**ID:** SCRUM-79
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard` con un turno futuro `confirmed` en franja sin bloqueo activo.

## Datos de Prueba
* Cuenta descartable `.env` y turno futuro descartable.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Pulsar `"Cancelar"` sobre el turno futuro y aceptar el diálogo `confirm` | `POST /api/appointments/[id]/cancel` devuelve HTTP `200` y persiste `status = 'cancelled'` |
| 2 | Recargar `/dashboard` (`F5`) | El turno **no reaparece** en `"Próximas Citas"` y los KPIs reflejan la baja |
| 3 | Consultar la fecha en `/<slug>` sin sesión | El horario cancelado vuelve a mostrarse disponible |

## Escenario Gherkin
```gherkin
Feature: Cancelación persistente de turnos por el profesional

  @Automate @Priority:High @SCRUM-13 @SCRUM-28
  Scenario: Cancelar un turno futuro persiste en base de datos, actualiza KPIs y libera el horario público
    Given que el profesional autenticado tiene un turno futuro confirmado en franja no bloqueada
    When pulsa "Cancelar" y confirma el diálogo
    Then el turno desaparece definitivamente de "/dashboard" incluso tras recargar (F5)
    And los KPIs se actualizan y el horario vuelve a ofrecerse en "/<slug>"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-79 | `SCRUM-28` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
