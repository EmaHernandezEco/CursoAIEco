# Análisis de Escenarios: Registro de profesional y URL pública (`SCRUM-2`)

**Historia:** `SCRUM-2` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Registro exitoso con nombre, correo válido y contraseña válida generando cuenta (`auth.users` + `professionals`) y `slug` único | `story.md` · Escenario 1 *(verificado en alta de cuenta descartable 23/12; no re-ejecutado en Fase 6 para no crear cuentas en Producción)* | No ejecutado *(en Fase 6)* |
| 2 | Funcional | Rechazo por correo ya registrado mostrando `"Esta dirección de email ya está en uso."` sin duplicar cuenta | `story.md` · Escenario 3 *(observado 24/12; sin enlace a `/forgot-password`)* | No ejecutado *(en Fase 6)* |
| 3 | Funcional | Validación cliente de campos obligatorios vacíos y contraseña menor a 8 caracteres (`0` llamadas HTTP) | `story.md` · Escenario 4 | No ejecutado *(en Fase 6)* |
| 4 | Validación / Seguridad | Rechazo de contraseña débil (`"abcdefgh"`, sin mayúscula/número), límite `maxLength` en `"Nombre Completo"` (150 chars) y eliminación de enumeración anónima `GET rest/v1/professionals` | `story.md` · Escenario 1 y 5 / Sesión UI (`Esc. 3`) / `SCRUM-34` | Ejecutado, FAIL (`SCRUM-34`) |
| 5 | UX / Validación | Rechazo de dominio no admitido (`@example.com`, `#15`) con mensaje traducido claro en español (sin exponer error crudo en inglés de Supabase) | `story.md` · Escenario 5 / Sesión UI (`Esc. 3`) / `SCRUM-34` | Ejecutado, FAIL (`SCRUM-34`) |
| 6 | Regla de negocio | Generación de `slug` único y manejo de colisiones (sufijo incremental vs. aleatorio `-147`) | `story.md` · Escenario 2 | Nunca se probó *(colisión real)* |
| 7 | DB / Seguridad | Auditoría RLS `SELECT` para rol `anon` en `public.professionals` (mitigación de enumeración de `slugs`) | Sesión DB (`Q7`, `Q8`) | No ejecutado |

## Huecos de Cobertura

* **Alta completa de profesional nuevo en Fase 6 (`story.md` · Escenario 1) y colisión de `slug` (`Escenario 2`):** no se crearon cuentas nuevas en Fase 6 para no contaminar Producción.
* **Límite de longitud de correo (>254) y manejo de error `500`/timeout de Supabase Auth:** nunca ejecutados.
* **Auditoría SQL de políticas RLS en `public.professionals` (`Q7`, `Q8`):** pendiente de acceso de solo lectura a Supabase.

## Descartados

* Ninguno *(la sesión UI sobre `SCRUM-2` se concentró en el escenario de alto riesgo `Esc. 3` que originó `SCRUM-34`).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-2` | Escenarios 4 y 5 (Goldilocks 150 chars, clave `"abcdefgh"`, enumeración `slug` y error `#15` en inglés) | `SCRUM-34` | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-2` | Escenarios 1–3, 6 (alta nueva, email duplicado, colisión de `slug`) | — | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-2-registro-y-url-publica/story.md` |
| `SCRUM-2` | Escenario 7 (políticas RLS `public.professionals` `Q7`/`Q8`) | `SCRUM-34` | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Pruebas de alta nueva, colisión de `slug` y fallos `500` de Supabase Auth:** requieren entorno aislado (UAT/staging) con limpieza/reset de cuentas.
* **Auditoría RLS en `public.professionals` (`Q7`, `Q8`):** requiere rol de solo lectura en Supabase.
