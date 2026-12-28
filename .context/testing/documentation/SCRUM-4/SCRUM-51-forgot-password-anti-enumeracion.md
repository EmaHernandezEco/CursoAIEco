# Caso de Prueba: Recuperación en /forgot-password mantiene respuesta anti-enumeración uniforme

**ID:** SCRUM-51
**Historia:** SCRUM-4
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Navegador sin sesión activa en `https://cita-ai.vercel.app/forgot-password`.

## Datos de Prueba
* Correo no registrado: `qa-noexiste-20261224@mailinator.com`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/forgot-password` e ingresar un correo no registrado | El campo acepta el formato válido |
| 2 | Pulsar `"Enviar enlace"` | Envía `POST .../auth/v1/recover` (`200`), muestra confirmación `"Email enviado"` uniforme y no revela si la cuenta existe |

## Escenario Gherkin
```gherkin
Feature: Recuperación de contraseña anti-enumeración

  @Automate @Priority:High @Security @SCRUM-4
  Scenario: Solicitud con correo no registrado devuelve confirmación uniforme sin enumerar cuentas
    Given que el usuario accede a "/forgot-password" sin sesión
    When ingresa un correo no registrado de formato válido y pulsa "Enviar enlace"
    Then el sistema responde HTTP 200 y muestra el mensaje uniforme "Email enviado" sin revelar si el correo existe
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | SCRUM-51 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Escenario 2
