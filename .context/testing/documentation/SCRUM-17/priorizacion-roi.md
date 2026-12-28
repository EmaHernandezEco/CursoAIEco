# Priorización de Pruebas: Cancelación pública por enlace del correo (`SCRUM-17`)

**Historia:** `SCRUM-17` (Epic `SCRUM-8`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-cancelacion-publica-y-notificaciones-por-correo.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | `POST /api/public/appointments/[id]/cancel` exige token firmado/autorización y rechaza cancelaciones solo con UUID (`SCRUM-38`) | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Mitiga R3 (Nivel 15 Alto — IDOR crítico con `service_role`, `SCRUM-38`); ejecución instantánea vía API. |
| 2 | `POST /api/public/appointments/[id]/cancel` sobre turno ya pasado (`2025-12-18`) debe rechazarse con `400` (`SCRUM-38`) | 0.9 | 0.9 | 1.0 | 2.8 | AUTOMATIZAR | Mitiga R3/R5 (`SCRUM-38`); prueba API determinista de regla de negocio. |
| 3 | `POST /api/public/appointments/[UUID inexistente]/cancel` responde `404 {"error":"Cita no encontrada"}` sin error `500` | 0.9 | 0.7 | 1.0 | 2.6 | AUTOMATIZAR | Mitiga R4 (Nivel 15 Alto — contrato controlado) y trivial de automatizar en Newman/API. |
| 4 | Recepción del correo de confirmación con enlace público de cancelación tras reservar (`SCRUM-43`) | 1.0 | 1.0 | 0.5 | 2.5 | MANUAL | Mitiga R1 y R2 (Nivel 25 Crítico / 16 Alto — `SCRUM-43`); mantener en regresión manual hasta disponer de sandbox SMTP/Mailpit automatizable. |
| 5 | Cancelación pública E2E en dos pasos desde el enlace del correo (`GET` detalle + `POST` confirma), liberación de slot y aviso al profesional | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado en Producción por `SCRUM-43`). Mitiga R1/R4. |
| 6 | Reapertura del enlace de un turno ya `cancelled` informa el estado sin enviar correos duplicados | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado por `SCRUM-43`). Mitiga R4/R5. |
| 7 | Protección contra cancelación accidental por previsualizadores de correo (`GET` sin efecto colateral) | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado por `SCRUM-43`). Mitiga R3. |
| 8 | Auditoría SQL del estado `cancelled` tras cancelación pública (`Q1`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R1/R3. |

## Resumen
* **Candidatos a automatización:** 3
* **Regresión manual:** 1
* **Probar antes de decidir:** 4
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-17` | Escenarios 4, 5, 8 | `R1` (`test-plan-cancelacion-publica-y-notificaciones-por-correo.md`) | `analisis-escenarios.md` |
| `SCRUM-17` | Escenario 4 | `R2` (`test-plan-cancelacion-publica-y-notificaciones-por-correo.md`) | `analisis-escenarios.md` |
| `SCRUM-17` | Escenarios 1, 2, 7, 8 | `R3` (`test-plan-cancelacion-publica-y-notificaciones-por-correo.md`) | `analisis-escenarios.md` |
| `SCRUM-17` | Escenarios 3, 5, 6 | `R4` (`test-plan-cancelacion-publica-y-notificaciones-por-correo.md`) | `analisis-escenarios.md` |
| `SCRUM-17` | Escenarios 2, 6 | `R5` (`test-plan-cancelacion-publica-y-notificaciones-por-correo.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 5, 6, 7 y 8 quedan en **Probar antes de decidir** hasta resolver `SCRUM-43` (correos transaccionales en Producción) y contar con acceso de lectura a Supabase.
