# Caso de Prueba: Validación de longitud de nombre, contraseña débil y no enumeración de slugs en registro

**ID:** SCRUM-44
**Historia:** SCRUM-2
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Navegador sin sesión activa en `https://cita-ai.vercel.app/login` (vista `"Crea tu cuenta profesional"`).

## Datos de Prueba
* `Nombre Completo`: cadena sintética de `150` caracteres.
* `Correo Electrónico`: correo sintético descartable (`qa-goldilocks@example.com`).
* `Contraseña`: `"abcdefgh"` (8 minúsculas sin mayúscula ni número).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/login` y pulsar `"Regístrate gratis"` | Se muestra el formulario `"Crea tu cuenta profesional"` |
| 2 | Ingresar 150 caracteres en `"Nombre Completo"` y `"abcdefgh"` en `"Contraseña"` | El campo `"Nombre Completo"` respeta `maxLength` y el formulario valida complejidad de contraseña |
| 3 | Pulsar `"Registrarse"` e inspeccionar red | No se dispara consulta anónima `GET .../rest/v1/professionals?select=id&slug=eq...` ni se registra con clave débil |

## Escenario Gherkin
```gherkin
Feature: Registro de profesional seguro y validado

  @Automate @Priority:High @SCRUM-2 @SCRUM-34
  Scenario: Rechazo de nombre excesivo, clave débil y ausencia de enumeración anónima de slugs
    Given que el usuario está sin sesión en el formulario de registro profesional
    When intenta registrarse con un nombre de 150 caracteres y una contraseña débil "abcdefgh"
    Then el sistema aplica el límite de longitud y valida complejidad de contraseña
    And no realiza consultas anónimas a "rest/v1/professionals" que permitan enumerar slugs
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-2` | SCRUM-44 | `SCRUM-34` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 4, score 2.7
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 5
