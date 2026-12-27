# Sesión Exploratoria API: Endpoints Públicos y Privados de Cita.ai

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Modo de ejecución:** Ejecutado (Playwright `APIRequestContext` — contexto anónimo `0` cookies y contexto autenticado real)
**Autenticación / cuenta de prueba:** `.env` (`TEST_USER_EMAIL`: `qa-eco-20261223@mailinator.com`, contraseña referenciada vía `TEST_USER_PASSWORD`, cookies de sesión en memoria sin exposición en claro)

## Fuente de Entrada
* Documentos UI (handoffs `ui-to-api-db`) + diseño de arquitectura
* `.context/architecture/system-design.md` (§4 Diseño de interfaces)
* `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-24-bloqueos-horarios.md`
* `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-cuenta-y-acceso.md`
* `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-portal-publico-reservas.md`
* `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-agenda-disponibilidad-clientes.md`

> **Advertencia de entorno:** **Producción** es el único ambiente activo confirmado (`environments.md`). Todas las operaciones de escritura o cancelación recayeron exclusivamente sobre la cuenta descartable y las citas descartables generadas por QA, y las reglas semanales (`L–V 09:00–17:00`) fueron restauradas y verificadas (`8` slots en `2026-12-31`) al finalizar la sesión.

## Resultados

| # | Caso | Status Esperado | Status Real | Latencia | Resultado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| A1 | `GET /api/appointments` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 1100 ms *(cold start)* | PASS |
| A2 | `GET /api/clients` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 220 ms | PASS |
| A3 | `GET /api/availability/blocks` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 210 ms | PASS |
| A4 | `POST /api/availability/blocks` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 200 ms | PASS |
| A5 | `DELETE /api/availability/blocks` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 204 ms | PASS |
| A6 | `POST /api/availability/rules` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 196 ms | PASS |
| A7 | `PUT /api/professionals/settings` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 239 ms | PASS |
| A8 | `POST /api/appointments/[id]/cancel` sin sesión | `401 Unauthorized` | `401` (`{"error":"Unauthorized"}`) | 206 ms | PASS |
| B1 | `GET /api/public/availability` (`2026-12-31`, slot `16:00` confirmado, anónimo) | `200` sin slot `16:00` (< 500 ms) | `200` **incluyendo `16:00` ocupado** | 1171 ms | FAIL (`SCRUM-30`, causa raíz RLS `anon`) |
| B2 | `GET /api/public/availability` fecha pasada (`2025-12-18`, `RN-03`) | `400 Bad Request` o `[]` | `200` con 8 slots (incluido `09:00` ocupado) | 492 ms | FAIL (`SCRUM-29`) |
| B3 | `GET /api/public/availability` sin parámetros | `400 Bad Request` | `400` (`{"error":"Missing parameters"}`) | 189 ms | PASS *(mensaje en inglés)* |
| B4 | `GET /api/public/availability` con `professionalId=invalid-id` | `400 Bad Request` | `200` (`[]`) | 591 ms | FAIL (`API-4`) |
| B5 | `GET /api/public/availability` con `date=9999-99-99` | `400 Bad Request` | `500` (body vacío `""`) | 193 ms | FAIL (`API-4`) |
| B6 | `POST /api/public/appointments` payload vacío `{}` | `400 Bad Request` | `400` (`Completa todos los campos...`) | 213 ms | PASS |
| B7 | `POST /api/public/appointments` nombre solo espacios + email inválido | `400 Bad Request` | `400` (`Completa todos los campos...`) | 197 ms | PASS |
| B8 | `POST /api/public/appointments` slot ocupado (`19:00Z`) + mass assignment `status: "cancelled"` | `409 Conflict` (`SLOT_OCCUPIED`) | `409` (`code: "SLOT_OCCUPIED"`) | 542 ms | PASS |
| B9 | `POST /api/public/appointments/[UUID inexistente]/cancel` | `404 Not Found` | `404` (`{"error":"Cita no encontrada"}`) | 257 ms | PASS |
| C1 | `GET /api/appointments` autenticado | `200 OK` (contrato citas) | `200` (confirma `ac4963ac-...` `confirmed`) | 471 ms | PASS |
| C2 | `GET /api/clients` autenticado | `200 OK` (contrato clientes) | `200` (`1` cliente descartable) | 416 ms | PASS |
| C3 | `GET /api/availability/blocks` autenticado | `200 OK` (contrato bloqueos) | `200` (`1` bloqueo activo) | 351 ms | PASS |
| C4 | `GET /api/availability/rules` autenticado | `405 Method Not Allowed` | `405` | 192 ms | PASS |
| C5 | `POST /api/availability/blocks` rango invertido (`15:00` → `12:00`) | `400 Bad Request` | `500` (fuga `time_blocks`/`start_before_end`) | 300 ms | FAIL (`API-3`) |
| C6 | `POST /api/availability/blocks` rango igual (`14:00` → `14:00`) | `400 Bad Request` | `500` (fuga `time_blocks`/`start_before_end`) | 278 ms | FAIL (`API-3`) |
| C7 | `DELETE /api/availability/blocks?id=00000000-...` (UUID inexistente) | `404 Not Found` | `200` (`{"success":true}`) | 262 ms | FAIL (`API-5`) |
| C8 | `POST /api/availability/rules` sin `professional_id` en ítems | `400` o inyección de `user.id` en servidor sin borrar previas | `500` (fuga RLS `availability_rules`) **y borró todas las reglas previas (`[]`)** | 510 ms | FAIL (`API-2`, crítico no transaccional) |
| C8b | `POST /api/availability/rules` con `professional_id` y rango invertido (`15:00–12:00`) | `400 Bad Request` | `200` (`{"success":true}`) **persistido** | — | FAIL (`API-2`, sin validación backend) |
| C9 | `PUT /api/professionals/settings` (`appointment_duration_minutes: -10`) | `400 Bad Request` | `400` (`{"error":"Duración inválida"}`) | 268 ms | PASS |
| C10 | `POST /api/appointments/00000000-.../cancel` autenticado (UUID inexistente) | `404 Not Found` | `200` (`{"success":true}`) | 274 ms | FAIL (`API-5`) |
| C11 | `POST /api/appointments/ac4963ac-.../cancel` autenticado (cita futura) | `200` con persistencia `cancelled` | `200` (`{"success":true}`) sin cambiar estado en BD | 221 ms | FAIL (`SCRUM-28`) |
| C12 | `POST /api/public/appointments/bc2cccca-.../cancel` sin sesión ni token (cita pasada `2025-12-18`) | `401`/`403` o `400` (cita pasada) | `200` (`{"success":true}`) | 336 ms | FAIL (`API-1`, IDOR crítico) |
| C13 | `POST /api/public/appointments/ac4963ac-.../cancel` sin sesión ni token (cita futura `2026-12-31`) | `401`/`403` (requiere token de cancelación) | `200` (`{"success":true}`) **y canceló realmente la cita (`GET /api/appointments` → `[]`)** | 313 ms | FAIL (`API-1`, IDOR crítico) |
| N1 | Concurrencia simultánea (`Promise.all`) en `POST /api/public/appointments` | `1×201` + `N×409` | — | — | No ejecutado |
| N2 | Rate limiting / ráfagas en `/api/public/appointments` | `429 Too Many Requests` | — | — | No ejecutado |
| N3 | Aislamiento multi-profesional (IDOR entre dos cuentas profesionales) | `403`/`404` | — | — | No ejecutado |
| N4 | Límite de 10 clientes gratuitos vía `POST /api/public/appointments` | `403`/`422` en cliente #11 | — | — | No ejecutado |

