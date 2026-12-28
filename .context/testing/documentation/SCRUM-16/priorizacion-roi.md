# Priorización de Pruebas: Concurrencia y zonas horarias en reservas (`SCRUM-16`)

**Historia:** `SCRUM-16` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-pagina-publica-y-auto-reserva-del-cliente.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Rechazo controlado `409 SLOT_OCCUPIED` al intentar reservar horario ocupado (`RN-02`, `#41`), conservando datos del formulario | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Mitiga R3 (Nivel 20 Crítico — prevención de dobles reservas) y muy estable en API/Playwright. |
| 2 | Disponibilidad pública en contexto anónimo y desde `America/Mexico_City` (`UTC-6`) descuenta horarios `confirmed` (`RN-01`) y explicita huso horario (`#35` — `SCRUM-30`) | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Mitiga R1 (Nivel 25 Crítico — `SCRUM-30`, causa raíz RLS `SELECT` `anon`); fácil de automatizar con `timezoneId` en Playwright y API anónima. |
| 3 | Dos solicitudes estrictamente simultáneas (`Promise.all`) sobre el mismo slot (`1×201` + `1×409`, sin `500` ni doble turno — `N1`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (prohibido en Producción sin entorno aislado ni transacción atómica). Mitiga R3. |
| 4 | Auditoría SQL de RLS `SELECT` `anon` en `appointments`, solapamientos y constraint `EXCLUDE` (`Q2`, `Q6`, `Q10`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R1/R3. |

## Resumen
* **Candidatos a automatización:** 2
* **Regresión manual:** 0
* **Probar antes de decidir:** 2
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-16` | Escenarios 2, 4 | `R1` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-16` | Escenarios 1, 3, 4 | `R3` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 3 y 4 quedan en **Probar antes de decidir** hasta habilitar entorno aislado (UAT/staging) con PostgreSQL dedicado y rol de solo lectura.
