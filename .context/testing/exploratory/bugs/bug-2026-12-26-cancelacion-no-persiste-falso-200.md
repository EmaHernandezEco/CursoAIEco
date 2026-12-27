# Bug: [Cancelación de Turnos] La cancelación de una cita devuelve HTTP 200 pero no persiste en base de datos ni libera el horario

**ID:** SCRUM-28
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
La cancelación de turnos por el profesional en `/dashboard` no persiste en la base de datos: el endpoint `POST /api/appointments/[id]/cancel` devuelve HTTP `200 {"success":true}` y el frontend oculta optimistamente la tarjeta del turno, pero el KPI `"Próxima Cita"` no se actualiza, al recargar (`F5`) la cita reaparece como confirmada y el horario continúa bloqueado en el portal público `/<slug>`. Invocar el mismo endpoint sobre una cita pasada (`2025-12-18`) o repetir la solicitud también responde `200 {"success":true}` sin validar filas afectadas (síntoma probable de política RLS bloqueando el `UPDATE` en `public.appointments` silenciosamente).

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. En `/dashboard`, localizar un turno futuro confirmado (p. ej. `31 de diciembre` a las `16:00`, `id: ac4963ac-7560-489f-a008-19f603709c24`).
3. Hacer clic en `"Cancelar"` y aceptar el diálogo de confirmación (`"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."`).
4. Verificar la respuesta de `POST /api/appointments/[id]/cancel` (`200 {"success":true}`), el mensaje `"No tienes citas próximas"` y la tarjeta KPI `"Próxima Cita"`.
5. Recargar `/dashboard` (`F5`) y consultar la fecha `2026-12-31` en `/qa-curso-eco-2026-147`.

## Resultados
* **Esperado:** La cita debería cambiar de forma persistente a estado `cancelled` en base de datos, permanecer eliminada de `"Próximas Citas"` tras recargar, actualizar los KPIs del dashboard y liberar inmediatamente el horario `16:00` en `/<slug>` — según `.context/architecture/prd.md` · §3 Feature 3 y `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` (trazado a `SCRUM-13` y `SCRUM-12`).
* **Real:** Tras recibir HTTP `200 {"success":true}`, `"Próxima Cita"` siguió mostrando `"16:00"`, al recargar (`F5`) la cita del `31/12 16:00` reapareció confirmada en `/dashboard` y el slot `16:00` siguió ausente en `/qa-curso-eco-2026-147`. Además, cancelar una cita pasada (`bc2cccca-830a-4015-acc1-519d5ae3c17b`) o repetir la llamada devolvió igualmente `200 {"success":true}`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelacion-kpi-desincronizado-fail.png`
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelacion-tras-reload-fail.png`
* `.context/testing/exploratory/ui/evidence/agenda-disponibilidad-clientes-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13`, `SCRUM-12` | Escenario 6: Cancelación de turno (`confirm` aceptado), KPI inmediato, recarga `F5` y verificación de slot `16:00` en `/<slug>` | `SCRUM-28` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelacion-tras-reload-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`), `appointment_id: ac4963ac-7560-489f-a008-19f603709c24` (`2026-12-31T19:00:00Z`) y `bc2cccca-830a-4015-acc1-519d5ae3c17b` (`2025-12-18T12:00:00Z`)
* **IDs de traza:** Pendiente captura de cabecera `x-vercel-id` en corrida dedicada de Capa API (`exploratory-api-test.md`)
