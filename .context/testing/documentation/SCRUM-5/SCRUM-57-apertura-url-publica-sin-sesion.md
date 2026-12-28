# Caso de Prueba: Apertura de la URL pública copiada sin sesión carga el portal del profesional

**ID:** SCRUM-57
**Historia:** SCRUM-5
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* URL pública obtenida desde `/dashboard` (`https://cita-ai.vercel.app/qa-curso-eco-2026-147`).
* Contexto de navegador limpio sin cookies.

## Datos de Prueba
* `slug`: `qa-curso-eco-2026-147`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir la URL pública en un navegador sin sesión | Carga el perfil público del profesional sin redirigir a `/login` ni pedir contraseña |
| 2 | Verificar presencia del selector de fecha y horarios | Muestra la interfaz de reserva pública del profesional correspondiente |

## Escenario Gherkin
```gherkin
Feature: Acceso público mediante la URL del panel

  @Automate @Priority:High @SCRUM-5
  Scenario: Abrir la URL pública en un contexto sin sesión carga el portal del profesional
    Given que el profesional obtuvo su URL pública desde "/dashboard"
    When un visitante sin sesión abre esa URL
    Then carga directamente el portal público del profesional sin exigir inicio de sesión
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | SCRUM-57 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
