# Plan de Pruebas: Página pública y auto-reserva del cliente

**Epic:** SCRUM-7 (`SCRUM-14`, `SCRUM-15`, `SCRUM-16` — **3/3 verificadas en vivo e inspeccionadas Shift-Left**)
**Fecha:** 24/12/2026 *(actualizado con verificaciones en vivo e inspecciones Shift-Left de `SCRUM-14`, `SCRUM-15` y `SCRUM-16`)*

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Disponibilidad obsoleta/cacheada y desfasaje de zona horaria (`#35`, `RN-01` — `SCRUM-16`):** confirmado en Producción el 24/12/2026 que al abrir `/qa-curso-eco-2026-147` en `America/Mexico_City` (`UTC-6`) instantes después de reservar `14:00` (`17:00Z`), `GET /api/public/availability` mostró etiquetas fijas en `UTC-3` sin ninguna leyenda de huso **y volvió a listar `14:00` ya ocupado como disponible** (`inspeccion-SCRUM-16.md`). | 5 | 5 | 25 (Crítico) | Inspeccionar cabeceras `Cache-Control`/`x-vercel-cache` en Capa API (`exploratory-api-test.md`), exigir `no-store` en `GET /api/public/availability`, pruebas E2E multi-`timezoneId` y decisión de Producto sobre conversión o etiquetado de huso horario. |
| R2 | **Incumplimiento de `RN-03` en backend (slots ofrecidos en fechas pasadas — `SCRUM-14`):** confirmado el 24/12/2026 que `GET /api/public/availability?professionalId=...&date=2025-12-18` devuelve HTTP `200 OK` ofreciendo 8 slots `09:00`–`16:00` como disponibles (solo existe atributo HTML `min` en cliente) (`inspeccion-SCRUM-14.md`). | 5 | 4 | 20 (Crítico) | Pruebas directas en Capa API sobre `GET /api/public/availability` y `POST /api/public/appointments` con fechas pasadas (`2025-12-18`) para comprobar si también se puede crear una reserva en el pasado, y exigir validación en servidor. |
| R3 | **Dobles reservas por condición de carrera sin transacción atómica (`#33` — `SCRUM-16`):** aunque la colisión secuencial sí devolvió `409 SLOT_OCCUPIED`, `04-notas-tecnicas.md` confirma que `POST /api/public/appointments` carece de transacción/constraint atómico en PostgreSQL. | 4 | 5 | 20 (Crítico) | Pruebas automatizadas de concurrencia (solicitudes `POST` simultáneas con **k6** o `Promise.all` en entorno aislado) y verificación de restricción/función atómica en PostgreSQL. |
| R4 | **Abuso/spam, falta de límites `maxLength` y falsa promesa de correo en `/booking/success` (`SCRUM-15`):** `POST /api/public/appointments` no tiene rate limiting, ambos inputs (`Nombre Completo`, `Correo Electrónico`) tienen `maxLength: -1` y `/booking/success` anuncia un email con link de cancelación que hoy no llega (`inspeccion-SCRUM-15.md`). | 4 | 4 | 16 (Alto) | Pruebas de resiliencia de doble clic, validaciones *Goldilocks*/XSS en formulario público, ráfaga controlada en entorno aislado y resolución del envío de correos transaccionales. |
| R5 | **Reservas sin tope futuro (`#63`), selector diario vs. semanal, `404` en inglés y reservas para terceros (`#40`):** confirmado el 24/12/2026 que `input[type="date"]` tiene `max=""` ofreciendo `2027-12-23`, que `/<slug>` no tiene vista semanal y que `slug` inexistente muestra `"404 This page could not be found."`; además `clients.email` es único global (`inspeccion-SCRUM-14.md`, `inspeccion-SCRUM-15.md`). | 4 | 3 | 12 (Alto) | Pruebas de límites de fecha (+1 año, hoy, pasado), pruebas de integración con el mismo correo y distinto nombre (`#40`), y definición con Producto de tope `N` días y localización de `404`. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados**; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Cálculo de slots públicos excluyendo horarios pasados (`RN-03`), fechas más allá del horizonte máximo (`#63`), turnos `confirmed` y `time_blocks`.
  * Validación de payloads de reserva (longitudes máximas, formato de correo, `start_time` futuro) y conversión/formateo de zonas horarias.
* **Integración** *(herramienta sugerida: **Postman / Newman** + script de concurrencia / **k6** — hipótesis)*:
  * `GET /api/public/availability?professionalId=<id>&date=<YYYY-MM-DD>`: verificación de frescura sin caché (`Cache-Control: no-store`), rechazo/vacío para fechas pasadas (`2025-12-18`, `RN-03`) y futuras más allá del tope (`2027-12-23`, `#63`), `professionalId` inexistente y profesional sin reglas.
  * `POST /api/public/appointments`: creación exitosa (`201`, `889 ms` observado), rechazo `400` para horario pasado (`RN-03`), rechazo `409` (`code: "SLOT_OCCUPIED"`) ante slot ocupado (`RN-02`), reutilización de `client_id` existente por `clients.email` (y efecto sobre `clients.name` con nombre distinto), y 2–10 peticiones simultáneas en entorno aislado.
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Acceso sin sesión a `https://cita-ai.vercel.app/<slug>`, validaciones de formulario (vacío, `"sofia@"`, *Goldilocks* >200 chars, XSS), reserva completa y llegada a `/booking/success` (`SCRUM-14`, `SCRUM-15`).
  * Colisión `RN-02` con dos pestañas verificando `409 SLOT_OCCUPIED` (`"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro."`), conservación de nombre y correo y selección de nuevo horario tras `"Cambiar horario"` (`SCRUM-16`).
  * Pruebas multi-`timezoneId` (`America/Mexico_City`, `America/Santiago`, `America/Argentina/Buenos_Aires`) comprobando frescura inmediata del slot reservado y claridad de huso horario, más `slug` inexistente y viewport móvil `390×844` *(ya verificado sin desborde horizontal)*.

