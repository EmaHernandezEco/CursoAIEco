# Caso de Prueba: Seguridad 401 Unauthorized en GET, POST y DELETE /api/availability/blocks sin sesión

**ID:** SCRUM-69
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo (`0` cookies).

## Datos de Prueba
* Payload sintético de bloqueo y UUID `00000000-0000-0000-0000-000000000000`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `GET`, `POST` y `DELETE` a `/api/availability/blocks` sin cookie de sesión | Los 3 métodos responden HTTP `401 {"error":"Unauthorized"}` |

## Escenario Gherkin
```gherkin
Feature: Seguridad de endpoints de bloqueos de tiempo

  @Automate @Priority:High @API @Security @SCRUM-11
  Scenario Outline: Operaciones sobre /api/availability/blocks requieren sesión
    Given que el cliente HTTP no está autenticado
    When envía "<metodo>" a "<ruta>"
    Then recibe HTTP 401 "Unauthorized"

    Examples:
      | metodo | ruta                                                              |
      | GET    | /api/availability/blocks                                          |
      | POST   | /api/availability/blocks                                          |
      | DELETE | /api/availability/blocks?id=00000000-0000-0000-0000-000000000000  |
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-69 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 2 (seguridad API)
