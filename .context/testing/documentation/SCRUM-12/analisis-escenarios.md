# Análisis de Escenarios: Consulta de agenda de turnos en el dashboard (`SCRUM-12`)

**Historia:** `SCRUM-12` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Visualización consistente de turnos próximos `confirmed` en vista `"Lista"` y vista `"Calendario"` mensual (`Dom`–`Sáb`) en `/dashboard` | `story.md` · Escenario 1 / Sesión UI (`Esc. 1`) + API (`C1`) | Ejecutado, PASS |
| 2 | Funcional / Integridad | Consistencia de estado vacío (`"No tienes citas próximas"`) y actualización inmediata de KPIs (`"Citas Hoy"` y `"Próxima Cita"`) tras cancelar el único turno | `story.md` · Escenario 2 / Sesión UI (`Esc. 6`) / `SCRUM-28` | Ejecutado, FAIL (`SCRUM-28`: `"Próxima Cita"` siguió mostrando `16:00` y el turno reapareció tras `F5`) |
| 3 | Seguridad / API | `GET /api/appointments` rechaza con `401 Unauthorized` sin sesión y devuelve contrato JSON válido autenticado | Sesión API (`A1`, `C1`) | Ejecutado, PASS *(latencia cold start `1100 ms` en `A1`)* |
| 4 | UI / Alcance | Retirar tarjetas placeholder `"En desarrollo"` fuera del PRD (`"Clientes Totales"`, `"Ingresos Mes"`) y corregir `href=""` en enlace activo `"Dashboard"` | Sesión UI (`Esc. 1`) / `SCRUM-37` | Ejecutado, FAIL (`SCRUM-37`) |
| 5 | Seguridad / RLS | Aislamiento de turnos entre dos profesionales distintos en `/dashboard` y `GET /api/appointments` (`auth.uid() = professional_id`) | `story.md` · Escenario 3 / Sesión UI (`Esc. 7`) / Sesión API (`N3`) | No ejecutado |
| 6 | Funcional / Zona horaria | Visualización consistente en `/dashboard` de turnos reservados por clientes desde otro huso horario (p. ej. `America/Mexico_City`) sin desplazamiento de fecha/hora | `story.md` · Escenario 4 | Nunca se probó *(con reserva originada en otro huso horario)* |

## Huecos de Cobertura

* **Aislamiento RLS multi-profesional (`story.md` · Escenario 3 / `Esc. 7` / `N3`):** nunca ejecutado por ausencia de segunda cuenta en entorno aislado.
* **Reserva desde otro huso horario verificada en `/dashboard` (`story.md` · Escenario 4):** en UI 2 se consultó desde México, pero la reserva se creó desde sesión en `UTC-3`; falta crear una reserva desde otro huso y verificar su renderizado en `"Lista"` y `"Calendario"`.
* **Comportamiento del botón `"Contactar"` y visualización de turnos pasados/cancelados:** no se cubrieron en Fase 6.

## Descartados

* Ninguno *(todos los escenarios de `SCRUM-12` corresponden a visibilidad de agenda, KPIs o seguridad RLS).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | Escenario 1 (vistas `"Lista"` y `"Calendario"` mensual) | — | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-12` | Escenario 2 (desincronización de KPIs y reaparición tras cancelación) | `SCRUM-28` | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-12` | Escenario 3 (`GET /api/appointments` `401` sin auth / `200` autenticado) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-12` | Escenario 4 (tarjetas `"En desarrollo"` y `href=""`) | `SCRUM-37` | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-12` | Escenarios 5 y 6 (RLS multi-profesional y turnos desde otro huso horario) | — | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |

## Sin cobertura

* **Aislamiento multi-profesional (`Esc. 7`, `N3`):** requiere segunda cuenta de prueba en entorno aislado.
* **Definiciones abiertas:** inclusión de correo/hora de fin/estado en tarjeta y estado *no-show* (`#71`).