**Resumen:** **35 casos diseñados** — **31 ejecutados** (**18 PASS**, **13 FAIL**) y **4 `No ejecutado`**.

## Diferencias contra el diseño

* **Autorización de rutas API vs. páginas (`system-design.md` §4):** Contrariamente a las páginas `/dashboard*` (que responden `200` sin sesión, `SCRUM-31`), **los 8 endpoints privados bajo `/api/*` sí validan sesión y devuelven `401 {"error":"Unauthorized"}`** en ausencia de cookie.
* **Cancelación pública con `service_role` (`system-design.md` §4):** El riesgo advertido en las notas técnicas está **100% activo y explotable en Producción (`API-1`)**: `POST /api/public/appointments/[id]/cancel` no valida ningún token ni firma, acepta cualquier UUID de turno (incluso citas pasadas) y ejecuta el `UPDATE` en base de datos, vaciando `GET /api/appointments`.
* **Asimetría RLS en `appointments` (causas raíz de `SCRUM-28` y `SCRUM-30`):**
  1. `POST /api/appointments/[id]/cancel` (privado) usa el cliente autenticado donde RLS bloquea silenciosamente `UPDATE` (`0` filas afectadas, `200 {"success":true}`), mientras que el endpoint público usa `service_role` y sí persiste la cancelación.
  2. `GET /api/public/availability` en contexto anónimo devolvió los horarios `confirmed` (`16:00` en `2026-12-31` y `09:00` en `2025-12-18`) como disponibles pese a `x-vercel-cache: MISS`, lo que apunta a que consulta `appointments` con cliente `anon` bloqueado por RLS en lugar de filtrar todos los turnos ocupados.
* **Atomicidad y validación en `POST /api/availability/rules` (`API-2`):** El endpoint realiza `DELETE` + `INSERT` fuera de transacción, confía en que el cliente envíe `professional_id` (si falta, borra todas las reglas existentes y falla con `500` de RLS) y no valida `start_time < end_time` en servidor (`200` para `15:00–12:00`).
* **Fuga de errores internos de PostgreSQL (`API-3`, `API-2`):** `POST /api/availability/blocks` y `POST /api/availability/rules` devuelven mensajes literales de PostgreSQL (`time_blocks`, `start_before_end`, política RLS de `availability_rules`) con HTTP `500` en lugar de `400` controlado.
* **Latencia sobre umbral `< 500 ms`:** Se observaron tiempos superiores a `500 ms` en `A1` (`1100 ms`), `B1` (`1171 ms`), `B4` (`591 ms`), `B8` (`542 ms`) y `C8` (`510 ms`).

