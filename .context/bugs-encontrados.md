# Bugs encontrados hasta la Fase 6

Consolidado de todos los defectos detectados y reportados durante la Fase 6 (Testing Exploratorio en Producción sobre `https://cita-ai.vercel.app/`), clasificados por **nivel de prueba** y ordenados por **severidad de mayor a menor** (`Crítica` → `Alta` → `Media` → `Baja`) y prioridad. Todos los registros están sincronizados en Jira (`https://hernandezemanuel11.atlassian.net/`, proyecto `SCRUM`, tipo `Error`) y referencian su Epic, Story, vínculo en Jira, sesión de origen y reporte local.

**Fecha de actualización:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Total de bugs reportados en Jira (`Error`):** **20** (`SCRUM-24` a `SCRUM-43`)

## Resumen por nivel de prueba y severidad

| Nivel de prueba | Crítica | Alta | Media | Baja | Total | Estado de ejecución |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Pruebas de Humo (Smoke Test)** | 0 | 0 | 0 | 0 | **0** | Ejecutado (`PASSED`, 3/3) |
| **Nivel UI — Pruebas de Sistema / Interfaz (Capa 1)** | 6 | 2 | 3 | 3 | **14** | Ejecutado (4 sesiones UI, 12 historias verificadas) |
| **Nivel API — Pruebas de Integración / Contratos HTTP y Servicios (Capa 2)** | 3 | 1 | 2 | 0 | **6** | Ejecutado (31/35 casos + integración correo Resend; confirmó causa raíz de 3 bugs UI) |
| **Nivel Base de Datos — Persistencia y RLS (Capa 3)** | 0 | 0 | 0 | 0 | **0** | Bloqueado sin acceso directo de QA (12 consultas SQL diseñadas) |
| **Total general** | **9** | **3** | **5** | **3** | **20** | **100 % sincronizado con Jira (`SCRUM-24`–`SCRUM-43`)** |

---

## Nivel 0 — Pruebas de Humo (Smoke Test)

**Origen:** `.context/testing/exploratory/smoke/smoke-2026-12-24-produccion.md`

* Sin defectos detectados (`3/3` verificaciones `PASS`: disponibilidad de `/login`, autenticación básica y acceso a `/dashboard`).

---

## Nivel 1 — Pruebas de UI / Sistema (Capa 1)

