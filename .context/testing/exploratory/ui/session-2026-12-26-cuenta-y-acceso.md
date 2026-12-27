# Sesión Exploratoria UI: Cuenta y acceso del profesional (`SCRUM-2`, `SCRUM-3`, `SCRUM-4`, `SCRUM-5`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Duración:** 35 minutos
**Modo de ejecución:** Playwright MCP
**Cuenta de prueba:** `.env` (`TEST_USER_EMAIL`: `qa-eco-20261223@mailinator.com`, contraseña referenciada vía `TEST_USER_PASSWORD`, sin exposición en claro)
**Misión:** Explorar seguridad de rutas protegidas y cierre de sesión (`#69`), validaciones destructivas (*Goldilocks*, XSS, clave débil) en login y registro, resiliencia *Super User* en `/forgot-password` y degradación ante portapapeles denegado en `"Copiar enlace"`, respetando Producción (cero cuentas nuevas creadas).

> **Advertencia de entorno:** **Producción** es el único ambiente activo confirmado (`environments.md`). Todas las pruebas de registro se dirigieron a validaciones rechazadas (`@example.com` / datos inválidos) sin dar de alta ninguna cuenta nueva, y los escenarios de fuerza bruta y `/reset-password` sobre la cuenta de `.env` quedaron marcados `No ejecutado`.

## Escenarios Probados

