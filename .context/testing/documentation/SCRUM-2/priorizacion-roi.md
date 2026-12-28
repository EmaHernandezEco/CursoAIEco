# Priorización de Pruebas: Registro de profesional y URL pública (`SCRUM-2`)

**Historia:** `SCRUM-2` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-cuenta-y-acceso-del-profesional.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Registro exitoso creando `auth.users` + `professionals` y `slug` único | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en Fase 6 (evitado en Producción para no crear cuentas). Mitiga R4. |
| 2 | Rechazo por correo ya registrado (`"Esta dirección de email ya está en uso."`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en Fase 6 (solo observación previa 24/12). Mitiga R3. |
| 3 | Validación cliente de campos vacíos y contraseña `< 8` caracteres (`0` HTTP) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en Fase 6. Mitiga R4. |
| 4 | Rechazo de contraseña débil (`"abcdefgh"`), `maxLength` en `"Nombre Completo"` (150 chars) y eliminación de enumeración anónima `rest/v1/professionals` (`SCRUM-34`) | 1.0 | 0.8 | 0.9 | 2.7 | AUTOMATIZAR | Frecuente en cada release, mitiga R3 (Nivel 16 Alto: enumeración de `slugs` y validación) y fácil de automatizar en Playwright/API. |
| 5 | Rechazo de dominio no admitido (`@example.com`, `#15`) con mensaje traducido en español (`SCRUM-34`) | 0.8 | 0.8 | 0.8 | 2.4 | MANUAL | Mitiga R3 (Nivel 16 Alto — `#15`); verificar copy traducido en regresión manual hasta estabilizar respuesta de Supabase Auth. |
| 6 | Generación de `slug` único y manejo de colisiones (sufijo incremental vs. aleatorio) | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó colisión real en entorno aislado. Mitiga R4. |
| 7 | Auditoría SQL de políticas RLS `SELECT` `anon` en `public.professionals` (`Q7`, `Q8`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de solo lectura a Supabase). Mitiga R3. |

## Resumen
* **Candidatos a automatización:** 1
* **Regresión manual:** 1
* **Probar antes de decidir:** 5
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-2` | Escenarios 1, 3, 6 | `R4` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |
| `SCRUM-2` | Escenarios 2, 4, 5, 7 | `R3` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Los escenarios 1, 2, 3, 6 y 7 no se puntuaron por ROI al figurar como `No ejecutado` / `Nunca se probó` en Fase 6; quedan en **Probar antes de decidir** hasta contar con entorno aislado (UAT/staging) y acceso de lectura a Supabase.
