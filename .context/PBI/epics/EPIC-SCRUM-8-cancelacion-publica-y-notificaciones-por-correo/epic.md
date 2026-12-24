# Epic: [Epic] Cancelación pública y notificaciones por correo
**ID:** SCRUM-8
**Estado de sincronización:** Sincronizado con Jira
**Estado:** To Do

## Descripción
Cubre la cancelación autónoma de turnos por parte del cliente final sin cuenta mediante el enlace incluido en el correo de confirmación, junto con los correos transaccionales de confirmación de reserva al cliente, aviso de reserva al profesional y aviso de cancelación a la contraparte. El recordatorio del día anterior queda excluido de esta Epic según la decisión más reciente registrada en la transcripción del 19/05/2026.

Sale principalmente de `.context/architecture/prd.md` (§3 Feature 4: Cancelación y comunicaciones por correo, §4 Cancelación, §5 Correo) y se contrasta con `.context/Confluence-corporativo/01-minuta-kickoff.md`, `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` (§6.1, §6.3, §7), `.context/Confluence-corporativo/04-notas-tecnicas.md` (`endpoints`, `mails`), `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md`, `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` (#19, #24, #26, #55, #66), `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` y `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md`.

## User Stories
- [ ] SCRUM-17: Como cliente final, quiero cancelar mi turno desde el enlace incluido en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional
- [ ] SCRUM-18: Como cliente final y profesional, quiero recibir correos transaccionales inmediatos cuando se crea una reserva, para contar con la confirmación, el enlace de cancelación y el aviso de nuevo turno
- [ ] SCRUM-19: Como profesional o cliente final, quiero recibir un correo cuando la otra parte cancela un turno, para enterarme de inmediato y no perder tiempo ni el horario

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance general de la Epic («Cancelación y comunicaciones por correo») y exclusión del recordatorio en la iteración actual | `.context/architecture/prd.md` · §3 Feature 4, §4 Cancelación, §5 Correo; `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:08:47`, `00:14:24` |
| Reglas de cancelación sin cuenta y tabla de correos transaccionales | `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.1, §6.3, §7 (borrador histórico; sujeto a verificación) |
| Endpoint público `POST /api/public/appointments/[id]/cancel` (service role), envíos síncronos y remitente de dominio de prueba | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `endpoints`, `mails`; `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `como entrar` |
| Cambio a Resend y exclusión del recordatorio para el lanzamiento | `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` · 28/02/2026 y 03/03/2026 |
| Fallo de enlaces de cancelación en marzo 2026 (#19, #24, #26) y entregas de correos en spam (#55, #66) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · «Cancelaciones» y «Otras» |
