# Caso de Prueba: Seguridad 401 sin sesión y 405 en GET para endpoints de reglas y configuración

**ID:** SCRUM-61
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo (`0` cookies) y cliente autenticado para validar método `GET`.

## Datos de Prueba
* Payloads sintéticos `{ "rules": [] }` y `{ "appointment_duration_minutes": 60 }`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/availability/rules` y `PUT /api/professionals/settings` sin sesión | Ambos responden HTTP `401 {"error":"Unauthorized"}` |
| 2 | Enviar `GET /api/availability/rules` autenticado | Responde HTTP `405 Method Not Allowed` acorde al contrato |

## Escenario Gherkin
```gherkin
Feature: Seguridad y métodos permitidos en configuración de disponibilidad

  @Automate @Priority:High @API @Security @SCRUM-10
  Scenario: Endpoints de reglas y duración rechazan peticiones sin sesión y métodos no permitidos
    Given que no existe cookie de sesión
    When se envían POST "/api/availability/rules" y PUT "/api/professionals/settings"
    Then ambos devuelven HTTP 401 "Unauthorized"
    When un usuario autenticado envía GET "/api/availability/rules"
    Then recibe HTTP 405 Method Not Allowed
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-61 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1, 2 y 5
