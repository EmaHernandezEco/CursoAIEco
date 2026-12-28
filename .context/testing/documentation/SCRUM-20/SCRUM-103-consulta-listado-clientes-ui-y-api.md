# Caso de Prueba: Consulta del listado de clientes propios en /dashboard/clients y GET /api/clients

**ID:** SCRUM-103
**Historia:** SCRUM-20
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado con al menos `1` cliente asociado (`QA Cliente Eco`).

## Datos de Prueba
* Cuenta descartable `.env` y cliente `qa-cliente-20261223@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Navegar a `/dashboard/clients` y consultar `GET /api/clients` autenticado | `GET /api/clients` devuelve HTTP `200` con el listado propio; UI muestra nombre, correo, iniciales y acción `"Contactar"` |

## Escenario Gherkin
```gherkin
Feature: Consulta del listado de clientes del profesional

  @Automate @Priority:High @SCRUM-20
  Scenario: El profesional autenticado consulta el listado de sus clientes en UI y API
    Given que el profesional tiene sesión activa y al menos un cliente asociado
    When accede a "/dashboard/clients" y consulta GET "/api/clients"
    Then recibe HTTP 200 con su cliente y visualiza nombre, correo, iniciales y botón "Contactar"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | SCRUM-103 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
