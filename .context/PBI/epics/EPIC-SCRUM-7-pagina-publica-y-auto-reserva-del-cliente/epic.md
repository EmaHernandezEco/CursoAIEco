# Epic: [Epic] Página pública y auto-reserva del cliente
**ID:** SCRUM-7
**Estado de sincronización:** Sincronizado con Jira
**Estado:** To Do

## Descripción
Cubre la experiencia pública del cliente final sin crear cuenta ni contraseña: acceso por la URL propia del profesional (`https://cita-ai.vercel.app/<slug>`), consulta de disponibilidad semanal, reserva con nombre y correo con confirmación inmediata, prevención de dobles reservas, control de concurrencia y manejo consistente de zonas horarias.

Sale principalmente de `.context/architecture/prd.md` (§3 Feature 3: Página pública y reserva del cliente, §4 Reserva) y se contrasta con `.context/Confluence-corporativo/01-minuta-kickoff.md`, `.context/Confluence-corporativo/02-notas-entrevistas.md` (entrevista 4, Sofía), `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` (§2.2, §5), `.context/Confluence-corporativo/04-notas-tecnicas.md` (`slots`, `endpoints` públicos, `la reserva`, `los horarios`), `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` (#33, #35, #41, #63) y `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` (`00:03:08`–`00:03:58`, `00:08:47`).

## User Stories
- [ ] SCRUM-14: Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles de la semana sin crear cuenta, para elegir un turno sin intercambiar mensajes
- [ ] SCRUM-15: Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional
- [ ] SCRUM-16: Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance general de la Epic («Página pública y reserva del cliente») y ausencia de marketplace | `.context/architecture/prd.md` · §1, §3 Feature 3, §4 Reserva |
| Decisión no negociable de reserva sin registro (solo nombre y mail) por URL pública propia | `.context/Confluence-corporativo/01-minuta-kickoff.md` · «Los dos usuarios del sistema» y «Cómo llega el cliente al profesional» |
| Expectativas del perfil de referencia Sofía (ver disponibilidad completa sin fricción) | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 4 |
| Flujo de reserva y reglas `RN-01`, `RN-02` y `RN-03` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.2, §5 (borrador histórico; sujeto a verificación) |
| Endpoints públicos (`/api/public/availability`, `/api/public/appointments`), cálculo semanal de slots, doble verificación sin transacción y riesgo de zonas horarias | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `slots`, `endpoints`, `la reserva`, `los horarios` |
| Reportes reales de turnos duplicados (#33, #35), colisión controlada (#41) y reserva con anticipación indefinida (#63) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · «Horarios y disponibilidad»; `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:03:08`–`00:03:58` |
