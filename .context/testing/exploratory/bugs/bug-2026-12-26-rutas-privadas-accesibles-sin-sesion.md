# Bug: [Autenticación y Sesiones] Rutas privadas (/dashboard, /dashboard/availability, /dashboard/clients) responden HTTP 200 sin sesión en lugar de redirigir a /login (#69)

**ID:** SCRUM-31
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Ninguna de las tres rutas privadas del panel profesional (`/dashboard`, `/dashboard/availability` y `/dashboard/clients`) está protegida por redirección de sesión en el servidor (`middleware.ts`): en un contexto limpio con `0` cookies todas devuelven HTTP `200` y renderizan las vistas y formularios internos del panel, reproduciendo el incidente de seguridad `#69`.

## Pasos para Reproducir
1. Abrir un contexto de navegador limpio sin cookies ni almacenamiento local (`browser.newContext()`).
2. Navegar directamente a `https://cita-ai.vercel.app/dashboard`.
3. Navegar directamente a `https://cita-ai.vercel.app/dashboard/availability`.
4. Navegar directamente a `https://cita-ai.vercel.app/dashboard/clients`.

## Resultados
* **Esperado:** Cualquier solicitud sin sesión válida a `/dashboard*` debe ser redirigida a `/login` por el middleware de autenticación — según `.context/architecture/system-design.md` (protección de rutas con `middleware.ts`), `.context/architecture/prd.md` · §3 Feature 1 y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#69`.
* **Real:** Las tres rutas devolvieron HTTP `200` sin redirección, mostrando el panel principal (`"Perfil público no disponible"`, KPIs), todos los formularios de configuración/bloqueos en `/dashboard/availability` y la vista de clientes en `/dashboard/clients`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-dashboard-fail.png`
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-availability-fail.png`
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-clients-fail.png`
* `.context/testing/exploratory/ui/evidence/cuenta-y-acceso-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-3` | Escenario 1: Acceso directo sin sesión (contexto limpio `0` cookies) a `/dashboard`, `/dashboard/availability` y `/dashboard/clients` (`#69`) | `SCRUM-31` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-rutas-sin-sesion-dashboard-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* **Datos de prueba usados:** Navegador anónimo sin credenciales (`0` cookies)
* **IDs de traza:** No emitidos en navegación SSR/HTML (validar endpoints `/api/*` en Capa API)
