# Caso de Prueba: Consistencia de estado vacío y actualización de KPIs ("Citas Hoy" y "Próxima Cita") tras cancelar

**ID:** SCRUM-77
**Historia:** SCRUM-12
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard` con un único turno futuro `confirmed`.

## Datos de Prueba
* Cuenta descartable `.env` y un turno futuro descartable.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Cancelar el único turno futuro y confirmar | `"Próximas Citas"` muestra `"No tienes citas próximas"` |
| 2 | Verificar tarjetas KPI `"Citas Hoy"` y `"Próxima Cita"` antes y después de recargar (`F5`) | Ambas tarjetas reflejan `0` y sin próximo turno (`--:--`) y la cita no reaparece tras `F5` |

## Escenario Gherkin
```gherkin
Feature: Consistencia de KPIs y estado vacío en /dashboard

  @Automate @Priority:High @SCRUM-12 @SCRUM-28
  Scenario: Al cancelar el único turno futuro los KPIs se actualizan y el estado vacío persiste tras recargar
    Given que el profesional autenticado tiene un único turno futuro confirmado en "/dashboard"
    When cancela ese turno y recarga la página
    Then "Próximas Citas" muestra "No tienes citas próximas"
    And los KPIs "Citas Hoy" y "Próxima Cita" reflejan cero citas activas sin mostrar la hora cancelada
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | SCRUM-77 | `SCRUM-28` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
