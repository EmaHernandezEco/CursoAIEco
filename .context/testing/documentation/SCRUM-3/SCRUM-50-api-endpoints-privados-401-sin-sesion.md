# Caso de Prueba: Rechazo 401 Unauthorized en los 8 endpoints privados bajo /api/* sin sesión

**ID:** SCRUM-50
**Historia:** SCRUM-3
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP sin cookies ni cabeceras de autorización (`0` cookies).

## Datos de Prueba
* Endpoints: `GET /api/appointments`, `GET /api/clients`, `GET/POST/DELETE /api/availability/blocks`, `POST /api/availability/rules`, `PUT /api/professionals/settings`, `POST /api/appointments/[id]/cancel`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Invocar cada uno de los 8 endpoints privados sin cookie de sesión | Cada endpoint responde HTTP `401` con `{"error":"Unauthorized"}` sin devolver ni modificar datos |

## Escenario Gherkin
```gherkin
Feature: Protección de APIs privadas sin autenticación

  @Automate @Priority:High @API @Security @SCRUM-3
  Scenario Outline: Endpoints privados rechazan peticiones sin sesión con HTTP 401
    Given que el cliente HTTP no posee sesión autenticada
    When envía una petición "<metodo>" a "<endpoint>"
    Then recibe código HTTP 401 con error "Unauthorized"

    Examples:
      | metodo | endpoint                                                          |
      | GET    | /api/appointments                                                 |
      | GET    | /api/clients                                                      |
      | GET    | /api/availability/blocks                                          |
      | POST   | /api/availability/blocks                                          |
      | DELETE | /api/availability/blocks?id=00000000-0000-0000-0000-000000000000  |
      | POST   | /api/availability/rules                                           |
      | PUT    | /api/professionals/settings                                       |
      | POST   | /api/appointments/00000000-0000-0000-0000-000000000000/cancel     |
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | SCRUM-50 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3 (`inspeccion-SCRUM-3.md` · Esc. 4)
