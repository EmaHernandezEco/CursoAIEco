# Caso de Prueba: Contrato y autorización 401/200 de GET /api/appointments

**ID:** SCRUM-78
**Historia:** SCRUM-12
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo (`0` cookies) y cliente HTTP autenticado con sesión de `.env`.

## Datos de Prueba
* Endpoint `GET /api/appointments`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Invocar `GET /api/appointments` sin cookie de sesión | Responde HTTP `401 {"error":"Unauthorized"}` |
| 2 | Invocar `GET /api/appointments` con sesión válida | Responde HTTP `200` con array JSON de citas del profesional (`id`, `start_time`, `end_time`, `status`, `clients`) |

## Escenario Gherkin
```gherkin
Feature: Contrato y seguridad de GET /api/appointments

  @Automate @Priority:High @API @Security @SCRUM-12
  Scenario: GET /api/appointments exige sesión y devuelve el contrato de turnos del profesional
    Given un cliente HTTP sin sesión
    When solicita GET "/api/appointments"
    Then recibe HTTP 401 "Unauthorized"
    When un profesional autenticado solicita GET "/api/appointments"
    Then recibe HTTP 200 con la lista de sus turnos en formato JSON válido
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | SCRUM-78 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 3 (contrato API)
