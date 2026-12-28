# Caso de Prueba: Rechazo 400 de nombre solo espacios, payload vacío y correo inválido en POST /api/public/appointments

**ID:** SCRUM-92
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Cliente HTTP anónimo apuntando a `POST /api/public/appointments`.

## Datos de Prueba
* Payload vacío `{}`; payload con `clientName: "     "` y `clientEmail: "no-es-email"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/public/appointments` con `{}` | Devuelve HTTP `400 {"error":"Completa todos los campos obligatorios."}` sin crear cita |
| 2 | Enviar `clientName: "     "` y `clientEmail: "no-es-email"` | Devuelve HTTP `400 {"error":"Completa todos los campos obligatorios."}` |

## Escenario Gherkin
```gherkin
Feature: Validación de entrada en reservas públicas

  @Automate @Priority:High @API @SCRUM-15
  Scenario: POST /api/public/appointments rechaza payloads vacíos, solo espacios y correos inválidos
    When se envía POST "/api/public/appointments" con payload vacío o nombre de solo espacios y correo inválido
    Then el servidor responde HTTP 400 sin crear ningún turno
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-92 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3
