# Bug: [Cancelación Pública] POST /api/public/appointments/[id]/cancel permite cancelar cualquier cita (incluso pasadas) sin autorización ni token (IDOR)

**ID:** SCRUM-38
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
El endpoint público `POST /api/public/appointments/[id]/cancel` permite cancelar cualquier turno en base de datos sin autenticación, cookie ni token de autorización, bastando conocer el UUID de la cita. Al operar con `service_role`, ejecuta efectivamente la cancelación en `public.appointments` incluso para citas ya pasadas (`2025-12-18`), materializando el riesgo crítico de seguridad documentado en `system-design.md` §4 (IDOR / Broken Access Control).

## Pasos para Reproducir
1. En un cliente HTTP sin cookies ni cabeceras de sesión, enviar `POST https://cita-ai.vercel.app/api/public/appointments/bc2cccca-830a-4015-acc1-519d5ae3c17b/cancel` (cita descartable pasada `2025-12-18`).
2. Sin sesión ni token, enviar `POST https://cita-ai.vercel.app/api/public/appointments/ac4963ac-7560-489f-a008-19f603709c24/cancel` (cita descartable futura `2026-12-31 16:00`).
3. Consultar `GET https://cita-ai.vercel.app/api/appointments` autenticado con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).

## Resultados
* **Esperado:** La cancelación pública debe exigir un token firmado o de un solo uso asociado al turno, rechazar solicitudes sin autorización (`401`/`403`) y rechazar turnos ya pasados (`400`) — según `.context/architecture/system-design.md` · §4 Diseño de interfaces y `.context/architecture/prd.md` · §3 Feature 5 (`SCRUM-17`).
* **Real:** Ambas solicitudes anónimas devolvieron HTTP `200 {"success":true}` (`336 ms` y `313 ms`), y la consulta posterior a `GET /api/appointments` devolvió `[]`, confirmando que la cita futura fue efectivamente cancelada en base de datos sin control de acceso.

## Evidencia
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
* `.context/testing/exploratory/api/postman/collections/exploratory-cita-ai-api.postman_collection.json`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | Casos `C12`, `C13` y `Post-C13`: Cancelación pública sin token sobre cita pasada y cita futura (`service_role` IDOR) | `SCRUM-38` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* **Datos de prueba usados:** citas descartables propias `bc2cccca-830a-4015-acc1-519d5ae3c17b` (`2025-12-18`) y `ac4963ac-7560-489f-a008-19f603709c24` (`2026-12-31`)
* **IDs de traza:** `x-vercel-id: gru1::iad1::skk6z-1798332541644-d866fbe23552` (`C12`); `gru1::iad1::d5558-1798332541980-a82749794a15` (`C13`)