**Origen:**
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`

### Severidad Crítica (6)

* **[SCRUM-26] [SCRUM-6 / SCRUM-11]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-11`)* — `[Bloqueos de Tiempo] Bloqueo sobre horario con turno confirmado se guarda y muestra sin advertencia ni gestión de conflicto (#52, #58)`.
  * **Resumen:** Un bloqueo creado sobre un rango con turnos `confirmed` se persiste y exhibe en silencio sin advertencia, indicador de conflicto ni flujo de cancelación/notificación.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-24-bloqueos-conflicto-turno-confirmado.md`

* **[SCRUM-28] [SCRUM-6 / SCRUM-13, SCRUM-12]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-13`, `Relates` `SCRUM-12`)* — `[Cancelación de Turnos] La cancelación de una cita devuelve HTTP 200 pero no persiste en base de datos ni libera el horario`.
  * **Resumen:** Al aceptar `"Cancelar"` en `/dashboard`, `POST /api/appointments/[id]/cancel` devuelve `200 {"success":true}`, pero `"Próxima Cita"` no se actualiza, la cita reaparece confirmada tras `F5` y el slot sigue bloqueado en `/<slug>`. *(Causa raíz confirmada en Capa API: política RLS `UPDATE` en `public.appointments` bloqueando silenciosamente al cliente autenticado.)*
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-cancelacion-no-persiste-falso-200.md`

* **[SCRUM-29] [SCRUM-7 / SCRUM-15, SCRUM-14]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-15`, `Relates` `SCRUM-14`)* — `[Reservas Públicas] El portal y la API permiten consultar y confirmar reservas en fechas pasadas (RN-03)`.
  * **Resumen:** Tanto `GET /api/public/availability` como `POST /api/public/appointments` aceptan fechas pasadas (`2025-12-18 09:00`), devolviendo `201 Created` (`status: "confirmed"`) y redirigiendo a `/booking/success`. *(Reconfirmado en Capa API.)*
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-reservas-publicas-fecha-pasada.md`

* **[SCRUM-30] [SCRUM-7 / SCRUM-16]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-16`)* — `[Disponibilidad Pública] Horario recién reservado sigue visible desde America/Mexico_City y las horas se muestran fijas en UTC-3 sin indicar huso (#35)`.
  * **Resumen:** Un turno recién confirmado (`2026-12-31 16:00`) siguió ofreciéndose como disponible en contexto limpio (`x-vercel-cache: MISS`), además de mostrar etiquetas fijas en `UTC-3` sin leyenda de huso horario. *(Causa raíz confirmada en Capa API: `GET /api/public/availability` consulta `public.appointments` con rol `anon` bloqueado por RLS `SELECT`.)*
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-disponibilidad-publica-zona-horaria-slot-ocupado.md`

* **[SCRUM-31] [SCRUM-1 / SCRUM-3]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-3`)* — `[Autenticación y Sesiones] Rutas privadas (/dashboard, /dashboard/availability, /dashboard/clients) responden HTTP 200 sin sesión en lugar de redirigir a /login (#69)`.
  * **Resumen:** En un navegador limpio (`0` cookies), las tres rutas del panel profesional responden HTTP `200` exponiendo pantallas y formularios internos (`middleware.ts` no redirige).
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-rutas-privadas-accesibles-sin-sesion.md`

* **[SCRUM-32] [SCRUM-1 / SCRUM-3]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-3`)* — `[Autenticación y Sesiones] Al cerrar sesión ("Salir") la aplicación permanece en /dashboard mostrando el slug del profesional incluso tras recargar (#69)`.
  * **Resumen:** Tras `POST .../auth/v1/logout?scope=global` (`204`), la aplicación no redirige a `/login`, mantiene visible el `slug` en pantalla y sigue sirviendo `/dashboard` (`200`) después de `F5`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-logout-no-redirige-expone-slug.md`

### Severidad Alta (2)

* **[SCRUM-25] [SCRUM-6 / SCRUM-11]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-11`)* — `[Bloqueos de Tiempo] Motivo largo sin espacios desborda el layout de Bloqueos Activos y desplaza el botón eliminar fuera del viewport`.
  * **Resumen:** `Motivo (Opcional)` no tiene `maxLength` ni envoltura de texto (`break-words`), rompiendo la grilla de `/dashboard/availability` y desplazando el botón eliminar fuera de pantalla con 260 caracteres continuos.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-24-bloqueos-motivo-desborde-layout.md`

* **[SCRUM-33] [SCRUM-9 / SCRUM-20]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-20`)* — `[Clientes] Botón "+ Nuevo Cliente" en /dashboard/clients es inoperativo, carece de disabled/aria-disabled y muestra plural incorrecto (#50)`.
  * **Resumen:** El control aplica únicamente CSS `opacity-50 cursor-not-allowed` con `disabled: false`, `aria-disabled: null`, sin tooltip ni acción al clic; además el contador muestra `"1 clientes registrados"`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-clientes-boton-nuevo-cliente-inoperativo.md`

### Severidad Media (3)

* **[SCRUM-24] [SCRUM-6 / SCRUM-11]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-11`)* — `[Bloqueos de Tiempo] El sistema permite crear y persistir bloqueos en fechas completamente pasadas`.
  * **Resumen:** Los selectores de fecha carecen de `min` y `POST /api/availability/blocks` acepta fechas pasadas (`10/01/2025` → `200`).
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-24-bloqueos-fecha-pasada.md`

* **[SCRUM-34] [SCRUM-1 / SCRUM-2]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-2`)* — `[Registro Profesional] Nombre Completo sin maxLength expone enumeración anónima de slugs, acepta clave débil en cliente y muestra error en inglés (#15)`.
  * **Resumen:** Acepta 150 caracteres en nombre disparando `GET .../rest/v1/professionals?select=id&slug=eq...` sin sesión (`200`), deja pasar `"abcdefgh"` en cliente y expone el error crudo en inglés de Supabase para `@example.com`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-registro-validacion-slug-clave-debil.md`

* **[SCRUM-35] [SCRUM-7 / SCRUM-14]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-14`)* — `[Portal Público] Selector de fecha sin horizonte máximo (ofrece slots a un año vista) y botón "Compartir perfil" sin feedback visible (#63)`.
  * **Resumen:** `input[type="date"]` tiene `max=""` permitiendo reservar a un año vista (`2027-12-23`, 8 slots) y `"Compartir perfil"` no muestra feedback visual en escritorio.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-portal-publico-horizonte-maximo-compartir.md`

### Severidad Baja (3)

* **[SCRUM-27] [SCRUM-6 / SCRUM-11]** *(Prioridad: Baja · Vínculo: `Relates` `SCRUM-11`)* — `[Bloqueos de Tiempo] Accesibilidad y UI: botón eliminar sin aria-label, enlace activo con href vacío y recorte de ícono en input date`.
  * **Resumen:** Botón solo-ícono sin `aria-label`, enlace activo `"Disponibilidad"` con `href=""` e ícono nativo recortado en inputs de fecha.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-24-bloqueos-accesibilidad-ui.md`

