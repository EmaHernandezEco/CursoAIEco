# Sesión Exploratoria UI: Portal público y auto-reserva (`SCRUM-14`, `SCRUM-15`, `SCRUM-16`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/qa-curso-eco-2026-147`)
**Duración:** 40 minutos
**Modo de ejecución:** Playwright MCP
**Cuenta de prueba:** Visitante sin sesión sobre `slug` descartable `qa-curso-eco-2026-147` y cliente descartable ya existente `qa-cliente-20261223@mailinator.com` (sin incrementar el conteo de clientes)
**Misión:** Atacar validaciones de fechas extremas (`RN-03` pasado `2025-12-18` y `#63` futuro `2027-12-23`), entradas de solo espacios en formulario público, doble clic *Super User* y *Back Button* en `/booking/success`, y diagnosticar cabeceras de caché y zona horaria en `America/Mexico_City`.

> **Advertencia de entorno:** **Producción** es el único entorno activo. Se reutilizó exclusivamente el cliente descartable ya existente (`client_id: 7ba7a486-ca6a-4697-b996-969b4c3fc80c`, manteniendo `1` cliente total) y no se ejecutaron pruebas de concurrencia masiva ni ráfagas de rate limiting.

## Escenarios Probados

| # | Escenario | Resultado | Evidencia |
| :--- | :--- | :--- | :--- |
| 1 | Intento de reservar un horario en una fecha pasada (`2025-12-18 09:00` — `RN-03`, `SCRUM-14`/`SCRUM-15`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-reserva-fecha-pasada-fail.png` |
| 2 | Botón `"Compartir perfil"` + consulta de fecha a 1 año vista (`2027-12-23` — `#63`, `SCRUM-14`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-futuro-2027-compartir-fail.png` |
| 3 | Validación de `"Nombre Completo"` con solo espacios en blanco (`"     "`) en `2026-12-31 15:00` (`SCRUM-15`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-nombre-solo-espacios-pass.png` |
| 4 | *Super User* (doble clic rápido en `"Confirmar Reserva"`) en `2026-12-31 16:00` + *Back Button* desde `/booking/success` (`SCRUM-15`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-super-user-doble-clic-pass.png`, `...-back-button-desde-success-pass.png` |
| 5 | Consulta en `America/Mexico_City` (`UTC-6`) inmediatamente tras reservar `2026-12-31 16:00` (`19:00Z`) + inspección de cabeceras de caché (`SCRUM-16`, `#35`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-zona-horaria-mexico-cache-fail.png` |
| 6 | Concurrencia estrictamente simultánea (`Promise.all` / k6) y rate limiting sobre `POST /api/public/appointments` (`SCRUM-15`, `SCRUM-16`) | No ejecutado | — *(prohibido en Producción sin entorno aislado)* |

## Defectos Encontrados

* **SCRUM-29 / BUG-PP-1 (Crítica — Integridad / `RN-03`, `SCRUM-14` y `SCRUM-15`):** Tanto `GET /api/public/availability` como `POST /api/public/appointments` **permiten consultar y confirmar reservas en fechas pasadas**. Al ingresar `2025-12-18 09:00`, el backend respondió HTTP `201 Created` (`id: bc2cccca-830a-4015-acc1-519d5ae3c17b`, `status: "confirmed"`) y redirigió a `/booking/success` confirmando una cita de hace más de un año.
* **SCRUM-30 / BUG-PP-2 (Crítica — Zona horaria / Disponibilidad obsoleta, `SCRUM-16` / `#35`):** Instantes después de confirmar la reserva `2026-12-31 16:00` (`19:00Z`, `id: ac4963ac-7560-489f-a008-19f603709c24`), un contexto limpio en `America/Mexico_City` (`UTC-6`) consultó `GET /api/public/availability?...&date=2026-12-31` recibiendo `x-vercel-cache: MISS` (`age: 0`) pero **siguió mostrando el slot `16:00` ya ocupado como disponible** (los 8 slots `09:00`–`16:00`), además de mostrar etiquetas fijas en `UTC-3` sin ninguna leyenda de zona horaria.
* **SCRUM-35 / BUG-PP-3 (Media — Regla de negocio / UX, `SCRUM-14` / `#63`):** El selector de fecha tiene `max=""`, permitiendo consultar y reservar a un año vista (`2027-12-23`, 8 slots); además pulsar `"Compartir perfil"` no produjo feedback visual observable en escritorio.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14`, `SCRUM-15` | Escenario 1: Reserva confirmada (`201`) en fecha pasada `2025-12-18 09:00` (`RN-03`) | `SCRUM-29` (`bug-2026-12-26-reservas-publicas-fecha-pasada.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-reserva-fecha-pasada-fail.png` |
| `SCRUM-14` | Escenario 2: Fecha futura `2027-12-23` (`#63`) + clic en `"Compartir perfil"` | `SCRUM-35` (`bug-2026-12-26-portal-publico-horizonte-maximo-compartir.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-futuro-2027-compartir-fail.png` |
| `SCRUM-15` | Escenario 3: Rechazo `400` de nombre con solo espacios (`"     "`) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-nombre-solo-espacios-pass.png` |
| `SCRUM-15` | Escenario 4: *Super User* doble clic en `"Confirmar Reserva"` + *Back Button* desde `/booking/success` | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-super-user-doble-clic-pass.png` |
| `SCRUM-16` | Escenario 5: `America/Mexico_City` mostrando etiquetas `UTC-3` sin leyenda y slot `16:00` ocupado aún visible con `x-vercel-cache: MISS` | `SCRUM-30` (`bug-2026-12-26-disponibilidad-publica-zona-horaria-slot-ocupado.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-zona-horaria-mexico-cache-fail.png` |

## Sin cobertura

* **Escenario 6 (Concurrencia simultánea y rate limiting):** No ejecutado en Producción por falta de entorno aislado y restauración.
* **Límite de longitud en `"Nombre Completo"` y `"Correo Electrónico"` (`maxLength: -1`):** Queda pendiente probar payloads de >250 caracteres en entorno aislado para no contaminar `clients.name` global en Producción.
* **Datos personales:** No se usaron datos reales; toda la sesión operó sobre `qa-cliente-20261223@mailinator.com` y `qa-curso-eco-2026-147`.

## Transferencia UI -> API/DB

### Acciones Disparadoras
* Fecha pasada `2025-12-18 09:00` → `GET /api/public/availability?...&date=2025-12-18` (`200`) + `POST /api/public/appointments` (`201`, `id: bc2cccca-830a-4015-acc1-519d5ae3c17b`).
* Nombre solo espacios (`"     "`) → `POST /api/public/appointments` devuelve `400` (`{"error":"Completa todos los campos obligatorios."}`).
* Doble clic en `"Confirmar Reserva"` (`2026-12-31 16:00`) → botón bloquea segundo clic; 1 único `POST /api/public/appointments` (`201`, `id: ac4963ac-7560-489f-a008-19f603709c24`, `start_time: 2026-12-31T19:00:00+00:00`).
* Consulta inmediata desde `America/Mexico_City` → `GET /api/public/availability?...&date=2026-12-31` (`200`, `cache-control: public, max-age=0, must-revalidate`, `x-vercel-cache: MISS`, `age: 0`) devolvió los 8 slots incluyendo el `16:00` recién reservado.

### Datos de Prueba Utilizados
* `email`: `qa-cliente-20261223@mailinator.com` (`client_id: 7ba7a486-ca6a-4697-b996-969b4c3fc80c`)
* `professional_id`: `b309e773-b0d9-439a-96c2-c6aff2346da7` (`slug: qa-curso-eco-2026-147`)
* `appointment_ids`: `bc2cccca-830a-4015-acc1-519d5ae3c17b` (`2025-12-18T12:00:00Z`), `ac4963ac-7560-489f-a008-19f603709c24` (`2026-12-31T19:00:00Z`)

### Trazas Observadas
* `x-vercel-id` (`POST` fecha pasada): `gru1::iad1::js642-1798331201863-8aae45bb446c`
* `x-vercel-id` (`POST` nombre solo espacios `400`): `gru1::iad1::t92gb-1798331211377-f1ddb85684df`
* `x-vercel-id` (`POST` reserva `2026-12-31 16:00`): `gru1::iad1::2bzvb-1798331218276-e1ffc438cc57`
* `x-vercel-id` (`GET` disponibilidad desde México): `gru1::iad1::4rp2z-1798331223834-4e0ef6acc8f1`
* `correlationId`: no emitido.
