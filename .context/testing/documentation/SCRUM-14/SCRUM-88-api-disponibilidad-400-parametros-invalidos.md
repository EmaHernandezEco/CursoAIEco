# Caso de Prueba: Validación 400 en español de parámetros faltantes, UUID inválido y fecha malformada en GET /api/public/availability

**ID:** SCRUM-88
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo apuntando a `https://cita-ai.vercel.app/api/public/availability`.

## Datos de Prueba
* Sin parámetros; `professionalId=invalid-id&date=2026-12-31`; `professionalId=<uuid>&date=9999-99-99`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `GET /api/public/availability` sin parámetros | Responde HTTP `400` con JSON de error claro en español |
| 2 | Enviar `professionalId=invalid-id` | Responde HTTP `400` (en lugar de `200 []`) |
| 3 | Enviar `date=9999-99-99` | Responde HTTP `400` JSON controlado (nunca HTTP `500` con body vacío) |

## Escenario Gherkin
```gherkin
Feature: Validación de parámetros en disponibilidad pública

  @Automate @Priority:High @API @SCRUM-14 @SCRUM-41
  Scenario Outline: GET /api/public/availability devuelve 400 JSON en español ante parámetros inválidos
    When se solicita GET "/api/public/availability<query>"
    Then recibe HTTP 400 con Content-Type application/json y mensaje en español sin provocar error 500

    Examples:
      | query                                                                 |
      |                                                                       |
      | ?professionalId=invalid-id&date=2026-12-31                            |
      | ?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=9999-99-99  |
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-88 | `SCRUM-41` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.6
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 4 (contrato API)
