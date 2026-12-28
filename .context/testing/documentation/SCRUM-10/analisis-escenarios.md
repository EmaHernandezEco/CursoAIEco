# Análisis de Escenarios: Disponibilidad recurrente y duración de turnos (`SCRUM-10`)

**Historia:** `SCRUM-10` (Epic `SCRUM-6`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Guardado de duración estándar válida (`PUT /api/professionals/settings` → `200`, `"Duración actualizada"`) y reflejo en grilla de slots públicos | `story.md` · Escenario 1 *(verificado 24/12)* | No ejecutado *(en sesión 26/12)* |
| 2 | E2E | Guardado de disponibilidad recurrente (`POST /api/availability/rules` → `200`) con reemplazo completo de reglas y generación de slots en `/<slug>` | `story.md` · Escenario 2 / Sesión API (restauración `L–V 09:00–17:00` → `8` slots) | Ejecutado, PASS |
| 3 | Funcional | Rechazo en cliente de bloques horarios superpuestos en el mismo día (`"Horarios superpuestos en Jueves"`) | `story.md` · Escenario 3 *(verificado 24/12)* | No ejecutado *(en sesión 26/12)* |
| 4 | Funcional | Rechazo en cliente de rango invertido aislado (`15:00–12:00`) y cruce de medianoche (`22:00–02:00`) en Sábado (`"La hora de inicio debe ser anterior a la de fin en Sábado"`, `0` llamadas HTTP) | `story.md` · Escenario 4 / Sesión UI (`Esc. 2`, `Esc. 3`) | Ejecutado, PASS |
| 5 | Seguridad / API | Rechazo `401 Unauthorized` en `POST /api/availability/rules` y `PUT /api/professionals/settings` sin sesión, y `405` en `GET /api/availability/rules` | Sesión API (`A6`, `A7`, `C4`) | Ejecutado, PASS |
| 6 | API / Validación | `PUT /api/professionals/settings` rechaza duración inválida (`appointment_duration_minutes: -10`) con `400 {"error":"Duración inválida"}` | `story.md` · Escenario 5 / Sesión API (`C9`) | Ejecutado, PASS |
| 7 | API / Integridad | `POST /api/availability/rules` debe ejecutar reemplazo en transacción atómica e inyectar `professional_id` en servidor sin borrar reglas previas ni filtrar error RLS `500` | Sesión API (`C8`) / `SCRUM-39` | Ejecutado, FAIL (`SCRUM-39`: `500` RLS dejó agenda vacía `[]`) |
| 8 | API / Validación | `POST /api/availability/rules` directo con rango invertido (`15:00–12:00`) debe rechazarse con `400 Bad Request` | `story.md` · Escenario 4 / Sesión API (`C8b`) / `SCRUM-39` | Ejecutado, FAIL (`SCRUM-39`: aceptó y persistió con `200`) |
| 9 | API / Validación | `POST /api/availability/rules` directo con bloques superpuestos o `day_of_week` fuera de `0..6` debe rechazarse con `400` | `story.md` · Escenario 3 | Nunca se probó *(vía API directa)* |
| 10 | Regla de negocio | Impacto sobre turnos futuros ya confirmados al reducir franja horaria o cambiar la duración estándar | `story.md` · Preguntas abiertas | Nunca se probó |
| 11 | DB / Integridad | Verificación SQL de reglas restauradas (`L–V`), políticas RLS y existencia de `CHECK (start_time < end_time)` en `public.availability_rules` | Sesión DB (`Q3`, `Q4`) | No ejecutado |

## Huecos de Cobertura

* **Validación backend directa de superposición de bloques y `day_of_week` inválido en `POST /api/availability/rules`:** solo se probó en UI (cliente); falta prueba directa vía API.
* **Impacto en turnos futuros ya confirmados al reducir disponibilidad o cambiar duración:** sin definición de producto ni ejecución en vivo.
* **Duración `0`, `null` o valores fuera del desplegable (`50` min) en `PUT /api/professionals/settings`:** solo se probó `-10`; falta comprobar `0` y `50`.
* **Auditoría SQL (`Q3`, `Q4`):** pendiente de acceso de solo lectura a Supabase.

## Descartados

* Ninguno *(todas las pruebas realizadas cubren reglas críticas de disponibilidad e integridad).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-10` | Escenario 4 (rechazo cliente de rango invertido y cruce de medianoche) | — | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-10` | Escenarios 2, 5 y 6 (restauración, `401`/`405`, rechazo `400` de duración negativa) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-10` | Escenarios 7 y 8 (`POST /api/availability/rules` no transaccional `500` RLS + persistencia `200` de rango invertido) | `SCRUM-39` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-10` | Escenario 11 (auditoría SQL `Q3`, `Q4`) | `SCRUM-39` | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Aislamiento multi-profesional en `POST /api/availability/rules` y `PUT /api/professionals/settings` (`N3`):** requiere segunda cuenta en entorno aislado.
* **Auditoría SQL `Q3`/`Q4`:** requiere rol de solo lectura en Supabase.
