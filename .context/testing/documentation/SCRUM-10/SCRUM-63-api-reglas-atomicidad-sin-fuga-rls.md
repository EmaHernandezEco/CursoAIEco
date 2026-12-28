# Caso de Prueba: Atomicidad e inyección segura de professional_id en POST /api/availability/rules

**ID:** SCRUM-63
**Historia:** SCRUM-10
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado con 5 reglas válidas (`L–V 09:00–17:00`) activas.

## Datos de Prueba
* Payload sin `professional_id` en los ítems de `rules` (o con error forzado en inserción).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Enviar `POST /api/availability/rules` omitiendo `professional_id` en el array `rules` | El servidor inyecta `professional_id` desde la sesión o rechaza con `400` sin filtrar mensajes RLS de PostgreSQL |
| 2 | Consultar `GET /api/public/availability` tras una petición fallida | Las reglas previas (`L–V 09:00–17:00`) permanecen intactas (operación transaccional, nunca devuelve `[]` por borrado parcial) |

## Escenario Gherkin
```gherkin
Feature: Integridad transaccional al actualizar disponibilidad

  @Automate @Priority:High @API @SCRUM-10 @SCRUM-39
  Scenario: Un error en POST /api/availability/rules no borra las reglas existentes ni filtra errores RLS
    Given que el profesional autenticado tiene reglas activas de Lunes a Viernes
    When envía un payload sin "professional_id" en POST "/api/availability/rules"
    Then el servidor no filtra errores internos RLS con HTTP 500
    And ante cualquier rechazo conserva intactas las reglas previas en la agenda
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | SCRUM-63 | `SCRUM-39` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 7, score 2.9
* **Criterio de aceptación cubierto:** `story.md` · Escenarios 2 y 4
