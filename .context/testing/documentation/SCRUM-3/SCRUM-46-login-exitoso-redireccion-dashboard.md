# Caso de Prueba: Inicio de sesión exitoso con credenciales válidas y redirección a /dashboard

**ID:** SCRUM-46
**Historia:** SCRUM-3
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional registrado y confirmado configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
* Contexto de navegador sin sesión activa.

## Datos de Prueba
* Usuario y contraseña referenciados desde `.env` (`TEST_USER_EMAIL` y `TEST_USER_PASSWORD`, nunca en claro).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Navegar a `https://cita-ai.vercel.app/` | Redirige a `/login` con título `Iniciar Sesión - CITA AI` sin errores de consola |
| 2 | Ingresar `TEST_USER_EMAIL` y `TEST_USER_PASSWORD` y pulsar `"Iniciar Sesión"` | `POST .../auth/v1/token` devuelve `200` y emite cookie de sesión `httpOnly` |
| 3 | Verificar vista posterior | Redirige a `/dashboard` (`200`) mostrando el correo del profesional y su panel sin errores `4xx`/`5xx` |

## Escenario Gherkin
```gherkin
Feature: Inicio de sesión seguro del profesional

  @Automate @Priority:High @Smoke @SCRUM-3
  Scenario: Inicio de sesión exitoso y redirección al panel
    Given que el profesional no tiene sesión iniciada en "/login"
    When ingresa las credenciales válidas de ".env" y pulsa "Iniciar Sesión"
    Then es autenticado mediante cookie httpOnly y redirigido a "/dashboard" sin errores
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | SCRUM-46 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 3.0
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
