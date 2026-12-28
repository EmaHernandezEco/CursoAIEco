# Priorización de Pruebas: Listado y carga manual de clientes (`SCRUM-20`)

**Historia:** `SCRUM-20` (Epic `SCRUM-9`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-gestion-de-clientes-y-limite-plan-gratuito.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Consulta del listado de clientes propios en `/dashboard/clients` y `GET /api/clients` (`200`) | 1.0 | 0.8 | 1.0 | 2.8 | AUTOMATIZAR | Flujo principal de cartera de clientes, mitiga R4 (Nivel 15 Alto) y estable en Playwright/API. |
| 2 | `GET /api/clients` sin sesión rechaza con `401 Unauthorized` | 1.0 | 0.9 | 1.0 | 2.9 | AUTOMATIZAR | Mitiga R4 (Nivel 15 Alto — protección PII de clientes) y trivial de automatizar en API. |
| 3 | Botón `"+ Nuevo Cliente"` habilita alta manual (o accesibilidad `disabled`/`aria-disabled`) y plural `"1 cliente registrado"` (`SCRUM-33`, `#50`) | 0.9 | 0.9 | 0.7 | 2.5 | MANUAL | Mitiga R1 (Nivel 20 Crítico — `SCRUM-33`, `#50`); mantener en regresión manual hasta que Producto defina e implemente el flujo de alta manual. |
| 4 | Estado vacío de cartera (`0 clientes registrados` + `"Aún no tienes clientes"`) en cuenta autenticada sin reservas | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado autenticado en Fase 6. Mitiga R1. |
| 5 | Aislamiento RLS multi-profesional en `/dashboard/clients` y `GET /api/clients` (`clients.email` único global — `N3`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (requiere segunda cuenta en entorno aislado). Mitiga R4. |
| 6 | Bloqueo de carga manual de cliente #11 al alcanzar el límite de 10 clientes gratuitos (`#50`, `N4`) | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado por `SCRUM-33` y restricción de Producción). Mitiga R1/R2. |
| 7 | Validación de campos vacíos, correo inválido y duplicado en formulario de alta manual | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado por `SCRUM-33`). Mitiga R1. |
| 8 | Auditoría SQL de RLS en `public.clients`, conteo de clientes únicos e índices (`Q8`, `Q9`, `Q11`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R2/R4/R5. |

## Resumen
* **Candidatos a automatización:** 2
* **Regresión manual:** 1
* **Probar antes de decidir:** 5
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | Escenarios 3, 4, 6, 7 | `R1` (`test-plan-gestion-de-clientes-y-limite-plan-gratuito.md`) | `analisis-escenarios.md` |
| `SCRUM-20` | Escenarios 6, 8 | `R2` (`test-plan-gestion-de-clientes-y-limite-plan-gratuito.md`) | `analisis-escenarios.md` |
| `SCRUM-20` | Escenarios 1, 2, 5, 8 | `R4` (`test-plan-gestion-de-clientes-y-limite-plan-gratuito.md`) | `analisis-escenarios.md` |
| `SCRUM-20` | Escenario 8 | `R5` (`test-plan-gestion-de-clientes-y-limite-plan-gratuito.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 4, 5, 6, 7 y 8 quedan en **Probar antes de decidir** hasta resolver `SCRUM-33` y disponer de entorno aislado multi-usuario con rol de lectura en Supabase.
