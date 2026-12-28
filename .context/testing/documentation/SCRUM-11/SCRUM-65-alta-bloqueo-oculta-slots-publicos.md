# Caso de Prueba: Alta de bloqueo puntual válido con motivo y ocultación de slots en portal público

**ID:** SCRUM-65
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard/availability` con disponibilidad recurrente `L–V 09:00–17:00`.

## Datos de Prueba
* Fecha futura libre sin turnos, horario `14:00–16:00`, motivo `"Turno médico"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Crear bloqueo `14:00–16:00` con motivo `"Turno médico"` y pulsar `"Crear Bloqueo"` | Se persiste en `time_blocks` y aparece en `"Bloqueos Activos"` |
| 2 | Consultar esa misma fecha en `/<slug>` | Los slots `14:00` y `15:00` dejan de ofrecerse mientras el resto sigue disponible |

## Escenario Gherkin
```gherkin
Feature: Creación de bloqueos de tiempo

  @Automate @Priority:High @SCRUM-11
  Scenario: Crear un bloqueo puntual oculta los horarios cubiertos en el portal público
    Given que el profesional autenticado tiene disponibilidad de 09:00 a 17:00 en un día hábil futuro
    When crea un bloqueo de 14:00 a 16:00 con motivo "Turno médico"
    Then el bloqueo aparece en "Bloqueos Activos"
    And los horarios 14:00 y 15:00 dejan de mostrarse disponibles en el portal público
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-65 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
