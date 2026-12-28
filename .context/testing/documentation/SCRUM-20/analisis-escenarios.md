# Análisis de Escenarios: Listado y carga manual de clientes (`SCRUM-20`)

**Historia:** `SCRUM-20` (Epic `SCRUM-9`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E / API | Consulta del listado de clientes propios en `/dashboard/clients` y `GET /api/clients` (`200`) mostrando nombre, correo, iniciales y botón `"Contactar"` | `story.md` · Escenario 1 / Sesión UI (`Esc. 4`) + API (`C2`) | Ejecutado, PASS |
| 2 | Seguridad / API | `GET /api/clients` sin sesión rechaza con `401 Unauthorized` | Sesión API (`A2`) | Ejecutado, PASS |
| 3 | Funcional / Accesibilidad | Botón `"+ Nuevo Cliente"` en `/dashboard/clients` debe habilitar alta manual (o exponer `disabled`/`aria-disabled` y explicación) y corregir plural `"1 clientes registrados"` (`#50`) | `story.md` · Escenario 2 / Sesión UI (`Esc. 4`) / `SCRUM-33` | Ejecutado, FAIL (`SCRUM-33`: stub solo CSS `opacity-50 cursor-not-allowed`, sin acción ni accesibilidad) |
| 4 | Funcional | Estado vacío de cartera de clientes (`0 clientes registrados` + `"Aún no tienes clientes"`) en cuenta nueva sin reservas | `story.md` · Escenario 5 *(texto observado en vista sin sesión; pendiente verificar autenticado con 0 clientes)* | No ejecutado *(autenticado)* |
| 5 | Seguridad / RLS | Aislamiento multi-profesional en `/dashboard/clients` y `GET /api/clients` impidiendo ver clientes exclusivos de otro profesional pese a `clients.email` único global | `story.md` · Escenario 1 / Sesión UI (`Esc. 7`) + API (`N3`) | No ejecutado |
| 6 | Regla de negocio | Bloqueo de carga manual de cliente #11 al alcanzar el límite de 10 clientes únicos del plan gratuito (`#50`) | `story.md` · Escenario 3 / Sesión API (`N4`) | Nunca se probó *(bloqueado por `SCRUM-33` y restricción de Producción)* |
| 7 | Validación | Validación de campos vacíos, correo inválido y correo duplicado en el formulario de carga manual de cliente | `story.md` · Escenario 4 | Nunca se probó *(bloqueado por `SCRUM-33`)* |
| 8 | DB / Seguridad | Auditoría SQL de políticas RLS en `public.clients` (`Q8`), conteo de clientes únicos (`Q9`) e índices (`Q11`) | Sesión DB (`Q8`, `Q9`, `Q11`) | No ejecutado |

## Huecos de Cobertura

* **Carga manual completa de clientes (`story.md` · Escenarios 2, 3 y 4):** totalmente bloqueada en Producción porque `"+ Nuevo Cliente"` es un stub inoperativo (`SCRUM-33`) y no existe endpoint `POST` documentado.
* **Aislamiento RLS multi-profesional (`Esc. 7`, `N3`):** nunca ejecutado por ausencia de segunda cuenta en entorno aislado (riesgo elevado dado `clients.email` único global).
* **Estado vacío autenticado (`Escenario 5`) y comportamiento del botón `"Contactar"`:** no cubiertos en sesión autenticada.
* **Auditoría SQL (`Q8`, `Q9`, `Q11`):** pendiente de rol de solo lectura en Supabase.

## Descartados

* Ninguno *(todos los casos de `SCRUM-20` corresponden a listado, carga manual `#50`, límite gratuito o aislamiento RLS).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | Escenarios 1 y 2 (`GET /api/clients` `401` sin auth / `200` autenticado y listado UI) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-20` | Escenario 3 (botón `"+ Nuevo Cliente"` inoperativo sin `disabled`/`aria-disabled` y `"1 clientes registrados"`) | `SCRUM-33` | `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` |
| `SCRUM-20` | Escenarios 4–8 (estado vacío autenticado, RLS multi-profesional, carga manual #11, validaciones y SQL `Q8`/`Q9`/`Q11`) | `SCRUM-33` *(bloquea carga manual)* | `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` |

## Sin cobertura

* **Escenarios de carga manual y límite de 10 clientes (`SCRUM-20` Escenarios 2–4, `N4`):** bloqueados por `SCRUM-33` y por prohibición de alta masiva (`>= 10` clientes) en Producción.
* **Aislamiento RLS multi-profesional (`N3`) y auditoría SQL (`Q8`, `Q9`, `Q11`):** requieren entorno aislado y acceso de solo lectura a Supabase.
