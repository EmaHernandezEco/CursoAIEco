# Caso de Prueba: Exclusión obligatoria de fechas pasadas en UI y GET /api/public/availability (RN-03)

**ID:** SCRUM-86
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional descartable con `professionalId: b309e773-b0d9-439a-96c2-c6aff2346da7`.

## Datos de Prueba
* Fecha pasada `2025-12-18`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Invocar `GET /api/public/availability?professionalId=<id>&date=2025-12-18` | El backend rechaza con `400` o devuelve `[]` vacío (nunca ofrece horarios en el pasado) |
| 2 | Ingresar `2025-12-18` en el selector `input[type="date"]` de `/<slug>` | La interfaz impide seleccionar/ofrecer slots en fechas pasadas (`RN-03`) |

## Escenario Gherkin
```gherkin
Feature: Restricción de fechas pasadas en disponibilidad pública (RN-03)

  @Automate @Priority:High @API @SCRUM-14 @SCRUM-29
  Scenario: GET /api/public/availability no ofrece horarios para fechas pasadas
    Given un profesional con reglas semanales activas
    When se consulta GET "/api/public/availability" con la fecha pasada "2025-12-18"
    Then el servidor rechaza con HTTP 400 o devuelve lista vacía sin ofrecer horarios pasados
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-86 | `SCRUM-29` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2 (`RN-03`)
