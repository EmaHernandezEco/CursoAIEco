# Bug: [Disponibilidad Pública] Horario recién reservado sigue visible desde America/Mexico_City y las horas se muestran fijas en UTC-3 sin indicar huso (#35)

**ID:** SCRUM-30
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Crítica
**Prioridad:** Alta

## Descripción
Instantes después de confirmar una reserva para `2026-12-31 16:00` (`19:00Z`), una consulta desde un contexto limpio configurado en `America/Mexico_City` (`UTC-6`) recibió `x-vercel-cache: MISS` (`age: 0`) pero continuó mostrando los 8 horarios del día incluyendo el slot `16:00` ya ocupado. Además, la interfaz pública renderiza etiquetas horarias fijas en `UTC-3` sin indicar ninguna zona horaria, reproduciendo la confusión documentada en el ticket `#35`.

## Pasos para Reproducir
1. En `https://cita-ai.vercel.app/qa-curso-eco-2026-147`, reservar `2026-12-31 16:00` (`id: ac4963ac-7560-489f-a008-19f603709c24`, `start_time: 2026-12-31T19:00:00+00:00`).
2. Abrir un contexto limpio de navegador con zona horaria `America/Mexico_City` (`UTC-6`).
3. Navegar a `https://cita-ai.vercel.app/qa-curso-eco-2026-147` y seleccionar `2026-12-31`.
4. Inspeccionar la respuesta HTTP y cabeceras de `GET /api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=2026-12-31` y las etiquetas mostradas en pantalla.

## Resultados
* **Esperado:** Un horario recién reservado debe desaparecer inmediatamente de `GET /api/public/availability` para prevenir intentos de doble reserva (`RN-01`), y la interfaz debe presentar los horarios con zona horaria explícita y consistente — según `.context/architecture/prd.md` · §3 Feature 4 y §5 (`RN-01`) y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#35`.
* **Real:** Aun con `cache-control: public, max-age=0, must-revalidate`, `x-vercel-cache: MISS` y `age: 0`, el endpoint devolvió los 8 horarios (`09:00`–`16:00`) incluyendo el `16:00` ya reservado, y las etiquetas permanecieron fijas en `UTC-3` sin leyenda de zona horaria.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-zona-horaria-mexico-cache-fail.png`
* `.context/testing/exploratory/ui/evidence/portal-publico-reservas-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-16` | Escenario 5: Consulta en `America/Mexico_City` (`UTC-6`) inmediatamente tras reservar `2026-12-31 16:00` (`19:00Z`) + inspección de caché (`#35`) | `SCRUM-30` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-zona-horaria-mexico-cache-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* **Datos de prueba usados:** `slug: qa-curso-eco-2026-147` (`professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`), `appointment_id: ac4963ac-7560-489f-a008-19f603709c24`, contexto Playwright `America/Mexico_City`
* **IDs de traza:** `x-vercel-id: gru1::iad1::4rp2z-1798331223834-4e0ef6acc8f1` (GET México); `gru1::iad1::2bzvb-1798331218276-e1ffc438cc57` (POST reserva)
