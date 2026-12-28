# Caso de Prueba: Rechazo 401 Unauthorized en GET /api/clients sin sesión activa

**ID:** SCRUM-104
**Historia:** SCRUM-20
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo (`0` cookies).

## Datos de Prueba
* Endpoint `GET /api/clients`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `GET /api/clients` sin cookies de sesión | Responde HTTP `401 {"error":"Unauthorized"}` sin filtrar ningún dato personal (PII) de clientes |

## Escenario Gherkin
```gherkin
Feature: Protección de PII en listado de clientes

  @Automate @Priority:High @API @Security @SCRUM-20
  Scenario: GET /api/clients rechaza peticiones sin sesión con HTTP 401
    Given un cliente HTTP sin cookies de sesión
    When solicita GET "/api/clients"
    Then recibe HTTP 401 "Unauthorized" sin exponer registros de clientes
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | SCRUM-104 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1 (seguridad PII)
