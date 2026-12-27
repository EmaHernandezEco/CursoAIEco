# Bug: [Bloqueos de Tiempo] POST /api/availability/blocks devuelve HTTP 500 exponiendo constraint interno de PostgreSQL ante rangos invertidos o iguales

**ID:** SCRUM-40
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Alta
**Prioridad:** Media

## Descripción
El endpoint autenticado `POST /api/availability/blocks` no valida en la capa API que `start_time < end_time`. Ante rangos invertidos o iguales delega la validación a PostgreSQL y devuelve HTTP `500` filtrando literalmente el nombre de la tabla y la restricción interna (`new row for relation "time_blocks" violates check constraint "start_before_end"`).

## Pasos para Reproducir
1. Autenticarse en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Enviar `POST /api/availability/blocks` con `{"start_time":"2026-12-30T15:00:00.000Z","end_time":"2026-12-30T12:00:00.000Z","reason":"QA rango invertido API"}`.
3. Enviar `POST /api/availability/blocks` con `{"start_time":"2026-12-30T14:00:00.000Z","end_time":"2026-12-30T14:00:00.000Z","reason":"QA rango igual API"}`.

## Resultados
* **Esperado:** El backend debería validar `start_time < end_time` devolviendo HTTP `400 Bad Request` con un mensaje controlado en español y sin revelar nombres internos de tablas o constraints — según `.context/architecture/prd.md` · §3 Feature 2 y `.context/architecture/system-design.md` · §4 (`SCRUM-11`).
* **Real:** Ambas solicitudes devolvieron HTTP `500` con `{"error":"new row for relation \"time_blocks\" violates check constraint \"start_before_end\""}`.

## Evidencia
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
* `.context/testing/exploratory/api/postman/collections/exploratory-cita-ai-api.postman_collection.json`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Casos `C5` y `C6`: Rango invertido e igual en `POST /api/availability/blocks` devolviendo `500` con fuga de esquema | `SCRUM-40` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`)
* **IDs de traza:** `x-vercel-id: gru1::iad1::srmnq-1798332539052-57242e482c4a` (`C5`); `gru1::iad1::srmnq-1798332539356-1041b45aef4f` (`C6`)
