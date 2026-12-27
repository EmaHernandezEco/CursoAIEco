# Bug: [Bloqueos de Tiempo] El sistema permite crear y persistir bloqueos en fechas completamente pasadas

**ID:** SCRUM-24
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Media
**Prioridad:** Media

## Descripción
En `/dashboard/availability` (sección "Bloqueos de Tiempo"), tanto el formulario UI como el endpoint `POST /api/availability/blocks` permiten crear y persistir bloqueos en fechas completamente pasadas (p. ej., `10/01/2025`, casi dos años antes de la fecha actual), mostrándolos en `"Bloqueos Activos"`.

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Navegar a `/dashboard/availability`.
3. En la sección `"Bloqueos de Tiempo"`, completar `Fecha Inicio`: `10/01/2025`, `Hora Inicio`: `09:00`, `Fecha Fin`: `10/01/2025`, `Hora Fin`: `11:00` y `Motivo (Opcional)`: `QA fecha pasada 2025`.
4. Hacer clic en `"Crear Bloqueo"`.

## Resultados
* **Esperado:** El sistema debería impedir o advertir la creación de bloqueos en fechas completamente pasadas — según `.context/testing/inspections/inspeccion-SCRUM-11.md` · Escenario 3 y Preguntas abiertas *(regla formal de fechas pasadas pendiente de confirmación con Producto)*.
* **Real:** Los inputs `Fecha Inicio` y `Fecha Fin` carecen de atributo `min` (`min=""`), `POST /api/availability/blocks` devolvió HTTP `200 OK` (`id: 92d2be72-cc3c-493e-9b15-b0b873e63961`) y el bloqueo se listó en `"Bloqueos Activos"` como `10/1/25, 9:00 a. m. - 10/1/25, 11:00 a. m.` *(eliminado al concluir el escenario)*.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png`
* `.context/testing/exploratory/ui/evidence/bloqueos-horarios-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenario 4: Creación de bloqueo en fecha completamente pasada (`10/01/2025`) | `SCRUM-24` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`), `professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`, rango `2025-01-10T12:00:00.000Z`–`14:00:00.000Z` (eliminado tras la prueba)
* **IDs de traza:** `x-vercel-id`: `gru1::iad1::k74m4-1798090485832-242b5c3044d0` / `correlationId`: no emitido
