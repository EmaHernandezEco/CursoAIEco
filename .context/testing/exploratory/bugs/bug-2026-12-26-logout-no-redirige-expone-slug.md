# Bug: [Autenticación y Sesiones] Al cerrar sesión ("Salir") la aplicación permanece en /dashboard mostrando el slug del profesional incluso tras recargar (#69)

**ID:** SCRUM-32
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Al hacer clic en `"Salir"` desde `/dashboard`, el cliente dispara `POST .../auth/v1/logout?scope=global` (`204`) y quita el correo del navbar, pero no redirige a `/login` ni limpia el estado en memoria: el `Slug` del profesional (`qa-curso-eco-2026-147`) sigue visible en pantalla y, tras recargar (`F5`), la aplicación continúa en `/dashboard` (HTTP `200`).

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. En `/dashboard`, pulsar el botón `"Salir"` en la barra superior.
3. Revisar la URL activa y los datos visibles del profesional en pantalla.
4. Recargar la página (`F5`).

## Resultados
* **Esperado:** Al cerrar sesión, la aplicación debe limpiar completamente el estado del usuario y redirigir inmediatamente a `/login`, impidiendo permanecer en `/dashboard` tras recargar — según `.context/architecture/prd.md` · §3 Feature 1, `.context/architecture/system-design.md` y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#69`.
* **Real:** Tras recibir `204` en `POST .../auth/v1/logout?scope=global`, la vista permaneció en `/dashboard` manteniendo visible `Slug: qa-curso-eco-2026-147`; después de recargar (`F5`), permaneció en `/dashboard` (HTTP `200`) sin redirigir a `/login`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-logout-salir-fail.png`
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-logout-tras-reload-fail.png`
* `.context/testing/exploratory/ui/evidence/cuenta-y-acceso-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | Escenario 6: Cierre de sesión (`"Salir"`) + persistencia visual del `slug` + recarga `F5` (`#69`) | `SCRUM-32` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-logout-salir-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`, `userId: b309e773-b0d9-439a-96c2-c6aff2346da7`)
* **IDs de traza:** No emitidos por Supabase Auth (`POST .../auth/v1/logout?scope=global` → `204`)
