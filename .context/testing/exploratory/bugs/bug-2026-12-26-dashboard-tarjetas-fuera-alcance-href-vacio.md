# Bug: [Dashboard] Muestra tarjetas placeholder "En desarrollo" fuera de alcance del PRD y enlace activo "Dashboard" con href vacío

**ID:** SCRUM-37
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Baja
**Prioridad:** Baja

## Descripción
La vista principal `/dashboard` muestra permanentemente dos tarjetas placeholder con el texto `"-- En desarrollo"` (`"Clientes Totales"` e `"Ingresos Mes"`), pese a que la gestión de pagos e ingresos se encuentra fuera del alcance del MVP según el PRD. Adicionalmente, el enlace activo `"Dashboard"` de la barra de navegación superior renderiza `href=""`.

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Inspeccionar las tarjetas KPI superiores de `/dashboard` y el atributo `href` del enlace `"Dashboard"` en la barra superior.

## Resultados
* **Esperado:** El panel debería enfocarse en las métricas dentro del alcance del MVP (excluyendo módulos de pagos/ingresos fuera de alcance) y mantener enlaces de navegación válidos — según `.context/architecture/prd.md` · §1 Fuera de Alcance y §3 Feature 3 (`SCRUM-12`).
* **Real:** Se exhiben las tarjetas `"Clientes Totales (-- En desarrollo)"` e `"Ingresos Mes (-- En desarrollo)"` y el enlace `"Dashboard"` tiene `href=""`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-dashboard-lista-cita-31dic-pass.png`
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | Escenario 1: Consulta de `/dashboard` en vista `"Lista"` y vista `"Calendario"` mensual | `SCRUM-37` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-dashboard-lista-cita-31dic-pass.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`)
* **IDs de traza:** No aplica (hallazgo visual/HTML en `/dashboard`)
