# Priorización de Pruebas: Disponibilidad recurrente y duración de turnos (`SCRUM-10`)

**Historia:** `SCRUM-10` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Guardado de duración estándar válida (`PUT /api/professionals/settings` → `200`) y reflejo en grilla pública | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en sesión Fase 6 del 26/12 (verificado previamente en Fase 5). Mitiga R4/R5. |
| 2 | Guardado de disponibilidad recurrente (`POST /api/availability/rules` → `200`) y generación de slots en `/<slug>` | 1.0 | 0.9 | 0.9 | 2.8 | AUTOMATIZAR | Flujo troncal de agenda en cada release, mitiga R4 (Nivel 16 Alto) y estable en API/Playwright. |
| 3 | Rechazo en cliente de bloques horarios superpuestos (`"Horarios superpuestos en Jueves"`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en sesión Fase 6 del 26/12. Mitiga R4. |
| 4 | Rechazo en cliente de rango invertido (`15:00–12:00`) y cruce de medianoche (`22:00–02:00`) en Sábado | 0.8 | 0.7 | 0.9 | 2.4 | MANUAL | Mitiga R4/R5 (Nivel 16/12 Alto); complementario a la validación crítica en servidor (escenario 8). |
| 5 | Seguridad `401 Unauthorized` sin sesión en `POST /api/availability/rules` y `PUT /api/professionals/settings`, y `405` en `GET` | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Mitiga R5 (seguridad API) y de ejecución instantánea vía Newman/API. |
| 6 | `PUT /api/professionals/settings` rechaza duración inválida (`-10`) con `400 {"error":"Duración inválida"}` | 0.9 | 0.8 | 1.0 | 2.7 | AUTOMATIZAR | Mitiga R4 (Nivel 16 Alto); prueba API determinista y de bajo costo. |
| 7 | `POST /api/availability/rules` atómico/transaccional inyectando `professional_id` en servidor sin borrar agenda ante error (`SCRUM-39`) | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Crítico de integridad de datos (`SCRUM-39`), mitiga R4 (Nivel 16 Alto) y fácil de automatizar vía API. |
| 8 | `POST /api/availability/rules` directo con rango invertido (`15:00–12:00`) debe rechazarse con `400` (`SCRUM-39`) | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Regresión directa de `SCRUM-39`, mitiga R4 (Nivel 16 Alto) y determinista en API. |
| 9 | `POST /api/availability/rules` directo con bloques superpuestos o `day_of_week` fuera de `0..6` | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó vía API directa. Mitiga R4. |
| 10 | Impacto sobre turnos futuros ya confirmados al reducir franja o cambiar duración | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó ni definido por Producto. Mitiga R4/R5. |
| 11 | Auditoría SQL de reglas restauradas, políticas RLS y `CHECK (start_time < end_time)` (`Q3`, `Q4`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R4/R5. |

## Resumen
* **Candidatos a automatización:** 5
* **Regresión manual:** 1
* **Probar antes de decidir:** 5
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | Escenarios 1, 2, 3, 4, 6, 7, 8, 9, 10, 11 | `R4` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-10` | Escenarios 4, 5, 10, 11 | `R5` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 1, 3, 9, 10 y 11 quedan en **Probar antes de decidir** (requieren ejecución directa en API en entorno aislado y acceso de lectura a Supabase).
