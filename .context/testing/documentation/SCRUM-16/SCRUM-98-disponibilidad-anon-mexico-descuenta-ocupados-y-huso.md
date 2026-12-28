# Caso de Prueba: Disponibilidad pública anónima y desde America/Mexico_City descuenta turnos ocupados y explicita huso horario (#35)

**ID:** SCRUM-98
**Historia:** SCRUM-16
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Existe un turno futuro `confirmed` en `2026-12-31 16:00` (`19:00Z`) para `qa-curso-eco-2026-147`.
* Contexto de navegador limpio (`0` cookies) configurado en `timezoneId: America/Mexico_City` (`UTC-6`).

## Datos de Prueba
* `professionalId: b309e773-b0d9-439a-96c2-c6aff2346da7`, fecha `2026-12-31`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Consultar `/qa-curso-eco-2026-147` y `GET /api/public/availability?...&date=2026-12-31` sin sesión desde `America/Mexico_City` | El slot `19:00Z` (`16:00` AR) **no aparece** en la lista devuelta por la API ni en la UI |
| 2 | Verificar presentación horaria en UI | Las etiquetas indican explícitamente la zona horaria (o convierten correctamente a `America/Mexico_City` según defina Producto) |

## Escenario Gherkin
```gherkin
Feature: Disponibilidad en tiempo real y claridad de zona horaria

  @Automate @Priority:High @SCRUM-16 @SCRUM-30
  Scenario: Un visitante anónimo en otro huso horario no ve turnos ya ocupados y distingue la zona horaria
    Given que existe un turno futuro confirmado a las 19:00Z para el profesional
    When un visitante anónimo en "America/Mexico_City" consulta la disponibilidad pública para esa fecha
    Then el horario 19:00Z no se ofrece en GET "/api/public/availability" ni en la interfaz
    And la interfaz explicita o convierte correctamente la zona horaria de los horarios mostrados
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-16` | SCRUM-98 | `SCRUM-30` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 2, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenario 3 (#35, `RN-01`)