## 3. Pruebas No Funcionales
* **Seguridad**:
  * Verificar que `POST /api/public/appointments` no permita inyectar `status` arbitrario, modificar turnos ajenos ni consultar datos privados de `clients`/`appointments` sin sesión (RLS), y validar ausencia de XSS al guardar nombres con caracteres especiales.
  * Evaluar ausencia de rate limiting y saturación de agenda pública (solo en entorno aislado).
* **Performance y caché**:
  * No existen SLA aprobados (`prd.md` §5); se midió **`889 ms`** (24/12/2026) y `894 ms` (23/12/2026) en `POST /api/public/appointments` con envío síncrono de correo.
  * Auditar políticas de caché en `GET /api/public/availability` (causa sospechada de la reaparición del slot `14:00` ocupado) y medir concurrencia/p95 con **k6** en entorno aislado.
* **Compatibilidad móvil**:
  * En viewport `390×844` no se detectó desborde horizontal (`SCRUM-14`); queda pendiente definir la matriz oficial de dispositivos/navegadores (`prd.md` §5).

## 4. Necesidades de Entorno y Datos
> **Producción** (`https://cita-ai.vercel.app/`) es el único entorno activo en `environments.md`. Las validaciones acotadas sobre la cuenta descartable (`qa-curso-eco-2026-147`) y el cliente existente (`qa-cliente-20261223@mailinator.com`) ya permitieron verificar el flujo feliz y la colisión secuencial sin incrementar la cantidad de clientes, pero **no es seguro ejecutar concurrencia, ráfagas (rate limit) ni carga en Producción**.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado con PostgreSQL/Supabase dedicado para concurrencia y carga | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Profesional descartable (`qa-curso-eco-2026-147`) y cliente existente (`qa-cliente-20261223@mailinator.com`) para pruebas acotadas | Producción *(acotado, sin crear clientes masivos)* | **Sí (acotado)** | `.env`, `STORY-SCRUM-15/story.md` (mantiene `1` cliente sin acercarse al límite de 10) |
| Profesional sintético sin reglas en `availability_rules` para probar estado sin disponibilidad | Entorno aislado | **No** | `inspeccion-SCRUM-14.md` |
| Acceso de lectura a `appointments` y `clients` para verificar timestamps UTC, `clients.name` y ausencia de solapamientos | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 (QA sin acceso directo a DB) |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-7` y estado verificado de `SCRUM-14`..`SCRUM-16` | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/epic.md` y sus `story.md` |
| Inspecciones Shift-Left completas (incumplimiento `RN-03`, `#63` 2027, `409 SLOT_OCCUPIED`, caché/zona horaria en México, `maxLength: -1`, `404` inglés) | `.context/testing/inspections/inspeccion-SCRUM-14.md`, `inspeccion-SCRUM-15.md` e `inspeccion-SCRUM-16.md` |
| Ausencia de transacción atómica, ausencia de rate limiting, `clients.email` único global y mediciones no acordadas | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Incidentes `#33`, `#35`, `#41`, `#63` y `#40`; falta de validaciones especificadas | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md`; `.context/architecture/prd.md` · §4 y §5 |
| Entornos y falta de seed/acceso DB/reset | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Herramientas (Vitest/Jest, Postman/Newman, k6) y prueba de 2–10 peticiones simultáneas | **Hipótesis** — propuesta de estrategia QA sin documento que lo establezca |

## Contradicciones detectadas
* **Exclusión de horarios pasados (`RN-03`):** v0.3 §5.2 lo prohíbe, pero Producción devuelve 8 slots en `2025-12-18` vía `GET /api/public/availability`.
* **Cierre de `#35` (zonas horarias) y `RN-01`:** soporte daba por resuelto `#35`, pero en `America/Mexico_City` las etiquetas siguen fijas en `UTC-3` sin leyenda y se sirvió el slot `14:00` ya reservado como disponible.
* **Vista semanal vs. selector diario:** entrevistas y v0.3 §5.1 planteaban vista semanal; Producción usa `<input type="date">` por día.
* **Copy de colisión (`#41`):** v0.3 §5.2 decía `"¡Casi! Parece que alguien más..."`; Producción devuelve `409 SLOT_OCCUPIED` con `"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro."` y exige pulsar `"Cambiar horario"`.
* **Causa de `#33` y cifras de rendimiento:** ver `transcripcion-reunion-2026-05-19.md` y `prd.md` §5.

## Preguntas abiertas
* **Bloqueante inmediato (`SCRUM-16`):** ¿Por qué `GET /api/public/availability` volvió a ofrecer el slot `14:00` (`17:00Z`) recién reservado al abrirse desde `America/Mexico_City` (caché HTTP/Vercel Edge)?
* **Bloqueante inmediato (`SCRUM-14`/`SCRUM-15`):** ¿Cuándo se bloqueará `RN-03` (fechas pasadas) en el backend `GET /api/public/availability` y `POST /api/public/appointments`?
* ¿Se convertirán los horarios a la zona horaria del visitante o se mostrará una leyenda explícita del huso del profesional, y se mantendrá el selector diario?
* ¿Cuál será el tope de anticipación máxima (`#63`), los límites `maxLength` del formulario público, la pantalla `404` en español y el tratamiento de reservas para terceros (`#40`)?
* ¿Cuándo se dispondrá de entorno aislado y transacción atómica en PostgreSQL para validar concurrencia y rate limiting?
