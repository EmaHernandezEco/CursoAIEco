# Análisis de Escenarios: Bloqueo de horarios y días (`SCRUM-11`)

**Historia:** `SCRUM-11` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Alta de bloqueo puntual válido con motivo opcional y ocultación de slots en `/<slug>` | `story.md` · Escenario 1 / Sesión UI (`Esc. 6`) + API (`C3`) | Ejecutado, PASS *(POST devuelve `200` en vez de `201`)* |
| 2 | E2E | Eliminación de bloqueo (confirmando diálogo) y reactivación de horarios en `/<slug>` | `story.md` · Escenario 2 / Sesión UI (`Esc. 7`) | Ejecutado, PASS |
| 3 | Funcional | Cancelar diálogo `confirm` al eliminar bloqueo preserva el registro (`0` llamadas HTTP) | Sesión UI (`Esc. 7`) | Ejecutado, PASS |
| 4 | Funcional | Rechazo en UI de campos vacíos, rango igual (`inicio == fin`) y rango invertido (`fin < inicio`) | `story.md` · Escenario 3 / Sesión UI (`Esc. 1–3`) | Ejecutado, PASS |
| 5 | Seguridad / API | Rechazo `401 Unauthorized` en `GET`, `POST` y `DELETE /api/availability/blocks` sin sesión | Sesión API (`A3`, `A4`, `A5`) | Ejecutado, PASS |
| 6 | API / Manejo de errores | `POST /api/availability/blocks` directo con rango invertido o igual (`start_time >= end_time`) debe devolver `400` sin filtrar constraint de PostgreSQL | Sesión API (`C5`, `C6`) / `SCRUM-40` | Ejecutado, FAIL (`SCRUM-40`: `500` con fuga de `time_blocks`/`start_before_end`) |
| 7 | Regla de negocio | Bloqueo sobre rango con turno `confirmed` debe gestionar explícitamente el conflicto (`#52`, `#58`) | `story.md` · Escenario 4 / Sesión UI (`Esc. 8`) / `SCRUM-26` | Ejecutado, FAIL (`SCRUM-26`: se guarda sin aviso) |
| 8 | Validación / Layout | Límite de longitud y envoltura de texto en `Motivo (Opcional)` + sanitización XSS (260 chars continuos) | Sesión UI (`Esc. 5`) / `SCRUM-25` | Ejecutado, FAIL (`SCRUM-25`: desborde severo de layout; XSS sí escapado) |
| 9 | Validación | Rechazo o advertencia al crear bloqueos en fechas completamente pasadas (`min` en UI y validación API) | Sesión UI (`Esc. 4`) / `SCRUM-24` | Ejecutado, FAIL (`SCRUM-24`: acepta `10/01/2025` con `200`) |
| 10 | API / Contrato | `DELETE /api/availability/blocks?id=<UUID inexistente>` debe devolver `404 Not Found` | Sesión API (`C7`) / `SCRUM-42` | Ejecutado, FAIL (`SCRUM-42`: falso `200 {"success":true}`) |
| 11 | Resiliencia UI | Doble clic rápido (*Super User*) en `"Crear Bloqueo"` genera una sola petición sin duplicados | Sesión UI (`Esc. 6`) | Ejecutado, PASS |
| 12 | Accesibilidad / UI | Nombre accesible (`aria-label`) en botón eliminar bloqueo y `href` válido en navegación activa | Sesión UI (`D4`) / `SCRUM-27` | Ejecutado, FAIL (`SCRUM-27`) |
| 13 | Integridad / Concurrencia | Concurrencia y bloqueos solapados entre sí | Sesión UI (`Esc. 9`) | No ejecutado |
| 14 | Resiliencia | Manejo de error HTTP `500` / caída de red en `POST` y `DELETE /api/availability/blocks` | Sesión UI (`Esc. 10`) | No ejecutado |
| 15 | Seguridad / RLS | Aislamiento multi-profesional: impedir lectura/borrado de bloqueos de otro profesional | Sesión API (`N3`) | No ejecutado |
| 16 | DB / Persistencia | Verificación SQL de ausencia de bloqueos residuales borrados y constraint `start_before_end` en `public.time_blocks` | Sesión DB (`Q5`, `Q6`) | No ejecutado |

## Huecos de Cobertura

* **Bloqueos de días completos (rango multi-día):** `story.md` menciona bloquear «días completos» (p. ej. vacaciones de 2 semanas como `#52`), pero en Fase 6 solo se ejecutaron rangos puntuales dentro de un mismo día; falta probar el comportamiento de múltiples días consecutivos en `/<slug>`.
* **Bloqueos solapados entre sí y concurrencia (`Esc. 9`):** nunca ejecutado por restricciones de Producción.
* **Manejo de error `500` o corte de red (`Esc. 10`):** nunca ejecutado en entorno aislado.
* **Aislamiento RLS multi-profesional (`N3`) y auditoría SQL (`Q5`, `Q6`):** pendientes de entorno aislado y acceso de lectura a Supabase.
* **Viewports móviles reales:** todas las sesiones UI se corrieron en viewport de escritorio.

## Descartados

* **Heurística aislada *Back Button* (`/dashboard` → Atrás en `Esc. 7`):** verificada como PASS sin anomalías ni estado corrupto; se cubre implícitamente en el flujo E2E sin requerir un caso de regresión dedicado.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenarios 1–3, 11 (flujo principal, validaciones cliente y doble clic) | — | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md` |
| `SCRUM-11` | Escenario 5 (seguridad `401` sin sesión en `/api/availability/blocks`) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-11` | Escenario 6 (`POST` directo rango invertido/igual → `500` con fuga PostgreSQL) | `SCRUM-40` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-11` | Escenario 7 (bloqueo sobre turno confirmado `#52`, `#58`) | `SCRUM-26` | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md` |
| `SCRUM-11` | Escenario 8 (*Goldilocks* 260 chars y desborde layout en `Motivo`) | `SCRUM-25` | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md` |
| `SCRUM-11` | Escenario 9 (creación de bloqueo en fecha pasada `10/01/2025`) | `SCRUM-24` | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md` |
| `SCRUM-11` | Escenario 10 (`DELETE` con UUID inexistente → falso `200`) | `SCRUM-42` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-11` | Escenario 12 (accesibilidad `aria-label`, `href=""`, recorte date) | `SCRUM-27` | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md` |
| `SCRUM-11` | Escenarios 13–16 (concurrencia, fallos red, RLS multi-profesional, SQL `Q5`/`Q6`) | — | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Regla de negocio `#52`/`#58` y límite de `Motivo`:** requieren definición formal de Product Owner antes de cerrar criterios definitivos.
* **Concurrencia, fallos `500` controlados, RLS multi-profesional y consultas SQL (`Q5`/`Q6`):** requieren entorno aislado (UAT/staging) con datos sintéticos y rol de solo lectura en Supabase.
* **Compatibilidad móvil real:** falta matriz oficial de navegadores/dispositivos (`environments.md`).
