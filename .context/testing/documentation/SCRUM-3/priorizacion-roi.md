# Priorización de Pruebas: Inicio y cierre de sesión y protección del panel (`SCRUM-3`)

**Historia:** `SCRUM-3` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-cuenta-y-acceso-del-profesional.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Inicio de sesión exitoso con credenciales válidas en `/login` y redirección a `/dashboard` | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Flujo crítico de entrada en cada release (Smoke), mitiga R1 (Nivel 25 Crítico) y trivial de automatizar en Playwright. |
| 2 | Inicio de sesión fallido con credenciales inválidas y payload XSS mostrando mensaje genérico uniforme | 1.0 | 0.8 | 1.0 | 2.8 | AUTOMATIZAR | Frecuente, mitiga R1/R4 (seguridad y anti-enumeración) y altamente estable para automatización. |
| 3 | Acceso directo sin sesión (`0` cookies) a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` redirige a `/login` (`SCRUM-31`, `#69`) | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Máxima criticidad: mitiga R1 (Nivel 25 Crítico — `#69`) y 100 % determinista en Playwright/HTTP. |
| 4 | Cierre de sesión (`"Salir"`) invalida sesión, limpia `slug`/datos, redirige a `/login` y bloquea tras `F5` (`SCRUM-32`, `#69`) | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Mitiga R1 (Nivel 25 Crítico — `#69`); imprescindible en regresión automatizada E2E. |
| 5 | Los 8 endpoints privados bajo `/api/*` devuelven `401 Unauthorized` sin sesión (`A1`–`A8`) | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Mitiga R1 (Nivel 25 Crítico); suite rápida y determinista vía Newman/Playwright API. |
| 6 | Protección contra fuerza bruta / rate limiting ante intentos fallidos repetidos en `/login` | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (prohibido en Producción). Mitiga R4. |
| 7 | Expiración de sesión (15 min / 7 días) y auditoría de atributos de cookie (`HttpOnly`, `Secure`, `SameSite`) | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó en Fase 6. Mitiga R1. |
| 8 | Uso del botón «Atrás» inmediatamente tras cerrar sesión (`"Salir"`) sin exponer datos cacheados | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó (bloqueado por `SCRUM-32`). Mitiga R1. |
| 9 | Auditoría SQL de revocación de sesiones en `auth.sessions` tras logout global (`Q12`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R1. |

## Resumen
* **Candidatos a automatización:** 5
* **Regresión manual:** 0
* **Probar antes de decidir:** 4
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | Escenarios 1, 3, 4, 5, 7, 8, 9 | `R1` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |
| `SCRUM-3` | Escenarios 2, 6 | `R4` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Los escenarios 6, 7, 8 y 9 quedan en **Probar antes de decidir** hasta contar con entorno aislado, corrección de `SCRUM-32` y rol de lectura en Supabase.
