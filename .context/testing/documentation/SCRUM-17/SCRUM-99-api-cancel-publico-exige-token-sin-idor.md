# Caso de Prueba: Autorización obligatoria con token en POST /api/public/appointments/[id]/cancel (mitigación IDOR)

**ID:** SCRUM-99
**Historia:** SCRUM-17
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Existe un turno futuro `confirmed` en la cuenta descartable.
* Cliente HTTP anónimo sin sesión y sin token firmado de cancelación.

## Datos de Prueba
* UUID del turno descartable futuro sin token de autorización.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/public/appointments/<uuid>/cancel` sin token firmado ni autorización | El servidor rechaza con HTTP `401` o `403` sin cancelar el turno en base de datos |
| 2 | Verificar `GET /api/appointments` autenticado | El turno continúa en estado `confirmed` |

## Escenario Gherkin
```gherkin
Feature: Seguridad de cancelación pública por enlace

  @Automate @Priority:High @API @Security @SCRUM-17 @SCRUM-38
  Scenario: POST /api/public/appointments/[id]/cancel rechaza cancelar turnos solo con el UUID sin token autorizado
    Given que existe un turno futuro confirmado
    When un cliente anónimo envía POST "/api/public/appointments/<uuid>/cancel" sin token de cancelación válido
    Then recibe HTTP 401 o 403 y el turno permanece confirmado
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | SCRUM-99 | `SCRUM-38` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4 (seguridad *service role*)
