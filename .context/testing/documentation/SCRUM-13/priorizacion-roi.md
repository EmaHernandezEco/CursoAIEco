# Priorización de Pruebas: Cancelación de turno por el profesional (`SCRUM-13`)

**Historia:** `SCRUM-13` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Cancelación exitosa de turno futuro persiste `cancelled` tras `F5`, actualiza KPIs y libera slot en `/<slug>` (`SCRUM-28`) | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Flujo core roto en Producción (`SCRUM-28`), mitiga R3 (Nivel 20 Crítico) y alta repetibilidad en Playwright. |
| 2 | Descartar diálogo `confirm` (`dismiss`) al pulsar `"Cancelar"` preserva la cita (`0` HTTP) | 0.6 | 0.5 | 0.9 | 2.0 | MANUAL | Resguardo UX contra cancelación accidental; regresión manual (mitiga R3 de forma secundaria). |
| 3 | `POST /api/appointments/[id]/cancel` sin sesión responde `401 Unauthorized` | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Mitiga R5 (seguridad API) y ejecución inmediata vía Newman/API. |
| 4 | Rechazo `400` al intentar cancelar un turno en el pasado (`2025-12-18` — `SCRUM-28`) | 0.9 | 0.9 | 1.0 | 2.8 | AUTOMATIZAR | Regla de negocio y regresión de `SCRUM-28`, mitiga R3/R4 y trivial de automatizar en API. |
| 5 | `POST /api/appointments/[UUID inexistente]/cancel` autenticado debe devolver `404` (`SCRUM-42`) | 0.8 | 0.6 | 1.0 | 2.4 | MANUAL | Mitiga R4 (`SCRUM-42`, contrato HTTP); incluir en regresión manual/API secundaria. |
| 6 | Envío y entrega real del correo de aviso de cancelación al cliente final (`SCRUM-43`) | 1.0 | 1.0 | 0.5 | 2.5 | MANUAL | Mitiga R2 (Nivel 25 Crítico — `SCRUM-43`); complejidad de automatizar alta sin sandbox SMTP/Mailpit, mantener en regresión manual hasta disponer de buzón de prueba automatizable. |
| 7 | Turno cancelado dentro de rango con bloqueo activo mantiene horario oculto en `/<slug>` | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado con persistencia real (requiere corregir `SCRUM-28` primero). Mitiga R1. |
| 8 | Intento de cancelar turno perteneciente a otro profesional (`403`/`404` RLS — `N3`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (requiere segunda cuenta en entorno aislado). Mitiga R5. |
| 9 | Auditoría SQL de estado de citas y política RLS `UPDATE` en `public.appointments` (`Q1`, `Q2`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R3/R5. |

## Resumen
* **Candidatos a automatización:** 3
* **Regresión manual:** 3
* **Probar antes de decidir:** 3
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-13` | Escenario 7 | `R1` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-13` | Escenario 6 | `R2` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-13` | Escenarios 1, 2, 4, 9 | `R3` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-13` | Escenario 5 | `R4` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-13` | Escenarios 3, 8, 9 | `R5` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 7, 8 y 9 quedan en **Probar antes de decidir** hasta corregir `SCRUM-28` y habilitar entorno aislado con acceso de lectura a Supabase.
