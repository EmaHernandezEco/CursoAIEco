# Análisis de Escenarios: Cancelación de turno por el profesional (`SCRUM-13`)

**Historia:** `SCRUM-13` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E / Integridad | Cancelación exitosa de turno futuro (`POST /api/appointments/[id]/cancel` → `200`) persiste `cancelled` tras `F5`, actualiza KPIs y libera el horario en `/<slug>` | `story.md` · Escenario 1 / Sesión UI (`Esc. 6`) + API (`C11`) / `SCRUM-28` | Ejecutado, FAIL (`SCRUM-28`: falso `200`, cita reaparece tras `F5` y slot no se libera por RLS `UPDATE`) |
| 2 | Funcional | Descartar diálogo de confirmación `confirm` (`dismiss`) al pulsar `"Cancelar"` preserva la cita sin enviar petición HTTP | `story.md` · Escenario 2 / Sesión UI (`Esc. 5`) | Ejecutado, PASS |
| 3 | Seguridad / API | `POST /api/appointments/[id]/cancel` sin sesión responde `401 Unauthorized` | Sesión API (`A8`) | Ejecutado, PASS |
| 4 | Regla de negocio / API | Intento de cancelar un turno en el pasado (`2025-12-18`) debe rechazarse con `400` sin devolver éxito falso | `story.md` · Escenario 4 / Sesión UI (`Esc. 6`) / `SCRUM-28` | Ejecutado, FAIL (`SCRUM-28`: devolvió `200 {"success":true}`) |
| 5 | API / Contrato | `POST /api/appointments/[UUID inexistente]/cancel` (autenticado) debe devolver `404 Not Found` en lugar de `200 {"success":true}` | `story.md` · Escenario 5 / Sesión API (`C10`) / `SCRUM-42` | Ejecutado, FAIL (`SCRUM-42`: falso `200 {"success":true}`) |
| 6 | Integración / Correo | Envío y entrega real del correo de aviso de cancelación al cliente final | `story.md` · Escenario 1 / `SCRUM-43` | Ejecutado, FAIL (`SCRUM-43`: 0 correos recibidos en Mailinator el 24/12) |
| 7 | Caso borde | Turno cancelado dentro de un rango con bloqueo activo en `time_blocks` mantiene el horario oculto en `/<slug>` | `story.md` · Escenario 3 *(observado 24/12, pero afectado por `SCRUM-28` — revalidar tras corregir persistencia)* | No ejecutado *(en Fase 6 tras corregir `SCRUM-28`)* |
| 8 | Seguridad / RLS | Intento de cancelar vía `POST /api/appointments/[id]/cancel` un turno perteneciente a otro profesional debe devolverse rechazado (`403`/`404`) | `story.md` · Escenario 5 / Sesión API (`N3`) | No ejecutado |
| 9 | DB / Seguridad | Auditoría SQL de estado de citas (`Q1`) y política RLS `UPDATE` sobre `public.appointments` (`Q2`) | Sesión DB (`Q1`, `Q2`) | No ejecutado |

## Huecos de Cobertura

* **Re-validación completa del Escenario 1 y Escenario 3 una vez corregido `SCRUM-28`:** hoy ninguna cancelación privada persiste realmente en BD, por lo que la liberación real del slot y el respeto de bloqueos solo podrán validarse al arreglar la política RLS `UPDATE`.
* **Cancelación sobre turno ya `cancelled` (idempotencia/estado):** no se pudo verificar de forma real mientras el estado siga bloqueado en `confirmed`.
* **Aislamiento RLS multi-profesional (`N3`) y auditoría SQL (`Q1`, `Q2`):** pendientes de entorno aislado y rol de lectura en Supabase.

## Descartados

* Ninguno *(cada escenario de `SCRUM-13` corresponde a persistencia crítica, seguridad o correo).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | Escenarios 1 y 4 (cancelación no persiste tras `F5`, KPIs desincronizados y falso `200` en turno pasado) | `SCRUM-28` | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-13` | Escenario 2 (descartar diálogo `confirm` mantiene turno intacto) | — | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-13` | Escenario 3 (`401` sin sesión en `POST /api/appointments/[id]/cancel`) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-13` | Escenario 5 (`200` falso con UUID inexistente `C10`) | `SCRUM-42` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-13` | Escenario 6 (entrega de correo de aviso al cliente) | `SCRUM-43` | `.context/testing/exploratory/bugs/bug-2026-12-26-correos-transaccionales-no-entregados.md` |
| `SCRUM-13` | Escenarios 7–9 (bloqueo activo, IDOR multi-profesional, SQL `Q1`/`Q2`) | `SCRUM-28` | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Prueba E2E de cancelación real con notificación por correo:** bloqueada por `SCRUM-28` (persistencia RLS) y `SCRUM-43` (correos transaccionales).
* **Aislamiento multi-profesional (`N3`) y auditoría SQL (`Q1`, `Q2`):** requieren entorno aislado y acceso de solo lectura a Supabase.
