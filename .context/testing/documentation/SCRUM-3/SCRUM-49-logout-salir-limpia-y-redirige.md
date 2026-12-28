# Caso de Prueba: Cierre de sesión ("Salir") limpia datos, redirige a /login y bloquea tras F5 (#69)

**ID:** SCRUM-49
**Historia:** SCRUM-3
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard` usando las credenciales de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).

## Datos de Prueba
* Cuenta descartable configurada en `.env`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | En `/dashboard`, pulsar `"Salir"` | Invoca `POST .../auth/v1/logout?scope=global` (`204`), limpia el `slug` y datos en memoria y redirige de inmediato a `/login` |
| 2 | Recargar la página (`F5`) o intentar abrir `/dashboard` nuevamente | Permanece en `/login` y bloquea el acceso a `/dashboard` sin nueva autenticación |

## Escenario Gherkin
```gherkin
Feature: Cierre de sesión seguro del profesional

  @Automate @Priority:High @Security @SCRUM-3 @SCRUM-32
  Scenario: Pulsar "Salir" limpia la vista, redirige a /login y bloquea el reingreso
    Given que el profesional tiene sesión activa en "/dashboard"
    When pulsa el botón "Salir"
    Then se cierra la sesión, se ocultan su slug y datos y es redirigido a "/login"
    When intenta recargar o navegar a "/dashboard"
    Then permanece bloqueado en "/login"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | SCRUM-49 | `SCRUM-32` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3 (#69)
