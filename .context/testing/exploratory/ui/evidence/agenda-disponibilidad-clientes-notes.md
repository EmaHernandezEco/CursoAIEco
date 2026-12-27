# Notas de Sesión Exploratoria UI: `agenda-disponibilidad-clientes` (`SCRUM-10`, `SCRUM-12`, `SCRUM-13`, `SCRUM-20`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)

## Hallazgos Técnicos Clave

1. **Defecto crítico de cancelación (`SCRUM-13`):**
   * Descartar (`dismiss`) el `confirm` nativo `"¿Estás seguro de que deseas cancelar esta cita? Esta acción no se puede deshacer."` preservó la cita sin disparar `POST`.
   * Al aceptar (`accept`), el frontend ocultó optimistamente la cita (`"No tienes citas próximas"`), pero `"Próxima Cita"` siguió mostrando `"16:00"`.
   * **Al ejecutar `page.reload()` (`F5`), la cita `31 de diciembre 16:00` (`ac4963ac-7560-489f-a008-19f603709c24`) reapareció intacta en `/dashboard`**, y en `/qa-curso-eco-2026-147` para `2026-12-31` el horario `16:00` siguió sin ofrecerse (`["09:00","10:00","11:00","12:00","13:00","14:00","15:00"]`).
   * Tanto `POST /api/appointments/bc2cccca-830a-4015-acc1-519d5ae3c17b/cancel` (turno pasado `2025-12-18`) como el reintento sobre `ac4963ac-7560-489f-a008-19f603709c24` devolvieron HTTP `200 {"success":true}`.
   * **Diagnóstico más probable (a confirmar en DB):** la política RLS de `UPDATE` sobre `public.appointments` está rechazando o filtrando silenciosamente la actualización en Supabase (0 filas modificadas sin lanzar error) y el endpoint devuelve `{"success":true}` sin comprobar `count`/filas actualizadas. Esto también explica por qué los KPIs nunca bajaban tras cancelar (y por qué en la prueba del 24/12 `"Citas Hoy: 1"` siguió visible).
2. **Validación de `SCRUM-10`:**
   * Rango invertido (`15:00–12:00`) y cruce de medianoche (`22:00–02:00`) en `Sábado` fueron ambos rechazados en cliente (`0` peticiones HTTP) con el texto literal `"La hora de inicio debe ser anterior a la de fin en Sábado"`.
3. **Causa exacta de `"+ Nuevo Cliente"` inerte (`SCRUM-20`):**
   * El `<button>` lleva `class="... opacity-50 cursor-not-allowed"`, pero `disabled: false`, `aria-disabled: null`, `title: ""`. Es un stub visual sin funcionalidad ni atributos de accesibilidad de estado deshabilitado.
