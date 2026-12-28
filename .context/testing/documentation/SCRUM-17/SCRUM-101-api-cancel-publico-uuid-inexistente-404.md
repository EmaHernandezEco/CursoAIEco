# Caso de Prueba: Respuesta 404 controlada en POST /api/public/appointments/[UUID inexistente]/cancel

**ID:** SCRUM-101
**Historia:** SCRUM-17
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo apuntando a `POST /api/public/appointments/00000000-0000-0000-0000-000000000000/cancel`.

## Datos de Prueba
* UUID inexistente `00000000-0000-0000-0000-000000000000`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/public/appointments/00000000-0000-0000-0000-000000000000/cancel` | Devuelve HTTP `404` con `{"error":"Cita no encontrada"}` sin error `500` ni fuga de datos internos |

## Escenario Gherkin
```gherkin
Feature: Manejo de identificadores inexistentes en cancelación pública

  @Automate @Priority:High @API @SCRUM-17
  Scenario: POST /api/public/appointments/[id]/cancel devuelve 404 controlado para UUID inexistente
    When se envía POST "/api/public/appointments/00000000-0000-0000-0000-000000000000/cancel"
    Then recibe HTTP 404 con error "Cita no encontrada" sin error 500
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | SCRUM-101 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 2.6
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
