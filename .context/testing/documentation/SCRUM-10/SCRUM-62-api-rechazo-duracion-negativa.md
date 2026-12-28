# Caso de Prueba: Rechazo 400 en PUT /api/professionals/settings con duración negativa

**ID:** SCRUM-62
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Sesión autenticada del profesional de prueba (`.env`).

## Datos de Prueba
* Payload: `{ "appointment_duration_minutes": -10 }`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `PUT /api/professionals/settings` con `appointment_duration_minutes: -10` | Devuelve HTTP `400` con `{"error":"Duración inválida"}` sin modificar la duración persistida |

## Escenario Gherkin
```gherkin
Feature: Validación backend de duración estándar

  @Automate @Priority:High @API @SCRUM-10
  Scenario: PUT /api/professionals/settings rechaza duración negativa con HTTP 400
    Given que el profesional está autenticado
    When envía PUT "/api/professionals/settings" con duración -10
    Then recibe HTTP 400 con error "Duración inválida"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-62 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 6, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Escenario 5
