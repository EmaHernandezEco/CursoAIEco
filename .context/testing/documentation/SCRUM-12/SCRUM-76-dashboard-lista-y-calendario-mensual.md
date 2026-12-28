# Caso de Prueba: Visualización consistente de turnos próximos en vista Lista y Calendario mensual

**ID:** SCRUM-76
**Historia:** SCRUM-12
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard` con al menos un turno futuro `confirmed`.

## Datos de Prueba
* Cuenta descartable `.env` y turno futuro del cliente descartable `QA Cliente Eco`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/dashboard` en vista `"Lista"` | Muestra el turno confirmado con nombre del cliente, fecha, hora y botones `"Contactar"` y `"Cancelar"` |
| 2 | Cambiar a la vista `"Calendario"` mensual | Muestra el mismo turno ubicado en el día y hora correspondientes del mes |

## Escenario Gherkin
```gherkin
Feature: Consulta de agenda en dashboard

  @Automate @Priority:High @SCRUM-12
  Scenario: Los turnos confirmados se muestran de forma consistente en vista Lista y Calendario mensual
    Given que el profesional autenticado posee un turno futuro confirmado
    When consulta "Próximas Citas" en vista "Lista" y alterna a "Calendario"
    Then ambas vistas muestran el mismo turno con fecha, hora y cliente consistentes
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | SCRUM-76 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
