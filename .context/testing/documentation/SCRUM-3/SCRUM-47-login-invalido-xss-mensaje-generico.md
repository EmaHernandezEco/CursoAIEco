# Caso de Prueba: Rechazo de login inválido y neutralización de payload XSS con mensaje genérico

**ID:** SCRUM-47
**Historia:** SCRUM-3
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Navegador sin sesión activa en `https://cita-ai.vercel.app/login`.

## Datos de Prueba
* Correo inexistente: `qa-invalido-20261226@mailinator.com`.
* Contraseña sintética con payload XSS: `<script>alert(1)</script>`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/login` | Se muestra el formulario de inicio de sesión |
| 2 | Ingresar el correo inexistente y el payload XSS en contraseña y pulsar `"Iniciar Sesión"` | El acceso es denegado, no se ejecuta JavaScript y se muestra un mensaje genérico uniforme sin revelar qué campo falló |

## Escenario Gherkin
```gherkin
Feature: Seguridad en inicio de sesión

  @Automate @Priority:High @SCRUM-3
  Scenario: Inicio de sesión fallido con payload XSS muestra mensaje genérico sin ejecutar script
    Given que el usuario está en "/login"
    When envía un correo inexistente y un payload XSS en la contraseña
    Then el sistema deniega el acceso mostrando un mensaje genérico uniforme
    And no ejecuta código JavaScript ni revela si el correo existe
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | SCRUM-47 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