* **[SCRUM-36] [SCRUM-1 / SCRUM-4]** *(Prioridad: Baja · Vínculo: `Relates` `SCRUM-4`)* — `[Recuperación de Contraseña] Pantalla de confirmación en /forgot-password renderiza dos enlaces redundantes de regreso al login`.
  * **Resumen:** La vista `"Email enviado"` muestra simultáneamente `"Volver al Login"` y `"Volver al inicio de sesión"`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-forgot-password-enlaces-duplicados.md`

* **[SCRUM-37] [SCRUM-6 / SCRUM-12]** *(Prioridad: Baja · Vínculo: `Relates` `SCRUM-12`)* — `[Dashboard] Muestra tarjetas placeholder "En desarrollo" fuera de alcance del PRD y enlace activo "Dashboard" con href vacío`.
  * **Resumen:** Muestra `"Clientes Totales (-- En desarrollo)"` e `"Ingresos Mes (-- En desarrollo)"` pese a estar fuera del MVP (`prd.md` §1) y el ítem activo `"Dashboard"` tiene `href=""`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-dashboard-tarjetas-fuera-alcance-href-vacio.md`

---

## Nivel 2 — Pruebas de API / Integración (Capa 2)

**Origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`, `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` y `.context/testing/inspections/inspeccion-SCRUM-17.md`

### Severidad Crítica (3)

* **[SCRUM-38] [SCRUM-8 / SCRUM-17]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-17`)* — `[Cancelación Pública] POST /api/public/appointments/[id]/cancel permite cancelar cualquier cita (incluso pasadas) sin autorización ni token (IDOR)`.
  * **Resumen:** Sin sesión ni token, basta conocer el UUID de un turno para cancelarlo en base de datos mediante `service_role` (`200 {"success":true}` en citas pasadas y futuras; confirmado al vaciarse `GET /api/appointments` → `[]`).
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-api-cancelacion-publica-idor-sin-token.md`

* **[SCRUM-39] [SCRUM-6 / SCRUM-10]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-10`)* — `[Disponibilidad Recurrente] POST /api/availability/rules borra reglas fuera de transacción (500 RLS) y persiste horarios invertidos sin validación backend`.
  * **Resumen:** Ejecuta `DELETE` antes del `INSERT` sin transacción: omitir `professional_id` devuelve `500` con fuga de política RLS y **destruye toda la disponibilidad vigente (`[]`)**; al incluir `professional_id`, acepta y guarda horarios invertidos (`15:00–12:00` → `200`).
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-api-reglas-no-transaccional-rango-invertido.md`

* **[SCRUM-43] [SCRUM-8 / SCRUM-17, SCRUM-18, SCRUM-19]** *(Prioridad: Alta · Vínculo: `Blocks` `SCRUM-17`, `SCRUM-18`, `SCRUM-19`)* — `[Correos Transaccionales] No se entregan correos de confirmación, aviso ni cancelación en Producción, bloqueando el enlace de cancelación pública (#55, #66)`.
  * **Resumen:** Pese a que `POST /api/public/appointments` devuelve `201` y `/booking/success` anuncia el envío del correo con enlace de cancelación, ningún correo transaccional (confirmación, aviso al profesional ni aviso de cancelación) llega a Mailinator en Producción, bloqueando además la verificación de `SCRUM-17`, `SCRUM-18` y `SCRUM-19`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-correos-transaccionales-no-entregados.md`

### Severidad Alta (1)

* **[SCRUM-40] [SCRUM-6 / SCRUM-11]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-11`)* — `[Bloqueos de Tiempo] POST /api/availability/blocks devuelve HTTP 500 exponiendo constraint interno de PostgreSQL ante rangos invertidos o iguales`.
  * **Resumen:** Sin validación en capa API, devuelve `500` filtrando literalmente `new row for relation "time_blocks" violates check constraint "start_before_end"`.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-api-bloqueos-500-fuga-constraint-postgres.md`

### Severidad Media (2)

* **[SCRUM-41] [SCRUM-7 / SCRUM-14]** *(Prioridad: Media · Vínculo: `Relates` `SCRUM-14`)* — `[Disponibilidad Pública] GET /api/public/availability devuelve HTTP 500 vacío ante fecha inválida, 200 [] con UUID malformado y error en inglés`.
  * **Resumen:** `date=9999-99-99` provoca `500` sin body (`content-type: null`), `professionalId=invalid-id` responde `200 []` y la ausencia de parámetros devuelve `"Missing parameters"` en inglés.
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-api-disponibilidad-publica-500-fecha-invalida.md`

