# Análisis de Escenarios: Inicio y cierre de sesión y protección del panel (`SCRUM-3`)

**Historia:** `SCRUM-3` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/smoke/smoke-2026-12-24-produccion.md`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E / Smoke | Inicio de sesión exitoso con credenciales válidas en `/login` y redirección a `/dashboard` sin errores de consola/red | `story.md` · Escenario 1 / Smoke Test (`Verif. 3`) | Ejecutado, PASS |
| 2 | Seguridad / Funcional | Inicio de sesión fallido con credenciales inválidas y payload XSS `<script>alert(1)</script>` mostrando mensaje genérico uniforme sin ejecutar script | `story.md` · Escenario 2 / Sesión UI (`Esc. 2`) | Ejecutado, PASS |
| 3 | Seguridad / E2E | Acceso directo sin sesión (`0` cookies) a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` debe redirigir a `/login` (`#69`) | `story.md` · Escenario 4 / Sesión UI (`Esc. 1`) / `SCRUM-31` | Ejecutado, FAIL (`SCRUM-31`: las 3 rutas devuelven HTTP `200`) |
| 4 | Seguridad / E2E | Cierre de sesión (`"Salir"`) invalida sesión, limpia el `slug`/datos de pantalla, redirige a `/login` e impide permanecer en `/dashboard` tras `F5` (`#69`) | `story.md` · Escenario 3 / Sesión UI (`Esc. 6`) / `SCRUM-32` | Ejecutado, FAIL (`SCRUM-32`: permanece en `/dashboard` exponiendo `slug` incluso tras `F5`) |
| 5 | Seguridad / API | Todos los endpoints privados (`/api/appointments`, `/api/clients`, `/api/availability/blocks`, `/api/availability/rules`, `/api/professionals/settings`, `/api/appointments/[id]/cancel`) rechazan con `401 Unauthorized` sin sesión | `inspeccion-SCRUM-3.md` · Esc. 4 / Sesión API (`A1`–`A8`) | Ejecutado, PASS |
| 6 | Seguridad | Protección contra fuerza bruta / rate limiting ante intentos fallidos repetidos en `/login` | Sesión UI (`Esc. 7`) / Sesión API (`N2`) | No ejecutado |
| 7 | Seguridad | Expiración de sesión (token 15 min / refresh token 7 días) y verificación de atributos de cookie (`HttpOnly`, `Secure`, `SameSite`) | `story.md` · Escenario 1 y 4 | Nunca se probó |
| 8 | Seguridad / UX | Uso del botón «Atrás» del navegador inmediatamente después de cerrar sesión (`"Salir"`) no debe mostrar datos cacheados | `inspeccion-SCRUM-3.md` · Defecto 4 | Nunca se probó *(dependiente de corregir `SCRUM-32`)* |
| 9 | DB / Seguridad | Verificación SQL de revocación efectiva de sesiones en `auth.sessions` tras `POST .../logout?scope=global` | Sesión DB (`Q12`) | No ejecutado |

## Huecos de Cobertura

* **Fuerza bruta y rate limiting (`Esc. 7`, `N2`):** no ejecutados por restricciones de Producción.
* **Expiración real de tokens y verificación formal de atributos `HttpOnly`/`Secure`/`SameSite`:** nunca ejecutados.
* **Botón «Atrás» post-logout:** no verificable de forma significativa mientras `SCRUM-32` ni siquiera redirige fuera de `/dashboard`.
* **Auditoría SQL de `auth.sessions` (`Q12`):** pendiente de acceso de lectura a Supabase.

## Descartados

* **Aviso `[VERBOSE]` de Chromium sobre `autocomplete="current-password"` en `/login` (Smoke Test):** hallazgo menor informativo que no justifica un caso de regresión dedicado.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | Escenario 1 (login exitoso y redirección a `/dashboard`) | — | `.context/testing/exploratory/smoke/smoke-2026-12-24-produccion.md` |
| `SCRUM-3` | Escenario 2 (login inválido + XSS) | — | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-3` | Escenario 3 (rutas `/dashboard*` responden `200` sin sesión — `#69`) | `SCRUM-31` | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-3` | Escenario 4 (`"Salir"` no redirige y mantiene `slug` visible — `#69`) | `SCRUM-32` | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-3` | Escenario 5 (`401 Unauthorized` en los 8 endpoints privados `A1`–`A8`) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-3` | Escenarios 6–9 (fuerza bruta, expiración, botón Atrás, `auth.sessions` `Q12`) | — | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Fuerza bruta / rate limiting (`Esc. 7`, `N2`):** prohibidos en Producción sin entorno aislado.
* **Expiración de sesión (7 días) y política formal de seguridad (`prd.md` §5):** pendientes de definición y de entorno de pruebas.
* **Consulta SQL `auth.sessions` (`Q12`):** requiere rol de solo lectura en esquema `auth` de Supabase.
