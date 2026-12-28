# Caso de Prueba: Rechazo 400 sin fuga de esquema DB en POST /api/availability/blocks con rango inválido

**ID:** SCRUM-70
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Sesión autenticada del profesional de prueba (`.env`).

## Datos de Prueba
* Rango invertido (`15:00Z` → `12:00Z`) y rango igual (`14:00Z` → `14:00Z`).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/availability/blocks` con `end_time < start_time` | Responde HTTP `400 Bad Request` en español sin exponer `"time_blocks"` ni `"start_before_end"` (nunca HTTP `500`) |
| 2 | Enviar `POST /api/availability/blocks` con `end_time == start_time` | Responde HTTP `400 Bad Request` controlado sin fuga de detalle PostgreSQL |

## Escenario Gherkin
```gherkin
Feature: Validación backend de bloqueos de tiempo

  @Automate @Priority:High @API @SCRUM-11 @SCRUM-40
  Scenario Outline: POST /api/availability/blocks devuelve 400 controlado ante rango inválido
    Given que el profesional está autenticado
    When envía POST "/api/availability/blocks" con start_time "<inicio>" y end_time "<fin>"
    Then recibe HTTP 400 Bad Request
    And la respuesta no expone nombres internos de tablas ni constraints de PostgreSQL

    Examples:
      | inicio                   | fin                      |
      | 2026-12-30T15:00:00.000Z | 2026-12-30T12:00:00.000Z |
      | 2026-12-30T14:00:00.000Z | 2026-12-30T14:00:00.000Z |
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-70 | `SCRUM-40` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 6, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
