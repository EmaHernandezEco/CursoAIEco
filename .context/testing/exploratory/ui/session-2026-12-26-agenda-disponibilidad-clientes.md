# Sesión Exploratoria UI: Agenda, disponibilidad recurrente, cancelación y clientes (`SCRUM-10`, `SCRUM-12`, `SCRUM-13`, `SCRUM-20`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Duración:** 40 minutos
**Modo de ejecución:** Playwright MCP
**Cuenta de prueba:** `.env` (`TEST_USER_EMAIL`: `qa-eco-20261223@mailinator.com`, contraseña referenciada vía `TEST_USER_PASSWORD`, sin exposición en claro)
**Misión:** Validar casos borde de disponibilidad recurrente (`SCRUM-10`: rango invertido aislado y cruce de medianoche), consistencia de vistas `"Lista"`/`"Calendario"` y KPIs (`SCRUM-12`), flujo completo de cancelación con descarte y recarga `F5` (`SCRUM-13`), e inspección técnica del botón `"+ Nuevo Cliente"` en `/dashboard/clients` (`SCRUM-20`).

> **Advertencia de entorno:** **Producción** es el único entorno activo. Las pruebas de disponibilidad solo enviaron entradas inválidas rechazadas en cliente (`0` cambios persistidos); la cancelación operó exclusivamente sobre la cita descartable `ac4963ac-7560-489f-a008-19f603709c24` de nuestra propia cuenta.

## Escenarios Probados

