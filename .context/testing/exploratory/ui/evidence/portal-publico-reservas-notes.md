# Notas de Sesión Exploratoria UI: `portal-publico-reservas` (`SCRUM-14`, `SCRUM-15`, `SCRUM-16`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/qa-curso-eco-2026-147`)

## Hallazgos Técnicos Clave

1. **`RN-03` roto de punta a punta:**
   * `GET /api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=2025-12-18` devolvió `200` con 8 slots (`09:00`–`16:00`).
   * `POST /api/public/appointments` con ese slot de `2025-12-18T12:00:00Z` devolvió **`201 Created`** (`id: bc2cccca-830a-4015-acc1-519d5ae3c17b`, `status: "confirmed"`) y redirigió a `/booking/success`.
2. **Validaciones positivas en `POST /api/public/appointments`:**
   * `"     "` (solo espacios en `"Nombre Completo"`) fue correctamente rechazado en backend con HTTP `400`: `{"error":"Completa todos los campos obligatorios."}`.
   * Doble clic rápido en `"Confirmar Reserva"` bloqueó el segundo clic (`postCount: 1`), y *Back Button* desde `/booking/success` devolvió a `/qa-curso-eco-2026-147` limpio.
3. **Anomalía crítica en `GET /api/public/availability` desde `America/Mexico_City`:**
   * Cabeceras observadas: `cache-control: public, max-age=0, must-revalidate`, `x-vercel-cache: MISS`, `age: 0`.
   * Pese a ser `MISS` en el Edge de Vercel, la consulta para `date=2026-12-31` devolvió `["09:00","10:00","11:00","12:00","13:00","14:00","15:00","16:00"]` inmediatamente después de haberse confirmado `16:00` (`2026-12-31T19:00:00Z`).
   * **Hipótesis técnica a validar en API/DB:** posible desfase en el rango horario `gte`/`lte` de la consulta en el servidor cuando `start_time` (`19:00Z`) cae cerca del límite UTC, o caché interno del `fetch`/Data Cache de Next.js App Router (o `America/Mexico_City` recibiendo un día/offset distinto en el filtro). Además, las etiquetas `label` salen siempre en `UTC-3` sin aclaración de zona horaria.
4. **Estado vacío de día sin atención:** al abrir un sábado (`2026-12-26`), la página muestra `"No hay horarios disponibles para este día."` (texto literal capturado).