* **[SCRUM-42] [SCRUM-6 / SCRUM-11, SCRUM-13]** *(Prioridad: Baja · Vínculo: `Relates` `SCRUM-11`, `SCRUM-13`)* — `[API Privada] DELETE /api/availability/blocks y POST /api/appointments/[id]/cancel devuelven falso 200 {"success":true} para UUID inexistente`.
  * **Resumen:** Ambos endpoints privados responden `200 {"success":true}` con `00000000-0000-0000-0000-000000000000` sin comprobar filas afectadas (enmascarando fallos reales como `SCRUM-28`).
  * **Reporte local:** `.context/testing/exploratory/bugs/bug-2026-12-26-api-falso-200-uuid-inexistente.md`

### Referencia cruzada — Bugs detectados en UI con causa raíz confirmada en Nivel API

* **`SCRUM-28` (Crítica):** Confirmado que el fallo proviene del cliente autenticado frente a RLS `UPDATE` en `public.appointments` (al compararlo contra `SCRUM-38` con `service_role`).
* **`SCRUM-29` (Crítica):** Reconfirmado directamente en `GET /api/public/availability?date=2025-12-18` (`200`, 8 slots).
* **`SCRUM-30` (Crítica):** Confirmado que no era caché Edge ni zona horaria del navegador, sino `GET /api/public/availability` omitiendo descontar citas `confirmed` en contexto `anon` (RLS `SELECT` en `public.appointments`).

---

## Nivel 3 — Pruebas de Base de Datos (Capa 3)

**Origen:** `.context/testing/exploratory/db/session-2026-12-26-cita-ai-db.md` y `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md`

* **Sin bugs ejecutados directamente en BD (0 ejecutados / 12 validaciones `Q1`–`Q12` diseñadas):** QA no cuenta aún con acceso de solo lectura a Supabase ni con un MCP de base de datos, y Producción contiene datos reales de usuarios.
* **Bugs de UI/API con impacto o causa raíz directa en esquema/RLS pendientes de auditoría SQL (`Q1`–`Q12`):** `SCRUM-28` (RLS `UPDATE` `appointments`), `SCRUM-30` (RLS `SELECT` `anon` `appointments`), `SCRUM-39` (RLS `INSERT` + ausencia de `CHECK` en `availability_rules`), `SCRUM-40` (constraint `start_before_end` en `time_blocks`), `SCRUM-29` (ausencia de constraint `RN-03` en `appointments`) y `SCRUM-34` (RLS `SELECT` `anon` en `professionals`).