| # | Escenario | Resultado | Evidencia |
| :--- | :--- | :--- | :--- |
| 1 | Acceso directo sin sesión (contexto limpio `0` cookies) a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` (`SCRUM-3`, `#69`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-dashboard-fail.png`, `...-availability-fail.png`, `...-clients-fail.png` |
| 2 | Login con credenciales inválidas y payload XSS `<script>alert(1)</script>` (`SCRUM-3`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-login-invalido-xss-pass.png` |
| 3 | Registro *Goldilocks* (`Nombre Completo` 150 chars) + clave débil `"abcdefgh"` (8 minúsculas sin mayúscula/número) + dominio `@example.com` (`SCRUM-2`, `#15`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-registro-goldilocks-pass-debil-fail.png` |
| 4 | Recuperación `/forgot-password`: formato inválido (`"sin-arroba"`) y doble clic rápido *Super User* (`SCRUM-4`) | PASS *(con hallazgo UX de doble enlace)* | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-forgot-password-superuser-pass.png` |
| 5 | `"Copiar enlace"` con permiso de `navigator.clipboard.writeText` denegado (`NotAllowedError`) (`SCRUM-5`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-copiar-enlace-clipboard-denegado-pass.png` |
| 6 | Cierre de sesión (`"Salir"`) + persistencia visual del `slug` + recarga `F5` (`SCRUM-3`, `#69`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-logout-salir-fail.png`, `...-logout-tras-reload-fail.png` |
| 7 | Fuerza bruta / rate limiting de intentos fallidos repetidos en `/login` (`SCRUM-3`) | No ejecutado | — *(prohibido en Producción sin entorno aislado)* |
| 8 | Cambio real de contraseña en `/reset-password` y apertura PKCE multi-dispositivo (`SCRUM-4`) | No ejecutado | — *(requiere cuenta dedicada para no alterar `.env` en Producción)* |

## Defectos Encontrados

* **SCRUM-31 / BUG-CA-1 (Crítica — Seguridad, `SCRUM-3` / `#69`):** Ninguna de las 3 rutas privadas (`/dashboard`, `/dashboard/availability`, `/dashboard/clients`) redirige a `/login` sin sesión: las tres responden HTTP `200` en un contexto sin cookies mostrando las pantallas y formularios del panel (`middleware.ts` no protege el acceso).
* **SCRUM-32 / BUG-CA-2 (Crítica — Seguridad, `SCRUM-3` / `#69`):** Tras pulsar `"Salir"` (`POST .../auth/v1/logout?scope=global` → `204`), la aplicación permanece en `/dashboard` manteniendo visible `Slug: qa-curso-eco-2026-147`; incluso tras recargar (`F5`), continúa en `/dashboard` (HTTP `200`) sin redirigir a `/login`.
* **SCRUM-34 / BUG-CA-3 (Media — Validación / Seguridad, `SCRUM-2` / `#15`):** En registro, `Nombre Completo` no tiene `maxLength` (acepta 150 caracteres y consulta `GET .../rest/v1/professionals?select=id&slug=eq.aaa...150...` sin sesión, exponiendo enumeración pública de `slugs`), la contraseña `"abcdefgh"` (sin mayúscula ni número) supera la validación cliente, y `@example.com` muestra el error crudo de Supabase en inglés (`Email address "qa-goldilocks@example.com" is invalid`).
* **SCRUM-36 / BUG-CA-4 (Baja — UX, `SCRUM-4`):** La pantalla de confirmación `"Email enviado"` en `/forgot-password` renderiza dos enlaces redundantes de regreso (`"Volver al Login"` y `"Volver al inicio de sesión"`).

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | Escenario 1: Acceso sin sesión a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` | `SCRUM-31` (`bug-2026-12-26-rutas-privadas-accesibles-sin-sesion.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-dashboard-fail.png` |
| `SCRUM-3` | Escenario 2: Login inválido + payload XSS | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-login-invalido-xss-pass.png` |
| `SCRUM-2` | Escenario 3: Registro *Goldilocks* 150 chars + clave `"abcdefgh"` + `#15` + consulta `rest/v1/professionals` | `SCRUM-34` (`bug-2026-12-26-registro-validacion-slug-clave-debil.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-registro-goldilocks-pass-debil-fail.png` |
| `SCRUM-4` | Escenario 4: `/forgot-password` formato inválido + doble clic *Super User* | `SCRUM-36` (`bug-2026-12-26-forgot-password-enlaces-duplicados.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-forgot-password-superuser-pass.png` |
| `SCRUM-5` | Escenario 5: `"Copiar enlace"` con `navigator.clipboard` denegado | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-copiar-enlace-clipboard-denegado-pass.png` |
| `SCRUM-3` | Escenario 6: Cierre de sesión (`"Salir"`) + permanencia de `slug` + recarga `F5` | `SCRUM-32` (`bug-2026-12-26-logout-no-redirige-expone-slug.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-logout-salir-fail.png` |

## Sin cobertura

* **Escenario 7 (Fuerza bruta / rate limiting en `/login`):** No ejecutado por operar sobre Producción sin entorno aislado.
* **Escenario 8 (Flujo completo `/reset-password` y PKCE multi-dispositivo):** No ejecutado para no modificar las credenciales activas en `.env` ni crear cuentas adicionales en Producción.
* **Datos personales:** No se expusieron credenciales ni datos de personas reales; se utilizó únicamente la cuenta descartable sintética de `.env`.

## Transferencia UI -> API/DB

### Acciones Disparadoras
* Acceso anónimo a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` → devuelve HTTP `200` sin redirección `307`/`302` a `/login`; validar en Capa API si `/api/appointments`, `/api/clients` y `/api/availability/*` devuelven `401` sin cookie.
* Clic en `"Registrarse"` con 150 chars en nombre → `GET .../rest/v1/professionals?select=id&slug=eq.aaa...` (`200` anónimo) + `POST .../auth/v1/signup` (`400`).
* Clic en `"Salir"` → `POST .../auth/v1/logout?scope=global` (`204`), pero el frontend no redirige ni limpia el `slug` renderizado.
* Doble clic en `"Enviar enlace"` (`/forgot-password`) → deshabilita botón y dispara exactamente 1 `POST .../auth/v1/recover?redirect_to=.../api/auth/callback?next=/reset-password` (`200`).

### Datos de Prueba Utilizados
* `email`: `qa-eco-20261223@mailinator.com` (`.env`, sin exposición de contraseña)
* `userId`: `b309e773-b0d9-439a-96c2-c6aff2346da7`
* Correos sintéticos rechazados (sin alta creada): `qa-invalido-20261226@mailinator.com`, `qa-goldilocks@example.com`, `qa-superuser-20261226@mailinator.com`

### Trazas Observadas
* `requestId` / `x-vercel-id`: no emitido en endpoints externos de Supabase Auth (`supabase.co/auth/v1/*`).
* `correlationId`: no emitido.
