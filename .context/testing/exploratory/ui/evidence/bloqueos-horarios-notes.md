# Notas de Sesión Exploratoria UI: `bloqueos-horarios` (`SCRUM-11`)

**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/dashboard/availability`)
**Cuenta de prueba:** `qa-eco-20261223@mailinator.com` (`.env`)

## Inspección DOM y Atributos del Formulario `"Bloqueos de Tiempo"`

* `Fecha Inicio`: `<input type="date" required>` — sin `min` ni `max` (`min: ""`, `max: ""`).
* `Fecha Fin`: `<input type="date" required>` — sin `min` ni `max` (`min: ""`, `max: ""`).
* `Hora Inicio` / `Hora Fin`: valores por defecto `09:00` y `17:00`, `required`.
* `Motivo (Opcional)`: `<input type="text">` — `required: false`, `maxLength: -1` (sin tope de caracteres).
* Botón eliminar en `"Bloqueos Activos"`: `<button>` solo con ícono SVG de papelera, sin `aria-label` ni texto oculto para lectores de pantalla.
* Enlace de navegación activo `"Disponibilidad"`: renderizado con `href=""`.

## Bitácora Técnica y Observaciones de Red

1. **Validaciones en cliente (`Escenarios 1, 2 y 3`):**
   * Campos vacíos: validación nativa HTML5 (`Completa este campo`). `0` peticiones a `/api/availability/blocks`.
   * Rango igual (`10:00` a `10:00`) e invertido (`15:00` a `14:00`): el frontend intercepta antes de `fetch` y muestra el texto rojo `"La fecha de fin debe ser posterior a la de inicio"`. `0` peticiones a `/api/availability/blocks`.
   * **Implicación para Capa 2 (API):** No hay evidencia todavía de que el backend rechace `end_time <= start_time` si un cliente llama directamente al endpoint.
2. **Fecha pasada (`Escenario 4` — FAIL):**
   * Payload enviado en UTC (navegador en UTC-3 → `09:00–11:00` enviado como `12:00Z–14:00Z`):
     `{"start_time":"2025-01-10T12:00:00.000Z","end_time":"2025-01-10T14:00:00.000Z","reason":"QA fecha pasada 2025"}`
   * Respuesta `POST /api/availability/blocks`: `200 OK`, `id: 92d2be72-cc3c-493e-9b15-b0b873e63961`, `professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`.
   * Se mostró en `"Bloqueos Activos"` como `10/1/25, 9:00 a. m. - 10/1/25, 11:00 a. m.`. Eliminado inmediatamente (`DELETE`, `200 OK`, `{"success":true}`).
3. **Goldilocks + XSS (`Escenario 5` — FAIL visual/validación, PASS XSS):**
   * Se ingresaron 260 caracteres comenzando con `<img src=x onerror=alert('xss')> <script>alert(1)</script> ñáéíóú & "comillas" 🚀 ` seguidos de `A` repetidas sin espacios.
   * No se disparó ningún `alert` ni error de consola (React escapó HTML correctamente).
   * `POST /api/availability/blocks` devolvió `200 OK` (`id: 403e0faf-b6bf-4e2d-bb61-ff908a9b42ae`).
   * El texto sin espacios desbordó la tarjeta de `"Bloqueos Activos"` hacia la derecha sobre la columna de `"Horario Semanal Recurrente"` y extendió el scroll horizontal de la página entera, alejando el botón de borrado hasta el borde derecho externo. Eliminado inmediatamente (`DELETE`, `200 OK`).
4. **Super User (`Escenario 6` — PASS):**
   * Dos clics rápidos consecutivos produjeron exactamente 1 `POST /api/availability/blocks` (`200 OK`, `id: 694e5b27-ccc3-426b-b878-6143f329b2a9`) y 1 sola tarjeta en `"Bloqueos Activos"`.
5. **Cancelar `confirm` + *Back Button* (`Escenario 7` — PASS):**
   * Diálogo nativo: `"¿Estás seguro de eliminar este bloqueo?"`. Al cancelar (`dismiss`), no hubo llamada `DELETE` y la tarjeta permaneció.
   * Navegación a `/dashboard` y `history.back()` mantuvo la lista íntegra.
   * En la limpieza posterior se observó que repetir `DELETE /api/availability/blocks?id=694e5b27-ccc3-426b-b878-6143f329b2a9` tras ya haberlo borrado volvió a devolver `200 OK` (`{"success":true}`) en vez de `404`.
6. **Consola del navegador:** `0` errores y `0` warnings durante toda la sesión en `/dashboard/availability`.

## Verificación de Limpieza Final (Teardown)

Al finalizar la sesión, `"Bloqueos Activos"` contiene únicamente el bloqueo preexistente `"Vacaciones sobre turno confirmado"` (`24/12/26, 9:00 a. m. - 24/12/26, 11:00 a. m.`). No quedaron registros residuales de esta sesión en Producción.
