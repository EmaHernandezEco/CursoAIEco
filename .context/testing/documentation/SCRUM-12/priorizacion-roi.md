# Priorización de Pruebas: Consulta de agenda de turnos en el dashboard (`SCRUM-12`)

**Historia:** `SCRUM-12` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Visualización consistente de turnos próximos `confirmed` en vista `"Lista"` y vista `"Calendario"` mensual | 1.0 | 0.8 | 0.9 | 2.7 | AUTOMATIZAR | Flujo central del profesional en cada release, mitiga R3 (Nivel 20 Crítico) y fácil de validar en Playwright. |
| 2 | Consistencia de estado vacío (`"No tienes citas próximas"`) y actualización inmediata de KPIs tras cancelar (`SCRUM-28`) | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Mitiga R3 (Nivel 20 Crítico — `SCRUM-28`); regresión crítica E2E tras corregir persistencia de cancelación. |
| 3 | `GET /api/appointments` rechaza con `401` sin sesión y devuelve contrato JSON válido autenticado | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Mitiga R5 (Nivel 12 Alto — seguridad API) y ejecución inmediata vía API. |
| 4 | Retiro de tarjetas placeholder `"En desarrollo"` fuera de PRD y corrección de `href=""` en `"Dashboard"` (`SCRUM-37`) | 0.4 | 0.2 | 0.8 | 1.4 | DESCARTADO | Severidad baja (`SCRUM-37`, ligado a R5 de alcance visual); verificar ad-hoc al corregir sin mantener en regresión permanente. |
| 5 | Aislamiento RLS de turnos entre dos profesionales distintos en `/dashboard` y `GET /api/appointments` | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (requiere segunda cuenta en entorno aislado). Mitiga R5. |
| 6 | Visualización consistente en `/dashboard` de turnos reservados por clientes desde otro huso horario | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó con reserva originada en otro huso horario. Mitiga R3. |

## Resumen
* **Candidatos a automatización:** 3
* **Regresión manual:** 0
* **Probar antes de decidir:** 2
* **Descartados:** 1

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | Escenarios 1, 2, 6 | `R3` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |
| `SCRUM-12` | Escenarios 3, 4, 5 | `R5` (`test-plan-disponibilidad-agenda-y-gestion-de-turnos.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 5 y 6 quedan en **Probar antes de decidir** hasta contar con entorno aislado multi-usuario y prueba multi-huso horario completa.