## Defectos Nuevos Detectados en Capa API

* **`SCRUM-38` / `API-1` (Crítica — Seguridad / IDOR, `SCRUM-17`):** `POST /api/public/appointments/[id]/cancel` permite cancelar cualquier cita (futuras y pasadas) sin autenticación ni token, bastando conocer el UUID (`C12`, `C13` → `200`, verificado en `GET /api/appointments` → `[]`).
* **`SCRUM-39` / `API-2` (Crítica — Integridad / Transaccionalidad / Validación, `SCRUM-10`):** `POST /api/availability/rules` borra las reglas existentes fuera de transacción antes del `INSERT` (dejando la agenda vacía con `500` si falta `professional_id`), y cuando recibe `professional_id` acepta y guarda horarios invertidos (`15:00–12:00` → `200`).
* **`SCRUM-40` / `API-3` (Alta — Manejo de errores / Fuga de esquema DB, `SCRUM-11`):** `POST /api/availability/blocks` devuelve HTTP `500` exponiendo el error crudo de PostgreSQL (`new row for relation "time_blocks" violates check constraint "start_before_end"`) ante rangos invertidos o iguales en lugar de `400`.
* **`SCRUM-41` / `API-4` (Media — Manejo de errores / Contrato, `SCRUM-14`):** `GET /api/public/availability` responde `500` sin body para fecha inválida (`9999-99-99`), `200 []` para `professionalId` malformado y mensajes en inglés (`"Missing parameters"`).
* **`SCRUM-42` / `API-5` (Media — Contrato HTTP, `SCRUM-11` y `SCRUM-13`):** `DELETE /api/availability/blocks` y `POST /api/appointments/[id]/cancel` devuelven `200 {"success":true}` ante UUIDs inexistentes (`00000000-...`) en lugar de `404`.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | `C12`, `C13` + `Post-C13`: Cancelación pública sin token sobre citas pasadas y futuras (`service_role` IDOR) | `SCRUM-38` (`bug-2026-12-26-api-cancelacion-publica-idor-sin-token.md`) | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-10` | `C8`, `C8b`: Borrado no transaccional + fuga RLS + aceptación `200` de rango invertido en `POST /api/availability/rules` | `SCRUM-39` (`bug-2026-12-26-api-reglas-no-transaccional-rango-invertido.md`) | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-11` | `C5`, `C6`: HTTP `500` exponiendo constraint `time_blocks`/`start_before_end` en `POST /api/availability/blocks` | `SCRUM-40` (`bug-2026-12-26-api-bloqueos-500-fuga-constraint-postgres.md`) | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-14` | `B4`, `B5`, `B3`: `500` vacío con fecha inválida y `200 []` con UUID inválido en `GET /api/public/availability` | `SCRUM-41` (`bug-2026-12-26-api-disponibilidad-publica-500-fecha-invalida.md`) | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-11`, `SCRUM-13` | `C7`, `C10`: Falso `200 {"success":true}` con UUID inexistente en `DELETE blocks` y `POST cancel` privado | `SCRUM-42` (`bug-2026-12-26-api-falso-200-uuid-inexistente.md`) | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-13`, `SCRUM-12` | `C11` vs `C13` + `C1`: Confirmación de causa raíz RLS en cancelación privada | `SCRUM-28` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-14`, `SCRUM-15` | `B2`: `GET /api/public/availability` ofreciendo 8 slots en `2025-12-18` (`RN-03`) | `SCRUM-29` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |
| `SCRUM-16` | `B1`, `B2` vs `B8`: Slots confirmados visibles en contexto `anon` con `x-vercel-cache: MISS` | `SCRUM-30` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Sin cobertura

* **N1 (Concurrencia simultánea en `POST /api/public/appointments`):** No ejecutado por restricción de pruebas de carga/concurrencia sobre Producción sin entorno aislado.
* **N2 (Rate limiting / ráfagas):** No ejecutado sobre Producción.
* **N3 (Aislamiento multi-profesional entre dos cuentas reales):** No ejecutado por ausencia de segunda cuenta de prueba en ambiente aislado.
* **N4 (Límite de 10 clientes del plan gratuito — `SCRUM-21`/`SCRUM-22`):** No ejecutado por prohibición de alta masiva de clientes (`>= 10`) en Producción.
* **Auditoría directa de tablas y políticas RLS en PostgreSQL:** Pendiente de acceso de solo lectura de QA a Supabase (transferido a `.context/testing/exploratory/handoffs/api-to-db-2026-12-26-cita-ai.md`).
