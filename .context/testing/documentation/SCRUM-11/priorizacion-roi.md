# Priorización de Pruebas: Bloqueo de horarios y días (`SCRUM-11`)

**Historia:** `SCRUM-11` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Alta de bloqueo puntual válido con motivo opcional y ocultación de slots en `/<slug>` | 1.0 | 0.9 | 0.9 | 2.8 | AUTOMATIZAR | Flujo principal de bloqueos, mitiga R1/R4 (Nivel 25/16) y estable en Playwright. |
| 2 | Eliminación de bloqueo (confirmando diálogo) y reactivación de horarios en `/<slug>` | 1.0 | 0.8 | 0.9 | 2.7 | AUTOMATIZAR | Flujo principal de liberación de agenda, mitiga R4 (Nivel 16 Alto) y fácil de automatizar. |
| 3 | Cancelar diálogo `confirm` al eliminar bloqueo preserva el registro (`0` HTTP) | 0.6 | 0.5 | 0.9 | 2.0 | MANUAL | Caso de resguardo UX; regresión manual (mitiga R4 de forma secundaria). |
| 4 | Rechazo en UI de campos vacíos, rango igual (`inicio == fin`) y rango invertido (`fin < inicio`) | 0.8 | 0.7 | 0.9 | 2.4 | MANUAL | Mitiga R4 (Nivel 16 Alto); validación cliente complementaria al test API automatizado (#6). |
| 5 | Seguridad `401 Unauthorized` en `GET`, `POST` y `DELETE /api/availability/blocks` sin sesión | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Mitiga R5 (seguridad API/RLS) y ejecución instantánea vía Newman/API. |
| 6 | `POST /api/availability/blocks` directo con rango invertido o igual debe devolver `400` sin fuga PostgreSQL (`SCRUM-40`) | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Regresión directa de `SCRUM-40`, mitiga R4 (Nivel 16 Alto) y 100 % automatizable en API. |
| 7 | Bloqueo sobre rango con turno `confirmed` debe gestionar conflicto (`#52`, `#58` — `SCRUM-26`) | 1.0 | 1.0 | 0.8 | 2.8 | AUTOMATIZAR | Mitiga R1 (Nivel 25 Crítico — `SCRUM-26`); prioritario en cuanto Producto defina la regla final. |
| 8 | Límite de longitud y wrapping en `Motivo (Opcional)` + sanitización XSS (`SCRUM-25`) | 0.7 | 0.8 | 0.8 | 2.3 | MANUAL | Mitiga R4 (Nivel 16 Alto — `SCRUM-25`); validación visual de desborde más fiable en regresión manual + aserción API de longitud. |
| 9 | Rechazo o advertencia al crear bloqueos en fechas completamente pasadas (`SCRUM-24`) | 0.9 | 0.8 | 1.0 | 2.7 | AUTOMATIZAR | Regresión directa de `SCRUM-24`, mitiga R4 (Nivel 16 Alto) y trivial de automatizar en API/UI. |
| 10 | `DELETE /api/availability/blocks?id=<UUID inexistente>` debe devolver `404` (`SCRUM-42`) | 0.8 | 0.6 | 1.0 | 2.4 | MANUAL | Mitiga R4 (Nivel 16 Alto — contrato HTTP `SCRUM-42`); incluir en regresión manual/API secundaria. |
| 11 | Doble clic rápido (*Super User*) en `"Crear Bloqueo"` genera una sola petición sin duplicados | 0.6 | 0.6 | 0.7 | 1.9 | MANUAL | Caso de resiliencia UI frente a R4; mantener en regresión manual. |
| 12 | Accesibilidad (`aria-label` en botón eliminar, `href` válido y recorte `input[type="date"]` — `SCRUM-27`) | 0.5 | 0.2 | 0.7 | 1.4 | DESCARTADO | Severidad baja (`SCRUM-27`, sin riesgo crítico en matriz); verificar ad-hoc al corregir el bug sin mantener en regresión permanente. |
| 13 | Concurrencia y bloqueos solapados entre sí (`Esc. 9`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (prohibido en Producción). Mitiga R4. |
| 14 | Manejo de error HTTP `500` / caída de red en `POST` y `DELETE /api/availability/blocks` (`Esc. 10`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (requiere entorno aislado). Mitiga R4. |
| 15 | Aislamiento multi-profesional (RLS) sobre `time_blocks` (`N3`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (requiere segunda cuenta en entorno aislado). Mitiga R5. |
| 16 | Auditoría SQL de limpieza de bloqueos borrados y constraint `start_before_end` (`Q5`, `Q6`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R4. |

## Resumen
* **Candidatos a automatización:** 6
* **Regresión manual:** 5
* **Probar antes de decidir:** 4
* **Descartados:** 1

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenarios 1, 7 | `R1` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-11` | Escenarios 2, 3, 4, 6, 8, 9, 10, 11, 13, 14, 16 | `R4` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-11` | Escenarios 5, 15 | `R5` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-11` | Escenario 12 | `—` *(accesibilidad/UI menor `SCRUM-27`)* | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 13–16 quedan en **Probar antes de decidir** hasta contar con entorno aislado, segunda cuenta sintética y rol de lectura en Supabase; además falta probar bloqueos multi-día completos (`Huecos de Cobertura`).
