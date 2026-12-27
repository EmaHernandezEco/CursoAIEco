# Bug: [API Privada] DELETE /api/availability/blocks y POST /api/appointments/[id]/cancel devuelven falso 200 {"success":true} para UUID inexistente

**ID:** SCRUM-42
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Media
**Prioridad:** Baja

## Descripción
Los endpoints autenticados `DELETE /api/availability/blocks?id=<UUID>` y `POST /api/appointments/<UUID>/cancel` no validan la cantidad de filas afectadas en base de datos y responden HTTP `200 {"success":true}` incluso ante el UUID inexistente `00000000-0000-0000-0000-000000000000`. Esto enmascara fallos reales de persistencia o bloqueo por RLS (como en `SCRUM-28`) y resulta inconsistente con `POST /api/public/appointments/[id]/cancel`, que sí devuelve `404 {"error":"Cita no encontrada"}`.

## Pasos para Reproducir
1. Autenticarse en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Enviar `DELETE https://cita-ai.vercel.app/api/availability/blocks?id=00000000-0000-0000-0000-000000000000`.
3. Enviar `POST https://cita-ai.vercel.app/api/appointments/00000000-0000-0000-0000-000000000000/cancel`.

## Resultados
* **Esperado:** Al intentar eliminar o cancelar un recurso cuyo UUID no existe o no produjo filas afectadas, el servidor debería devolver HTTP `404 Not Found` — según `.context/architecture/system-design.md` · §4 (consistencia REST en rutas privadas `SCRUM-11` y `SCRUM-13`).
* **Real:** Ambos endpoints respondieron HTTP `200 {"success":true}` (`262 ms` y `274 ms`).

## Evidencia
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
* `.context/testing/exploratory/api/postman/collections/exploratory-cita-ai-api.postman_collection.json`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11`, `SCRUM-13` | Casos `C7` y `C10`: `DELETE /api/availability/blocks` y `POST /api/appointments/[id]/cancel` con UUID `00000000-...` | `SCRUM-42` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`) y UUID inexistente `00000000-0000-0000-0000-000000000000`
* **IDs de traza:** `x-vercel-id: gru1::iad1::srmnq-1798332539636-b9932fcbc7b5` (`C7`); `gru1::iad1::srmnq-1798332540676-0e7e898520fe` (`C10`)
