# Análisis de Escenarios: Creación de reserva sin cuenta (`SCRUM-15`)

**Historia:** `SCRUM-15` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Reserva exitosa sin cuenta (`POST /api/public/appointments` → `201`), reutilización de `client_id` existente y confirmación en `/booking/success` | `story.md` · Escenario 1 y 2 / Sesión UI (`Esc. 4`) | Ejecutado, PASS *(sin entrega de correo — ver `SCRUM-43`)* |
| 2 | Validación / API | Rechazo `400` de nombre con solo espacios en blanco (`"     "`), payload vacío `{}` y correo con formato inválido (`"no-es-email"`) | `story.md` · Escenario 3 / Sesión UI (`Esc. 3`) + API (`B6`, `B7`) | Ejecutado, PASS |
| 3 | Resiliencia UI | Doble clic rápido (*Super User*) en `"Confirmar Reserva"` envía exactamente `1` petición `POST /api/public/appointments` sin duplicar turno | Sesión UI (`Esc. 4`) | Ejecutado, PASS |
| 4 | Regla de negocio / Integridad | `POST /api/public/appointments` con fecha/horario pasado (`2025-12-18 09:00`) debe rechazarse con `400` (`RN-03`) | `story.md` · Escenario 4 / Sesión UI (`Esc. 1`) / `SCRUM-29` | Ejecutado, FAIL (`SCRUM-29`: devolvió `201 Created`, `status: "confirmed"`) |
| 5 | Seguridad / API | Intento de *mass assignment* inyectando `status: "cancelled"` en `POST /api/public/appointments` (y validación sobre slot ocupado) | Sesión API (`B8`) | Ejecutado, PASS *(rechazó `409 SLOT_OCCUPIED` sin alterar estado)* |
| 6 | Integración / Correo | Envío y recepción de correos de confirmación al cliente y aviso al profesional tras crear reserva (`201`) | `story.md` · Escenario 1 / `SCRUM-43` | Ejecutado, FAIL (`SCRUM-43`: 0 correos recibidos en Mailinator) |
| 7 | Validación | Límites máximos de longitud (`maxLength`) en `"Nombre Completo"` y `"Correo Electrónico"` (`> 250` chars) y sanitización XSS | `story.md` · Escenario 3 / Sesión UI (`Sin cobertura`) | No ejecutado *(evitado en Producción para no corromper `clients.name` global)* |
| 8 | Regla de negocio | Reserva con correo existente ingresando un nombre distinto (reserva para terceros `#40` vs. sobrescritura global de `clients.name`) | `story.md` · Preguntas abiertas | Nunca se probó |
| 9 | Seguridad / Rendimiento | Rate limiting ante ráfagas sobre `POST /api/public/appointments` | Sesión UI (`Esc. 6`) / Sesión API (`N2`) | No ejecutado |
| 10 | DB / Integridad | Verificación SQL de constraints en `public.appointments` (ausencia de fecha futura `RN-03` y de solapamiento `Q6`) | Sesión DB (`Q1`, `Q6`) | No ejecutado |

## Huecos de Cobertura

* **Límite de longitud en `"Nombre Completo"` y `"Correo Electrónico"` (`maxLength: -1`):** no se enviaron cadenas >250 caracteres en Producción para no alterar globalmente `clients.name`.
* **Reserva para terceros (`#40`) / correo existente con nombre diferente:** nunca ejecutado ni definido por Producto.
* **Rate limiting (`Esc. 6`, `N2`):** prohibido en Producción sin entorno aislado.
* **Auditoría SQL (`Q1`, `Q6`):** pendiente de rol de solo lectura en Supabase.

## Descartados

* **Navegación *Back Button* desde `/booking/success` (`Esc. 4`):** verificada como PASS volviendo a `/<slug>` limpio sin reenvío del formulario; queda cubierta dentro del flujo E2E sin requerir caso separado.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | Escenarios 1–3 (reserva exitosa, solo espacios `400`, doble clic *Super User*) | — | `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md` |
| `SCRUM-15` | Escenario 4 (reserva confirmada `201` en fecha pasada `2025-12-18` — `RN-03`) | `SCRUM-29` | `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md` |
| `SCRUM-15` | Escenario 5 (mass assignment `status: "cancelled"` en slot ocupado `B8`) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-15` | Escenario 6 (entrega de correos de confirmación/aviso tras `201`) | `SCRUM-43` | `.context/testing/exploratory/bugs/bug-2026-12-26-correos-transaccionales-no-entregados.md` |
| `SCRUM-15` | Escenarios 7–10 (`maxLength`, terceros `#40`, rate limit, SQL `Q1`/`Q6`) | — | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Pruebas de `maxLength`, reserva para terceros (`#40`) y rate limiting:** requieren entorno aislado (UAT/staging) con limpieza de base de datos.
* **Entrega real de correos tras reservar:** bloqueada por `SCRUM-43`.
* **Auditoría SQL (`Q1`, `Q6`):** requiere rol de solo lectura en Supabase.
