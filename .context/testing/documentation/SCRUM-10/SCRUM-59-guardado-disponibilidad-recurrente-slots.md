# Caso de Prueba: Guardado de disponibilidad recurrente con reemplazo completo y generación de slots

**ID:** SCRUM-59
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado con cuenta descartable de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).

## Datos de Prueba
* Reglas `Lunes–Viernes` (`day_of_week: 1..5`), `09:00–17:00`, duración `60` min.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/availability/rules` (o guardar desde `/dashboard/availability`) con reglas `L–V 09:00–17:00` | Devuelve HTTP `200 {"success":true}` reemplazando las reglas previas |
| 2 | Consultar `GET /api/public/availability?professionalId=<id>&date=<jueves-futuro>` | Genera los `8` horarios disponibles (`09:00`–`16:00`) acordes a las reglas guardadas |

## Escenario Gherkin
```gherkin
Feature: Configuración de disponibilidad semanal recurrente

  @Automate @Priority:High @SCRUM-10
  Scenario: Guardado de reglas recurrentes genera los slots correspondientes en el portal público
    Given que el profesional tiene sesión activa
    When guarda franjas recurrentes de Lunes a Viernes de 09:00 a 17:00 con duración de 60 minutos
    Then POST /api/availability/rules responde HTTP 200
    And el portal público ofrece los 8 slots correspondientes para un día hábil futuro
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-59 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
