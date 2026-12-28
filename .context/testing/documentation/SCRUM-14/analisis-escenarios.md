# Análisis de Escenarios: Consulta de disponibilidad en el portal público (`SCRUM-14`)

**Historia:** `SCRUM-14` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Consulta pública de disponibilidad sin sesión en `/<slug>` (`GET /api/public/availability`) mostrando horarios disponibles sin marketplace ni login | `story.md` · Escenario 1 / Sesión UI + API (`B1`) | Ejecutado, PASS *(latencia `1171 ms` > `500 ms` y ver fallo de slots ocupados en `SCRUM-30`)* |
| 2 | Regla de negocio | Exclusión obligatoria de fechas y horarios pasados (`RN-03`) tanto en selector UI como en `GET /api/public/availability?date=2025-12-18` | `story.md` · Escenario 2 / Sesión UI (`Esc. 1`) + API (`B2`) / `SCRUM-29` | Ejecutado, FAIL (`SCRUM-29`: devolvió 8 slots `09:00–16:00` en `2025-12-18`) |
| 3 | Regla de negocio | Límite de anticipación máxima (`max`) en selector de fecha y backend para evitar reservas a un año vista (`2027-12-23`, `#63`) y feedback visual de `"Compartir perfil"` | `story.md` · Escenario 3 / Sesión UI (`Esc. 2`) / `SCRUM-35` | Ejecutado, FAIL (`SCRUM-35`: `max=""` ofreció 8 slots en `2027-12-23` y `"Compartir perfil"` sin feedback) |
| 4 | API / Validación | Manejo de parámetros faltantes, `professionalId` inválido (`invalid-id`) y fecha malformada (`9999-99-99`) devolviendo `400` en JSON en español sin `500` | Sesión API (`B3`, `B4`, `B5`) / `SCRUM-41` | Ejecutado, FAIL (`SCRUM-41`: `500` vacío en `9999-99-99`, `200 []` con UUID inválido y error en inglés) |
| 5 | Funcional / Estado vacío | Día sin disponibilidad configurada (p. ej. Sábado `2026-12-26`) muestra `"No hay horarios disponibles para este día."` | `story.md` · Escenario 4 / Sesión UI (`portal-publico-reservas-notes.md`) | Ejecutado, PASS |
| 6 | Caso borde | Acceso a `slug` inexistente devuelve HTTP `404` controlado (personalización en español pendiente frente a `"404 This page could not be found."`) | `story.md` · Escenario 4 *(observado 24/12)* | No ejecutado *(en sesión 26/12)* |
| 7 | Compatibilidad móvil | Visualización y selección táctil de horarios en viewport móvil (`390x844`) sin desborde horizontal | `story.md` · Escenario 5 *(observado 24/12 en emulación)* | No ejecutado *(en dispositivos móviles reales)* |
| 8 | Rendimiento | Latencia de `GET /api/public/availability` bajo objetivo `< 500 ms` | Sesión API (`B1`: `1171 ms`, `B4`: `591 ms`) | Ejecutado, FAIL *(umbral `< 500 ms` superado)* |

## Huecos de Cobertura

* **Profesional con `0` reglas en `availability_rules` (estado sin horarios configurados):** en UI se vio un día sin atención (Sábado), pero no una cuenta profesional recién creada sin ninguna regla configurada.
* **Dispositivos móviles reales (iOS Safari / Android Chrome):** solo se validó en viewport emulado de escritorio.
* **Decisión de Producto pendiente sobre horizonte máximo (`#63`) y selector diario vs. vista semanal.**

## Descartados

* Ninguno *(todos los casos de `SCRUM-14` son reglas de negocio críticas, contrato API o experiencia pública de entrada).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | Escenarios 1, 5 y 8 (consulta pública, estado día sin atención y latencia) | — | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-14` | Escenario 2 (fecha pasada `2025-12-18` ofreciendo 8 slots — `RN-03`) | `SCRUM-29` | `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md` |
| `SCRUM-14` | Escenario 3 (horizonte `2027-12-23` `#63` y `"Compartir perfil"` sin feedback) | `SCRUM-35` | `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md` |
| `SCRUM-14` | Escenario 4 (`500` vacío en `9999-99-99`, `200 []` con UUID malformado y error inglés) | `SCRUM-41` | `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md` |
| `SCRUM-14` | Escenarios 6 y 7 (`slug` inexistente 404 y móvil real) | — | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-14-consulta-disponibilidad-publica/story.md` |

## Sin cobertura

* **Pruebas en navegadores/dispositivos móviles reales:** falta matriz oficial de compatibilidad (`environments.md`).
* **Pruebas de carga de cálculo de slots al vuelo:** prohibidas en Producción (`system-design.md` §6).
