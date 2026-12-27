# Bug: [Disponibilidad Recurrente] POST /api/availability/rules borra reglas fuera de transacción (500 RLS) y persiste horarios invertidos sin validación backend

**ID:** SCRUM-39
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
El endpoint `POST /api/availability/rules` tiene dos fallos críticos de integridad y validación en backend:
1. Ejecuta `DELETE` de las reglas vigentes fuera de transacción antes del `INSERT` y depende de que el cliente envíe `professional_id` en cada objeto de `rules`. Si falta `professional_id`, devuelve HTTP `500` exponiendo el detalle interno de PostgreSQL (`new row violates row-level security policy for table "availability_rules"`) mientras las reglas previas ya fueron eliminadas, dejando la agenda vacía (`GET /api/public/availability` → `[]`).
2. Cuando el payload incluye `professional_id`, acepta y persiste con HTTP `200 {"success":true}` un rango horario invertido (`day_of_week: 6, start_time: "15:00", end_time: "12:00"`), demostrando que no existe validación en servidor ni constraint en base de datos.

## Pasos para Reproducir
1. Autenticarse en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Enviar `POST /api/availability/rules` con `{"rules":[{"day_of_week":6,"start_time":"15:00","end_time":"12:00"}]}` (sin `professional_id`).
3. Verificar la respuesta `500` y consultar `GET /api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=2026-12-31` (devuelve `[]`).
4. Enviar `POST /api/availability/rules` incluyendo `professional_id` con `"start_time":"15:00","end_time":"12:00"`. *(Restaurar luego las reglas válidas `L–V 09:00–17:00`.)*

## Resultados
* **Esperado:** El servidor debería tomar `professional_id` exclusivamente desde la sesión autenticada, validar `start_time < end_time` devolviendo `400 Bad Request` y ejecutar el reemplazo de reglas de forma atómica sin perder las reglas existentes ni filtrar errores RLS — según `.context/architecture/prd.md` · §3 Feature 2 y `.context/architecture/system-design.md` · §4 (`SCRUM-10`).
* **Real:** Sin `professional_id` respondió `500 {"error":"new row violates row-level security policy for table \"availability_rules\""}` destruyendo toda la disponibilidad vigente (`[]`); con `professional_id` aceptó y persistió `15:00–12:00` con `200 {"success":true}`.

## Evidencia
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
* `.context/testing/exploratory/api/postman/collections/exploratory-cita-ai-api.postman_collection.json`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | Casos `C8` y `C8b`: Borrado no transaccional con fuga RLS (`500`) y persistencia `200` de rango invertido en `POST /api/availability/rules` | `SCRUM-39` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`, reglas restauradas a `L–V 09:00–17:00` tras la prueba)
* **IDs de traza:** `x-vercel-id: gru1::iad1::xszl5-1798332539896-c0be1293f860` (`C8`); `gru1::iad1::x2xlv-1798332735024-a0309134490b` (`C8b`)
