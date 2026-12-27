# Evidencia de Respuestas HTTP — Testing Exploratorio API (`Cita.ai`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Modo de ejecución:** Playwright `APIRequestContext` (contexto anónimo sin cookies y contexto autenticado con cuenta descartable de `.env`, sin exposición de credenciales ni cookies)

> **Seguridad:** No se registran valores de cookies, tokens, contraseñas ni PII real. Todas las pruebas operaron exclusivamente sobre la cuenta descartable `qa-eco-20261223@mailinator.com` (`professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`) y el cliente descartable `qa-cliente-20261223@mailinator.com`.

## 1. Grupo A — Seguridad sin sesión (`0` cookies)

| Caso | Método y Ruta | Status | Latencia | `x-vercel-id` | Body observado |
| :--- | :--- | :---: | :---: | :--- | :--- |
| A1 | `GET /api/appointments` | `401` | 1100 ms | `gru1::iad1::9xxnd-1798332525799-2d3cf88e523f` | `{"error":"Unauthorized"}` |
| A2 | `GET /api/clients` | `401` | 220 ms | `gru1::iad1::59xhn-1798332526711-633b51e8fbb5` | `{"error":"Unauthorized"}` |
| A3 | `GET /api/availability/blocks` | `401` | 210 ms | `gru1::iad1::c2749-1798332526924-b7e99b276788` | `{"error":"Unauthorized"}` |
| A4 | `POST /api/availability/blocks` | `401` | 200 ms | `gru1::iad1::c2749-1798332527134-d793c0288ee2` | `{"error":"Unauthorized"}` |
| A5 | `DELETE /api/availability/blocks?id=00000000-...` | `401` | 204 ms | `gru1::iad1::n5cqg-1798332527336-06894a535888` | `{"error":"Unauthorized"}` |
| A6 | `POST /api/availability/rules` | `401` | 196 ms | `gru1::iad1::9xxnd-1798332527542-d1f536f6496c` | `{"error":"Unauthorized"}` |
| A7 | `PUT /api/professionals/settings` | `401` | 239 ms | `gru1::iad1::z6nmz-1798332527737-0f94b4860feb` | `{"error":"Unauthorized"}` |
| A8 | `POST /api/appointments/ac4963ac-.../cancel` | `401` | 206 ms | `gru1::iad1::x6lb5-1798332527977-8ff7bb1328fa` | `{"error":"Unauthorized"}` |

## 2. Grupo B — Endpoints públicos (sin sesión)

| Caso | Método y Ruta | Status | Latencia | `x-vercel-id` | Cabeceras caché / Body observado |
| :--- | :--- | :---: | :---: | :--- | :--- |
| B1 | `GET /api/public/availability?professionalId=b309...&date=2026-12-31` | `200` | 1171 ms | `gru1::iad1::z6nmz-1798332528185-33dc65a553c9` | `x-vercel-cache: MISS`, `age: 0`. Devolvió **8 slots (`09:00`–`16:00`) incluyendo `19:00Z` (`16:00`) que estaba `confirmed`** (confirmado en `B8` `409` y `C1` `status: "confirmed"`). |
| B2 | `GET /api/public/availability?professionalId=b309...&date=2025-12-18` | `200` | 492 ms | `gru1::iad1::t7gtf-1798332529355-cb85a1a9c2b9` | `x-vercel-cache: MISS`. Devolvió **8 slots (`09:00`–`16:00`) en una fecha pasada (`RN-03`)** incluyendo `12:00Z` (`09:00`) que también estaba `confirmed`. |
| B3 | `GET /api/public/availability` (sin parámetros) | `400` | 189 ms | `gru1::iad1::t7gtf-1798332529850-195711322c11` | `{"error":"Missing parameters"}` *(en inglés)* |
| B4 | `GET /api/public/availability?professionalId=invalid-id&date=2026-12-31` | `200` | 591 ms | `gru1::iad1::t7gtf-1798332530039-8540addd2af5` | `[]` *(acepta UUID inválido con `200` en vez de `400`)* |
| B5 | `GET /api/public/availability?professionalId=b309...&date=9999-99-99` | `500` | 193 ms | `gru1::iad1::kmjl7-1798332530630-3efdc3932f00` | Body vacío `""`, `content-type: null` *(error no manejado)* |
| B6 | `POST /api/public/appointments` (`{}`) | `400` | 213 ms | `gru1::iad1::x6lb5-1798332530826-997d3164ade5` | `{"error":"Completa todos los campos obligatorios."}` |
| B7 | `POST /api/public/appointments` (`clientName: "     "`, `clientEmail: "no-es-email"`) | `400` | 197 ms | `gru1::iad1::9xxnd-1798332531039-59a10985eb66` | `{"error":"Completa todos los campos obligatorios."}` |
| B8 | `POST /api/public/appointments` (slot ocupado `2026-12-31T19:00:00.000Z` + `status: "cancelled"`) | `409` | 542 ms | `gru1::iad1::9xxnd-1798332531238-2342518bd5c7` | `{"error":"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro.","code":"SLOT_OCCUPIED"}` |
| B9 | `POST /api/public/appointments/00000000-.../cancel` | `404` | 257 ms | `gru1::iad1::kmjl7-1798332531782-16ed41e2ec59` | `{"error":"Cita no encontrada"}` |

## 3. Grupo C — Endpoints privados autenticados y cancelación pública sobre citas descartables

