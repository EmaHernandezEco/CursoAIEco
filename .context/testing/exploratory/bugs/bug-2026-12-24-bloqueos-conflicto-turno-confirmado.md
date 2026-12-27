# Bug: [Bloqueos de Tiempo] Bloqueo sobre horario con turno confirmado se guarda y muestra sin advertencia ni gestión de conflicto (#52, #58)

**ID:** SCRUM-26
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Cuando un profesional crea o mantiene un bloqueo de tiempo sobre un rango que ya tiene turnos en estado `confirmed`, el sistema lo persiste en silencio y lo muestra en `"Bloqueos Activos"` sin ninguna advertencia, indicador visual de conflicto ni flujo para cancelar o notificar a los clientes afectados, reproduciendo los incidentes de soporte `#52` y `#58`.

## Pasos para Reproducir
1. Contar con al menos un turno en estado `confirmed` en la agenda futura del profesional (p. ej., `24/12/2026` a las `10:00`).
2. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
3. Ir a `/dashboard/availability` y crear un bloqueo que cubra ese horario (`24/12/2026`, `09:00` a `11:00`).
4. Revisar `"Bloqueos Activos"` en `/dashboard/availability` y `"Próximas Citas"` en `/dashboard`.

## Resultados
* **Esperado:** El sistema debería gestionar explícitamente la superposición con turnos ya confirmados (advertir listando turnos afectados con opción de cancelarlos y notificar, o impedir el bloqueo hasta cancelarlos) — según `.context/architecture/prd.md` · §3 Feature 2 y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · tickets `#52` y `#58` *(elección exacta entre opciones pendiente de definición formal por Product Owner)*.
* **Real:** El bloqueo `"Vacaciones sobre turno confirmado"` (`24/12/26, 9:00 a. m. - 11:00 a. m.`) se muestra en `"Bloqueos Activos"` sin ningún aviso de conflicto mientras el turno de las `10:00` permanece activo en `"Próximas Citas"`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-conflicto-turno-confirmado-fail.png`
* `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/evidence/2026-12-23-bloqueo-sobre-turno-confirmado.png`
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenario 8: Consistencia visual de bloqueo existente superpuesto con turno confirmado (`#52`, `#58`) | `SCRUM-26` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-conflicto-turno-confirmado-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`), turno descartable `QA Cliente Eco` (`24/12/2026 10:00`) y bloqueo `09:00–11:00`
* **IDs de traza:** No aplica (observación de estado persistido en `/dashboard/availability` y `/dashboard`)