| # | Escenario | Resultado | Evidencia |
| :--- | :--- | :--- | :--- |
| 1 | Consulta de `/dashboard` en vista `"Lista"` y vista `"Calendario"` mensual con turno `31/12 16:00` (`SCRUM-12`) | PASS *(con tarjetas `"En desarrollo"` fuera de PRD)* | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-dashboard-lista-cita-31dic-pass.png`, `...-calendario-mensual-pass.png` |
| 2 | Validación de rango invertido aislado (`15:00–12:00`) en `Sábado` en `"Horario Semanal Recurrente"` (`SCRUM-10`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-disponibilidad-invertido-pass.png` |
| 3 | Validación de cruce de medianoche (`22:00–02:00`) en `Sábado` (`SCRUM-10`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-disponibilidad-medianoche-pass.png` |
| 4 | Inspección de `/dashboard/clients`: listado de clientes y botón `"+ Nuevo Cliente"` (`SCRUM-20`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-nuevo-cliente-deshabilitado-fail.png` |
| 5 | Cancelación de turno (`SCRUM-13` Escenario 2): pulsar `"Cancelar"` y descartar (`dismiss`) el diálogo `confirm` | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelar-dialogo-descartado-pass.png` |
| 6 | Cancelación de turno (`SCRUM-13` Escenario 1 + `SCRUM-12` KPIs): aceptar `confirm`, revisar KPI inmediato, recargar (`F5`) y comprobar slot `16:00` en `/<slug>` | FAIL *(Defecto Crítico)* | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelacion-kpi-desincronizado-fail.png`, `...-cancelacion-tras-reload-fail.png` |
| 7 | Aislamiento RLS multi-profesional en `/dashboard` y `/dashboard/clients` (`SCRUM-12`, `SCRUM-20`) | No ejecutado | — *(requiere segunda cuenta de prueba en entorno aislado)* |

## Defectos Encontrados

* **SCRUM-28 / BUG-AC-1 (Crítica — Persistencia rota / Falso `200`, `SCRUM-13` y `SCRUM-12`):** **La cancelación de turnos por el profesional NO persiste en la base de datos.** Al aceptar `"Cancelar"` sobre la cita del `31/12 16:00` (`id: ac4963ac-7560-489f-a008-19f603709c24`), el endpoint `POST /api/appointments/[id]/cancel` devolvió HTTP `200 {"success":true}` y la UI ocultó optimistamente la tarjeta (`"No tienes citas próximas"`), pero:
  1. La tarjeta KPI `"Próxima Cita"` permaneció en `"16:00"`.
  2. **Al recargar la página (`F5`), la cita `31 de diciembre 16:00` reapareció como confirmada en `/dashboard`.**
  3. En la página pública `/qa-curso-eco-2026-147` para `2026-12-31`, **el horario `16:00` siguió bloqueado/ocupado** (`09:00`–`15:00` únicamente).
  4. Además, invocar `POST /api/appointments/[id]/cancel` sobre la cita pasada (`2025-12-18`, `bc2cccca-830a-4015-acc1-519d5ae3c17b`) y repetir la llamada sobre la cita futura también devolvieron `200 {"success":true}` sin rechazar turnos pasados ni validar filas afectadas (síntoma típico de política RLS bloqueando `UPDATE` silenciosamente en Supabase devolviendo `0` filas modificadas).
* **SCRUM-33 / BUG-AC-2 (Alta — Funcionalidad inoperativa / Accesibilidad, `SCRUM-20` / `#50`):** En `/dashboard/clients`, el botón `"+ Nuevo Cliente"` tiene clases CSS `opacity-50 cursor-not-allowed` simulando estado deshabilitado, pero sin `disabled="true"`, sin `aria-disabled="true"`, sin tooltip explicativo y sin ningún manejador de clic (la carga manual de clientes está completamente inoperativa); además el contador dice `"1 clientes registrados"`.
* **SCRUM-37 / BUG-AC-3 (Baja — Alcance / UI, `SCRUM-12`):** `/dashboard` mantiene visibles las tarjetas placeholder `"Clientes Totales (-- En desarrollo)"` e `"Ingresos Mes (-- En desarrollo)"` pese a que pagos y reportes están fuera de alcance en `prd.md` §1, y el enlace activo `"Dashboard"` en la barra superior renderiza `href=""`.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-12` | Escenario 1: Vista `"Lista"` y `"Calendario"` mensual en `/dashboard` | `SCRUM-37` (`bug-2026-12-26-dashboard-tarjetas-fuera-alcance-href-vacio.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-dashboard-lista-cita-31dic-pass.png` |
| `SCRUM-10` | Escenario 2: Rechazo cliente de rango invertido (`15:00–12:00` en Sábado) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-disponibilidad-invertido-pass.png` |
| `SCRUM-10` | Escenario 3: Rechazo cliente de cruce de medianoche (`22:00–02:00` en Sábado) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-disponibilidad-medianoche-pass.png` |
| `SCRUM-20` | Escenario 4: Botón `"+ Nuevo Cliente"` con `opacity-50 cursor-not-allowed`, sin `disabled`/`aria-disabled` y sin acción | `SCRUM-33` (`bug-2026-12-26-clientes-boton-nuevo-cliente-inoperativo.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-nuevo-cliente-deshabilitado-fail.png` |
| `SCRUM-13` | Escenario 5: Descartar diálogo `confirm` mantiene la cita intacta | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelar-dialogo-descartado-pass.png` |
| `SCRUM-13`, `SCRUM-12` | Escenario 6: Cancelación devuelve `200 {"success":true}` pero no persiste (cita reaparece tras `F5`, KPI no cambia, slot `16:00` no se libera) | `SCRUM-28` (`bug-2026-12-26-cancelacion-no-persiste-falso-200.md`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-cancelacion-tras-reload-fail.png` |

## Sin cobertura

* **Escenario 7 (Aislamiento RLS multi-profesional):** No ejecutado en Producción por ausencia de segunda cuenta en entorno aislado.
* **Validación backend directa de `POST /api/availability/rules` ante rango invertido/medianoche:** En UI el rechazo (`"La hora de inicio debe ser anterior a la de fin en Sábado"`) ocurrió en cliente (`0` peticiones HTTP); queda transferido a Capa API.
* **Datos personales:** No se utilizaron datos de personas reales; se operó únicamente con la cuenta descartable de `.env`.

## Transferencia UI -> API/DB

### Acciones Disparadoras
* Confirmar `"Cancelar"` en `/dashboard` → `POST /api/appointments/ac4963ac-7560-489f-a008-19f603709c24/cancel` devolvió HTTP `200 {"success":true}`, pero tras `F5` el turno volvió a listarse como confirmado y `16:00` siguió ausente en `GET /api/public/availability?...&date=2026-12-31`.
* Invocar `POST /api/appointments/bc2cccca-830a-4015-acc1-519d5ae3c17b/cancel` (turno pasado `2025-12-18`) y repetir sobre `ac4963ac-7560-489f-a008-19f603709c24` → ambos devolvieron `200 {"success":true}` (falso positivo de éxito sin rechazar pasado ni verificar filas afectadas).
* Guardar intervalo invertido (`15:00–12:00`) o medianoche (`22:00–02:00`) en `/dashboard/availability` → validado solo en cliente (`0` peticiones HTTP); requiere validación directa en `POST /api/availability/rules`.

### Datos de Prueba Utilizados
* `email`: `qa-eco-20261223@mailinator.com` (`professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`)
* `appointment_id` futuro sin cancelar efectivamente: `ac4963ac-7560-489f-a008-19f603709c24` (`2026-12-31T19:00:00Z`)
* `appointment_id` pasado: `bc2cccca-830a-4015-acc1-519d5ae3c17b` (`2025-12-18T12:00:00Z`)

### Trazas Observadas
* `requestId` / `correlationId`: pendiente capturar cabeceras completas `x-vercel-id` en la corrida dedicada de Capa API (`exploratory-api-test.md`).
