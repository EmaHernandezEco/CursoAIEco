# Análisis de Escenarios: Cancelación pública por enlace del correo (`SCRUM-17`)

**Historia:** `SCRUM-17` (Epic `SCRUM-8`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`
* `.context/testing/inspections/inspeccion-SCRUM-17.md` *(evidencia de exploración en vivo 23/12/2026)*

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Seguridad / API | `POST /api/public/appointments/[id]/cancel` debe exigir token firmado/autorización y rechazar solicitudes solo con UUID (`service_role` IDOR) | `story.md` · Escenario 4 / Sesión API (`C13`) / `SCRUM-38` | Ejecutado, FAIL (`SCRUM-38`: `200` sin sesión ni token, canceló en BD) |
| 2 | Regla de negocio / API | `POST /api/public/appointments/[id]/cancel` sobre turno ya pasado (`2025-12-18`) debe rechazarse (`400`) sin modificar estado | `story.md` · Escenario 2 / Sesión API (`C12`) / `SCRUM-38` | Ejecutado, FAIL (`SCRUM-38`: devolvió `200 {"success":true}`) |
| 3 | API / Contrato | `POST /api/public/appointments/[UUID inexistente]/cancel` responde `404 {"error":"Cita no encontrada"}` sin error `500` | `story.md` · Escenario 3 / Sesión API (`B9`) | Ejecutado, PASS |
| 4 | Integración / Correo | Recepción del correo de confirmación con enlace público de cancelación tras reservar (`POST /api/public/appointments` → `201`) | `story.md` · Escenario 1 / `SCRUM-43` | Ejecutado, FAIL (`SCRUM-43`: ningún correo recibido en Mailinator tras >18 min) |
| 5 | E2E | Cancelación pública en dos pasos desde el enlace del correo sin sesión (`GET` muestra detalle + `POST` confirma), liberación del horario y aviso al profesional | `story.md` · Escenario 1 | Nunca se probó *(bloqueado por `SCRUM-43`)* |
| 6 | Caso borde | Reapertura del enlace de un turno ya en estado `cancelled` informa el estado sin enviar correos duplicados | `story.md` · Escenario 3 | Nunca se probó *(bloqueado por `SCRUM-43`)* |
| 7 | Seguridad / UX | Protección contra cancelación accidental por previsualizadores de correo (`GET` no debe cancelar sin confirmación explícita) | `inspeccion-SCRUM-17.md` · Defecto 3 | Nunca se probó *(bloqueado por `SCRUM-43`)* |
| 8 | DB / Persistencia | Verificación SQL del cambio de `appointments.status` a `cancelled` tras cancelación pública | Sesión DB (`Q1`) | No ejecutado |

## Huecos de Cobertura

* **Flujo E2E completo desde el correo (`story.md` · Escenario 1):** **bloqueado** en Producción por `SCRUM-43` (ausencia de entrega de correos transaccionales a Mailinator); se desconoce incluso la ruta frontend exacta del enlace de cancelación.
* **Reapertura de enlace ya cancelado (`story.md` · Escenario 3) y protección `GET` vs `POST`:** no se pudieron probar en UI sin recibir el correo real.
* **Ventana mínima de cancelación (`TBD`):** pendiente de definición por Product Owner (hoy sin restricción conocida).
* **Validación SQL directa (`Q1`):** pendiente de acceso de solo lectura a Supabase.

## Descartados

* Ninguno *(todos los casos observados en `SCRUM-17` son de criticidad alta/crítica o bloqueadores de seguridad/integración).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | Escenarios 1 y 2 (`C12`, `C13` — cancelación pública sin token y en cita pasada) | `SCRUM-38` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-17` | Escenario 3 (`B9` — `404` con UUID inexistente) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-17` | Escenario 4 (entrega de correo con enlace de cancelación) | `SCRUM-43` | `.context/testing/inspections/inspeccion-SCRUM-17.md` |
| `SCRUM-17` | Escenarios 5–8 (E2E desde correo, reapertura, `GET` vs `POST`, SQL `Q1`) | `SCRUM-43` *(bloqueador)* | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Todo el recorrido UI del enlace de cancelación pública (`SCRUM-17` sigue `Sin verificar`):** requiere resolver primero la entrega real de correos transaccionales en Producción (`SCRUM-43`) o contar con entorno aislado con buzón de prueba (p. ej. Mailpit/Resend verificado).
* **Auditoría SQL (`Q1`):** requiere rol de solo lectura en Supabase.
