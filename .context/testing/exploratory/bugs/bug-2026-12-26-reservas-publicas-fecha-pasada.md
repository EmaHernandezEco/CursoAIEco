# Bug: [Reservas Públicas] El portal y la API permiten consultar y confirmar reservas en fechas pasadas (RN-03)

**ID:** SCRUM-29
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Tanto `GET /api/public/availability` como `POST /api/public/appointments` carecen de validación en servidor contra fechas y horarios pasados, permitiendo consultar disponibilidad y confirmar reservas de hace más de un año en estado `confirmed` e incumpliendo directamente la regla de negocio `RN-03`.

## Pasos para Reproducir
1. Abrir el portal público del profesional descartable `https://cita-ai.vercel.app/qa-curso-eco-2026-147` sin iniciar sesión.
2. Ingresar una fecha pasada en el selector `input[type="date"]` (p. ej. `2025-12-18`).
3. Confirmar que `GET /api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=2025-12-18` devuelve HTTP `200` con 8 horarios (`09:00`–`16:00`).
4. Seleccionar `09:00`, completar el formulario con el cliente descartable `QA Cliente Eco` (`qa-cliente-20261223@mailinator.com`) y pulsar `"Confirmar Reserva"`.

## Resultados
* **Esperado:** El sistema no debe ofrecer horarios ni permitir confirmar reservas en fechas u horas pasadas, rechazando la petición con error de validación (`400`) — según `.context/architecture/prd.md` · §5 Reglas de Negocio (`RN-03`).
* **Real:** `GET /api/public/availability` devolvió 8 horarios disponibles para `2025-12-18` y `POST /api/public/appointments` respondió HTTP `201 Created` (`id: bc2cccca-830a-4015-acc1-519d5ae3c17b`, `status: "confirmed"`, `start_time: 2025-12-18T12:00:00Z`), redirigiendo a `/booking/success`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-reserva-fecha-pasada-fail.png`
* `.context/testing/exploratory/ui/evidence/portal-publico-reservas-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14`, `SCRUM-15` | Escenario 1: Intento de reservar un horario en fecha pasada (`2025-12-18 09:00` — `RN-03`) | `SCRUM-29` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-reserva-fecha-pasada-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* **Datos de prueba usados:** `slug: qa-curso-eco-2026-147` (`professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`), cliente descartable `qa-cliente-20261223@mailinator.com` (`client_id: 7ba7a486-ca6a-4697-b996-969b4c3fc80c`), `appointment_id: bc2cccca-830a-4015-acc1-519d5ae3c17b`
* **IDs de traza:** `x-vercel-id: gru1::iad1::js642-1798331201863-8aae45bb446c`
