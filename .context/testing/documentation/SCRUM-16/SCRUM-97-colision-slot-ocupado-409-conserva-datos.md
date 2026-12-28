# Caso de Prueba: Rechazo 409 SLOT_OCCUPIED ante colisión de horario conservando datos del formulario (RN-02)

**ID:** SCRUM-97
**Historia:** SCRUM-16
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Dos pestañas/clientes observan el mismo horario futuro disponible; el cliente A confirma primero.

## Datos de Prueba
* Cliente descartable `QA Cliente Colision` (`qa-cliente-20261223@mailinator.com`) y horario ya reservado por cliente A.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | En pestaña B (o vía `POST /api/public/appointments`), confirmar el horario ya reservado por A | Devuelve HTTP `409` con `code: "SLOT_OCCUPIED"` y `"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro."` |
| 2 | Verificar estado del formulario en pestaña B | Conserva nombre y correo ingresados y no crea un segundo turno confirmado |

## Escenario Gherkin
```gherkin
Feature: Prevención de colisiones de horario (RN-02)

  @Automate @Priority:High @SCRUM-16
  Scenario: Intentar reservar un horario recién ocupado devuelve 409 SLOT_OCCUPIED y conserva los datos del formulario
    Given que un horario futuro acaba de ser confirmado por otro cliente
    When un segundo cliente intenta confirmar ese mismo horario
    Then el servidor responde HTTP 409 con code "SLOT_OCCUPIED" sin crear un turno duplicado
    And el formulario conserva el nombre y correo ingresados por el usuario
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-16` | SCRUM-97 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 4 (`RN-02`, `#41`)
