# Caso de Prueba: Eliminación de bloqueo activo y reactivación de horarios en portal público

**ID:** SCRUM-66
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Existe un bloqueo futuro activo en `"Bloqueos Activos"` sin turnos confirmados en ese rango.

## Datos de Prueba
* Bloqueo puntual temporal `14:00–16:00` sobre la cuenta de `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Pulsar el botón de eliminar bloqueo y aceptar el diálogo `"¿Estás seguro de eliminar este bloqueo?"` | `DELETE /api/availability/blocks?id=<uuid>` devuelve `200` y el bloqueo desaparece de `"Bloqueos Activos"` |
| 2 | Consultar la misma fecha en `/<slug>` | Los horarios `14:00` y `15:00` vuelven a mostrarse como disponibles |

## Escenario Gherkin
```gherkin
Feature: Eliminación de bloqueos de tiempo

  @Automate @Priority:High @SCRUM-11
  Scenario: Eliminar un bloqueo activo vuelve a habilitar los horarios en el portal público
    Given que existe un bloqueo activo de 14:00 a 16:00 en un día futuro sin turnos
    When el profesional elimina el bloqueo confirmando el diálogo
    Then el bloqueo desaparece de "Bloqueos Activos"
    And los horarios 14:00 y 15:00 vuelven a ofrecerse en el portal público
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-66 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
