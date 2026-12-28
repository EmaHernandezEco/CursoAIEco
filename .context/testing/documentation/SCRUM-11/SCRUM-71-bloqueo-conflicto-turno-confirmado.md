# Caso de Prueba: Gestión explícita de conflicto al bloquear rango con turno confirmado (#52, #58)

**ID:** SCRUM-71
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Existe un turno futuro `confirmed` en la agenda del profesional (p. ej. `10:00`).

## Datos de Prueba
* Bloqueo `09:00–11:00` que cubre el turno confirmado de las `10:00`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | En `/dashboard/availability`, intentar crear un bloqueo `09:00–11:00` sobre el día con turno `confirmed` a las `10:00` | El sistema detecta la superposición y aplica la regla definida por Producto (advertir listando turnos afectados con opción de cancelarlos/notificar o impedir el bloqueo hasta cancelarlos; nunca guardar en silencio) |

## Escenario Gherkin
```gherkin
Feature: Gestión de conflictos entre bloqueos y turnos confirmados

  @Automate @Priority:High @SCRUM-11 @SCRUM-26
  Scenario: Crear un bloqueo sobre un rango con turnos confirmados gestiona el conflicto explícitamente
    Given que el profesional tiene un turno confirmado a las 10:00 en un día futuro
    When solicita crear un bloqueo de 09:00 a 11:00 ese mismo día
    Then el sistema detecta el conflicto con el turno confirmado y ejecuta la acción definida por Producto en lugar de guardarlo en silencio
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-71 | `SCRUM-26` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 7, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4 (#52, #58)
