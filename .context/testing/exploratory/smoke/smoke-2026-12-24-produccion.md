# Reporte de Smoke Test

**Fecha:** 2026-12-24
**Entorno:** Producción
**URL:** `https://cita-ai.vercel.app/`
**Modo de ejecución:** Playwright MCP
**Cuenta de prueba:** Cuenta descartable Mailinator (`qa-eco-20261223@mailinator.com`, fallback por ausencia de `.env` con `TEST_USER_EMAIL`/`TEST_USER_PASSWORD` al momento de la ejecución)
**Estado:** PASSED

## Verificaciones

| # | Verificación | Resultado | Evidencia |
| :--- | :--- | :--- | :--- |
| 1 | Carga de la portada | PASS | `GET https://cita-ai.vercel.app/` → `308` → `GET https://cita-ai.vercel.app/login` → `200`; 16/16 recursos iniciales en `200`/`308` (0 errores `4xx`/`5xx`); 0 errores y 0 advertencias en consola (solo 1 aviso `[VERBOSE]` de Chromium sobre `autocomplete="current-password"`). Captura: `.context/testing/exploratory/smoke/evidence/2026-12-24-produccion-portada.png` |
| 2 | Título de la página | PASS | Portada (`/login`): `Iniciar Sesión - CITA AI` (encabezado `CITA AI`, subtítulo `Gestión inteligente de citas y turnos`). Panel autenticado (`/dashboard`): `CITA AI - Gestión de Citas`. |
| 3 | Inicio de sesión | PASS | Acceso exitoso con la cuenta descartable existente `qa-eco-20261223@mailinator.com` (sin exponer contraseñas en claro ni crear cuentas nuevas): `POST .../auth/v1/token?grant_type=password` → `200`, redirección automática a `https://cita-ai.vercel.app/dashboard` (`200`), 26/26 peticiones de red sin errores `4xx`/`5xx` y `0` errores/advertencias en consola. Captura: `.context/testing/exploratory/smoke/evidence/2026-12-24-produccion-dashboard.png` |

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| N/A — sanidad general | Carga inicial de URL raíz, redirección a `/login`, respuesta HTTP sin errores `404`/`500` y consola limpia | — | `.context/testing/exploratory/smoke/evidence/2026-12-24-produccion-portada.png` |
| N/A — sanidad general | Verificación del título de documento (`Iniciar Sesión - CITA AI` y `CITA AI - Gestión de Citas`) | — | `.context/testing/exploratory/smoke/evidence/2026-12-24-produccion-portada.png` |
| `SCRUM-3` | Inicio de sesión básico del profesional con cuenta descartable y redirección al panel privado (`/dashboard`) | — *(Nota: cierre de sesión `#69` fuera de alcance de este smoke)* | `.context/testing/exploratory/smoke/evidence/2026-12-24-produccion-dashboard.png` |

## Sin cobertura

* **Gestión de credenciales desde `.env` (fallback Mailinator):** Al momento de ejecutar este smoke no existía `.env` en la raíz del repositorio (`TEST_USER_EMAIL` y `TEST_USER_PASSWORD` no estaban configurados), por lo que el login se ejecutó reutilizando la cuenta descartable de Mailinator (`qa-eco-20261223@mailinator.com`) sin exponer contraseñas en claro. Posteriormente se creó `.env` (ignorado por Git) con esa misma cuenta para reutilizarla en el resto de la Fase 6.
* **Cierre de sesión (`#69`), endpoints privados de API y base de datos:** Fuera del alcance del Smoke Test de sanidad; además QA no dispone de acceso directo a la base de datos ni de un entorno UAT/staging aislado.
* **Aviso menor de autocompletado (informativo):** La consola registró un mensaje `[VERBOSE]` de Chromium indicando que el campo de contraseña en `/login` carece de atributo `autocomplete` (sugerido: `current-password`). No afecta la sanidad del despliegue.
