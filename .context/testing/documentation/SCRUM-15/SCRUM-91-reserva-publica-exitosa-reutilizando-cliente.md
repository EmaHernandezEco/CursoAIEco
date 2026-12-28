# Caso de Prueba: Reserva exitosa sin cuenta reutilizando cliente existente y confirmación en /booking/success

**ID:** SCRUM-91
**Historia:** SCRUM-15
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Visitante sin sesión en `/qa-curso-eco-2026-147` con un horario futuro disponible.
* Cliente descartable `qa-cliente-20261223@mailinator.com` ya registrado (`client_id` existente).

## Datos de Prueba
* `Nombre Completo`: `"QA Cliente Eco"`.
* `Correo Electrónico`: `"qa-cliente-20261223@mailinator.com"`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Seleccionar un horario futuro libre, completar nombre y correo y pulsar `"Confirmar Reserva"` | `POST /api/public/appointments` devuelve HTTP `201`, reutiliza `client_id` existente y crea turno `confirmed` |
| 2 | Verificar redirección | Redirige a `/booking/success` mostrando `"¡Cita Confirmada!"`, profesional, fecha y hora |

## Escenario Gherkin
```gherkin
Feature: Auto-reserva pública sin cuenta

  @Automate @Priority:High @SCRUM-15
  Scenario: Un cliente existente reserva sin cuenta y recibe confirmación inmediata en /booking/success
    Given que el cliente sin sesión selecciona un horario futuro disponible en "/<slug>"
    When completa su nombre y un correo ya registrado en clients y pulsa "Confirmar Reserva"
    Then POST "/api/public/appointments" devuelve HTTP 201 reutilizando su client_id
    And redirige a "/booking/success" mostrando los datos de la cita confirmada
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | SCRUM-91 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 1 y 2
