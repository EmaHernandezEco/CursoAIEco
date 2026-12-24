# Epic: [Epic] Disponibilidad, agenda y gestión de turnos
**ID:** SCRUM-6
**Estado de sincronización:** Sincronizado con Jira
**Estado:** To Do

## Descripción
Cubre la configuración de horarios recurrentes y duración estándar de turnos, la gestión de bloqueos puntuales de días u horarios, la consulta de la agenda de turnos próximos y la cancelación de turnos por parte del profesional independiente en Cita.ai.

Sale principalmente de `.context/architecture/prd.md` (§3 Feature 2: Disponibilidad, agenda y turnos) y se contrasta con `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` (`00:08:47`–`00:09:54`, `00:10:24`–`00:11:01`), `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` (§4, §6.2, §9), `.context/Confluence-corporativo/04-notas-tecnicas.md` (`tablas`, `slots`, `endpoints`), `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` (`los horarios`) y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` (#52, #57, #58, #71).

## User Stories
- [ ] SCRUM-10: Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes
- [ ] SCRUM-11: Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales
- [ ] SCRUM-12: Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos
- [ ] SCRUM-13: Como profesional independiente, quiero cancelar un turno futuro desde mi panel, para liberar el horario en mi agenda y avisar automáticamente al cliente

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance general de la Epic («Disponibilidad, agenda y turnos») | `.context/architecture/prd.md` · §3 Feature 2 |
| Agrupación de agenda y gestión de turnos del profesional en una misma área de trabajo por decisión provisoria de Mariana | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:08:47`–`00:09:54` |
| Reglas de disponibilidad recurrente, duración estándar, bloqueos, cancelación por profesional y estados del turno | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §4, §6.2, §9 (borrador histórico; sujeto a verificación contra la app) |
| Modelo de datos (`availability_rules`, `time_blocks`, `appointments`), cálculo de slots al vuelo y endpoints del profesional | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `slots`, `endpoints` |
| Reemplazo completo de horarios al guardar la configuración | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `los horarios` |
| Incidencias de soporte sobre bloqueos con turnos confirmados (#52, #58), vista mensual (#57) y estado «No se presentó» (#71) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · secciones «Horarios y disponibilidad», «Cancelaciones» y «Otras» |
