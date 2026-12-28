# Caso de Prueba: Consulta pública de horarios disponibles sin sesión ni marketplace

**ID:** SCRUM-85
**Historia:** SCRUM-14
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional con `slug` `qa-curso-eco-2026-147` y reglas `L–V 09:00–17:00` configuradas.
* Visitante anónimo sin sesión.

## Datos de Prueba
* URL pública `https://cita-ai.vercel.app/qa-curso-eco-2026-147`, día hábil futuro libre.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Navegar a `/qa-curso-eco-2026-147` sin iniciar sesión | Carga el perfil público sin solicitar login ni mostrar buscador de otros profesionales |
| 2 | Seleccionar un día hábil futuro | `GET /api/public/availability` responde `200` y muestra los slots disponibles del día |

## Escenario Gherkin
```gherkin
Feature: Consulta pública de disponibilidad

  @Automate @Priority:High @SCRUM-14
  Scenario: Un visitante sin sesión consulta los horarios disponibles en el portal del profesional
    Given que existe un profesional con disponibilidad configurada y slug público
    When un visitante sin sesión accede a "/<slug>" y selecciona un día hábil futuro
    Then el sistema devuelve los slots disponibles vía GET "/api/public/availability" sin pedir login ni mostrar marketplace
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | SCRUM-85 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