| Caso | Método y Ruta | Status | Latencia | `x-vercel-id` | Body observado |
| :--- | :--- | :---: | :---: | :--- | :--- |
| C1 | `GET /api/appointments` | `200` | 471 ms | `gru1::iad1::srmnq-1798332537748-bda69eb2fa9f` | `[{"id":"ac4963ac-7560-489f-a008-19f603709c24","start_time":"2026-12-31T19:00:00+00:00","end_time":"2026-12-31T20:00:00+00:00","status":"confirmed","clients":{"name":"QA Cliente Eco","email":"qa-cliente-20261223@mailinator.com"}}]` |
| C2 | `GET /api/clients` | `200` | 416 ms | `gru1::iad1::dqxlp-1798332538092-a6e215536892` | `[{"id":"7ba7a486-ca6a-4697-b996-969b4c3fc80c","name":"QA Cliente Eco","email":"qa-cliente-20261223@mailinator.com","created_at":"2026-12-24T03:22:52.067953+00:00"}]` |
| C3 | `GET /api/availability/blocks` | `200` | 351 ms | `gru1::iad1::dqxlp-1798332538510-6103e68cac71` | `[{"id":"94604252-b1dd-40f8-9b6b-16923148ef46",...,"reason":"Vacaciones sobre turno confirmado",...}]` |
| C4 | `GET /api/availability/rules` | `405` | 192 ms | `gru1::iad1::srmnq-1798332538860-e970899b65f1` | Body vacío `""` *(Method Not Allowed, acorde a `system-design.md`)* |
| C5 | `POST /api/availability/blocks` (rango invertido `15:00` → `12:00`) | `500` | 300 ms | `gru1::iad1::srmnq-1798332539052-57242e482c4a` | `{"error":"new row for relation \"time_blocks\" violates check constraint \"start_before_end\""}` *(fuga de detalle interno PostgreSQL)* |
| C6 | `POST /api/availability/blocks` (rango igual `14:00` → `14:00`) | `500` | 278 ms | `gru1::iad1::srmnq-1798332539356-1041b45aef4f` | `{"error":"new row for relation \"time_blocks\" violates check constraint \"start_before_end\""}` *(fuga de detalle interno PostgreSQL)* |
| C7 | `DELETE /api/availability/blocks?id=00000000-...` | `200` | 262 ms | `gru1::iad1::srmnq-1798332539636-b9932fcbc7b5` | `{"success":true}` *(falso positivo para UUID inexistente)* |
| C8 | `POST /api/availability/rules` (payload con regla invertida `15:00–12:00`, sin `professional_id` en ítems) | `500` | 510 ms | `gru1::iad1::xszl5-1798332539896-c0be1293f860` | `{"error":"new row violates row-level security policy for table \"availability_rules\""}` **y borró previamente las reglas L-V existentes sin transacción (`C11b` devolvió `[]`)!** |
| C9 | `PUT /api/professionals/settings` (`appointment_duration_minutes: -10`) | `400` | 268 ms | `gru1::iad1::xszl5-1798332540411-55bbb0d62e15` | `{"error":"Duración inválida"}` |
| C10 | `POST /api/appointments/00000000-.../cancel` (autenticado, UUID inexistente) | `200` | 274 ms | `gru1::iad1::srmnq-1798332540676-0e7e898520fe` | `{"success":true}` *(falso positivo para UUID inexistente)* |
| C11 | `POST /api/appointments/ac4963ac-.../cancel` (autenticado, cita futura) | `200` | 221 ms | `gru1::iad1::8dhdv-1798332540952-29ac154bfcbf` | `{"success":true}` *(verificado en `SCRUM-28` que no cambia `status`)* |
| C12 | `POST /api/public/appointments/bc2cccca-.../cancel` (**sin sesión ni token**, cita pasada `2025-12-18`) | `200` | 336 ms | `gru1::iad1::skk6z-1798332541644-d866fbe23552` | `{"success":true}` *(IDOR: cancela sin autorización y acepta turno pasado)* |
| C13 | `POST /api/public/appointments/ac4963ac-.../cancel` (**sin sesión ni token**, cita futura `2026-12-31`) | `200` | 313 ms | `gru1::iad1::d5558-1798332541980-a82749794a15` | `{"success":true}` *(IDOR: cancela sin autorización solo con UUID)* |

## 4. Verificación post-cancelación pública, prueba de `rules` con `professional_id` y restauración

| Caso | Operación | Status | `x-vercel-id` | Resultado observado |
| :--- | :--- | :---: | :--- | :--- |
| Post-C13 | `GET /api/appointments` (autenticado tras `C13`) | `200` | — | Devolvió `[]` vacío, confirmando que `POST /api/public/appointments/[id]/cancel` (sin sesión ni token, vía `service_role`) **sí canceló en BD** la cita `ac4963ac-...` que el endpoint privado (`SCRUM-28`) no pudo cancelar. |
| C8b | `POST /api/availability/rules` con `professional_id` y rango invertido (`Sábado 15:00–12:00`) | `200` | `gru1::iad1::x2xlv-1798332735024-a0309134490b` | `{"success":true}` — **aceptó y persistió un horario invertido sin validación backend ni check constraint.** |
| Restauración | `POST /api/availability/rules` (Lunes–Viernes `09:00–17:00` con `professional_id`) + `GET /api/public/availability?date=2026-12-31` | `200` | — | Cuenta de prueba restaurada con 5 reglas activas y `8` horarios (`09:00–16:00`) disponibles en `2026-12-31`. |
