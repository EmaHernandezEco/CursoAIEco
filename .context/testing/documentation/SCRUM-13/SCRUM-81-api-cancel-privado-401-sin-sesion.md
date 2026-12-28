# Caso de Prueba: Rechazo 401 Unauthorized en POST /api/appointments/[id]/cancel sin sesión

**ID:** SCRUM-81
**Historia:** SCRUM-13
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo (`0` cookies).

## Datos de Prueba
* UUID de turno descartable.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/appointments/<uuid>/cancel` sin cookie de sesión | Responde HTTP `401 {"error":"Unauthorized"}` sin modificar el turno |

## Escenario Gherkin
```gherkin
Feature: Seguridad del endpoint privado de cancelación

  @Automate @Priority:High @API @Security @SCRUM-13
  Scenario: POST /api/appointments/[id]/cancel rechaza peticiones sin autenticación
    Given un cliente HTTP sin cookies de sesión
    When envía POST "/api/appointments/<uuid>/cancel"
    Then recibe HTTP 401 "Unauthorized"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | SCRUM-81 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 5 (seguridad API)
