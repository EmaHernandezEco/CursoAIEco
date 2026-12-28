# Caso de Prueba: Bloqueo y redirección a /login en rutas privadas /dashboard* sin sesión (#69)

**ID:** SCRUM-48
**Historia:** SCRUM-3
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Contexto de navegador limpio sin cookies ni almacenamiento local (`0` cookies).

## Datos de Prueba
* Rutas privadas: `/dashboard`, `/dashboard/availability`, `/dashboard/clients`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Navegar directamente a `/dashboard` sin cookies | `middleware.ts` intercepta la petición y redirige a `/login` sin renderizar el panel |
| 2 | Navegar directamente a `/dashboard/availability` sin cookies | Redirige a `/login` sin exponer formularios de disponibilidad |
| 3 | Navegar directamente a `/dashboard/clients` sin cookies | Redirige a `/login` sin exponer la vista de clientes |

## Escenario Gherkin
```gherkin
Feature: Protección de rutas privadas del panel

  @Automate @Priority:High @Security @SCRUM-3 @SCRUM-31
  Scenario Outline: Acceso anónimo a rutas privadas redirige a /login
    Given que el visitante no posee cookies de sesión
    When navega directamente a "<ruta>"
    Then es redirigido a "/login" sin mostrar contenido del panel

    Examples:
      | ruta                    |
      | /dashboard              |
      | /dashboard/availability |
      | /dashboard/clients      |
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | SCRUM-48 | `SCRUM-31` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 3, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 4 (#69)
