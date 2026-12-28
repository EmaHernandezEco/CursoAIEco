# Caso de Prueba: Rechazo 400 en POST /api/availability/rules directo con rango horario invertido

**ID:** SCRUM-64
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Sesión autenticada del profesional de prueba (`.env`).

## Datos de Prueba
* Payload con `day_of_week: 6`, `start_time: "15:00"`, `end_time: "12:00"` (incluyendo `professional_id`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/availability/rules` con intervalo invertido `15:00–12:00` | El backend rechaza la solicitud con HTTP `400 Bad Request` y no persiste la regla inválida |

## Escenario Gherkin
```gherkin
Feature: Validación backend de intervalos horarios

  @Automate @Priority:High @API @SCRUM-10 @SCRUM-39
  Scenario: POST /api/availability/rules rechaza intervalos con hora de fin anterior al inicio
    Given que el profesional está autenticado
    When envía una regla con start_time "15:00" y end_time "12:00" a POST "/api/availability/rules"
    Then recibe HTTP 400 Bad Request y la regla inválida no se guarda
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-64 | `SCRUM-39` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 8, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4
