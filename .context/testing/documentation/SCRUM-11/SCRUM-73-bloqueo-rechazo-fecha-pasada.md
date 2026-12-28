# Caso de Prueba: Rechazo de creación de bloqueos en fechas completamente pasadas

**ID:** SCRUM-73
**Historia:** SCRUM-11
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard/availability` y sesión API válida.

## Datos de Prueba
* Fecha pasada `2025-01-10`, horario `09:00–11:00`, motivo `"QA fecha pasada"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Verificar atributo `min` en los inputs `Fecha Inicio` y `Fecha Fin` | Los inputs establecen fecha mínima hoy (`min >= hoy`) |
| 2 | Enviar `POST /api/availability/blocks` con `2025-01-10` | El backend rechaza con HTTP `400 Bad Request` y no persiste el bloqueo en el pasado |

## Escenario Gherkin
```gherkin
Feature: Validación de fechas futuras en bloqueos

  @Automate @Priority:High @API @SCRUM-11 @SCRUM-24
  Scenario: El sistema impide crear bloqueos en fechas completamente pasadas
    Given que el profesional está autenticado
    When intenta crear un bloqueo para la fecha pasada "2025-01-10" de 09:00 a 11:00
    Then el sistema rechaza la operación con HTTP 400 sin guardar el bloqueo
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | SCRUM-73 | `SCRUM-24` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 9, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Notas de QA y Preguntas abiertas (fechas pasadas)
