# Análisis de Escenarios: Concurrencia y zonas horarias en reservas (`SCRUM-16`)

**Historia:** `SCRUM-16` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E / API | Rechazo controlado `409 SLOT_OCCUPIED` cuando un segundo cliente intenta reservar un horario ya ocupado (`RN-02`, `#41`), conservando nombre y correo en el formulario | `story.md` · Escenario 1 y 4 / Sesión API (`B8`) *(UI verificada 24/12)* | Ejecutado, PASS *(latencia `542 ms`)* |
| 2 | Seguridad / Integridad / UX | Disponibilidad pública en contexto anónimo (`0` cookies) y desde otra zona horaria (`America/Mexico_City`, `UTC-6`): **debe descontar horarios `confirmed`** (`RN-01`) y mostrar/explicitar la zona horaria (`#35`) | `story.md` · Escenario 3 / Sesión UI (`Esc. 5`) + API (`B1`, `B2`) / `SCRUM-30` | Ejecutado, FAIL (`SCRUM-30`: RLS `SELECT` `anon` deja visibles todos los slots ocupados con `x-vercel-cache: MISS` y etiquetas fijas `UTC-3` sin leyenda) |
| 3 | Concurrencia / API | Dos solicitudes estrictamente simultáneas (`Promise.all`) a `POST /api/public/appointments` sobre el mismo horario: exactamente `1×201` y `1×409` sin doble reserva ni `500` | `story.md` · Escenario 2 / Sesión UI (`Esc. 6`) + API (`N1`) | No ejecutado |
| 4 | DB / Seguridad | Auditoría SQL de política RLS `SELECT` para `anon` en `public.appointments` (`Q2`), detección de turnos solapados (`Q10`) y ausencia de constraint `EXCLUDE USING gist` (`Q6`) | Sesión DB (`Q2`, `Q6`, `Q10`) | No ejecutado |

## Huecos de Cobertura

* **Concurrencia estrictamente simultánea (`story.md` · Escenario 2 / `N1`):** no ejecutada en Producción (y `system-design.md` §5 advierte explícitamente que no existe transacción atómica ni constraint de exclusión en PostgreSQL, por lo que es un riesgo alto latente).
* **Auditoría SQL (`Q2`, `Q6`, `Q10`):** pendiente de acceso de solo lectura a Supabase.
* **Recarga automática de grilla tras `409 SLOT_OCCUPIED`:** pendiente de definir con Producto si reemplaza el botón `"Cambiar horario"`.

## Descartados

* Ninguno *(todos los casos de `SCRUM-16` protegen contra dobles reservas y desfases de zona horaria).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-16` | Escenario 1 (`409 SLOT_OCCUPIED` en `B8` y conservación de datos) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-16` | Escenario 2 (slots ocupados visibles en `anon` / `America/Mexico_City` y etiquetas `UTC-3` sin leyenda) | `SCRUM-30` | `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md` |
| `SCRUM-16` | Escenario 3 (concurrencia simultánea `N1`) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-16` | Escenario 4 (auditoría SQL `Q2`, `Q6`, `Q10`) | `SCRUM-30` | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Pruebas de carrera concurrente (`Promise.all` / k6):** prohibidas en Producción sin entorno aislado y sin transacción atómica.
* **Auditoría SQL (`Q2`, `Q6`, `Q10`):** requiere rol de solo lectura en Supabase.
