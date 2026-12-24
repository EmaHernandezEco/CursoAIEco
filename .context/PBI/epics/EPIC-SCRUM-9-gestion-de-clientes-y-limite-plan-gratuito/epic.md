# Epic: [Epic] Gestión de clientes y límite del plan gratuito
**ID:** SCRUM-9
**Estado de sincronización:** Sincronizado con Jira
**Estado:** To Do

## Descripción
Cubre el listado y la carga manual de clientes del profesional en el panel, la regla freemium de 10 clientes únicos por correo electrónico y un calendario activo, el bloqueo y mensaje para el cliente número 11, y la comunicación al profesional mediante correo celebratorio y banner permanente con botón de interés en un futuro Plan Pro.

Sale principalmente de `.context/architecture/prd.md` (§3 Feature 5: Límite del plan gratuito, §4 Alcance del plan gratuito) y se contrasta con `.context/Confluence-corporativo/01-minuta-kickoff.md`, `.context/Confluence-corporativo/02-notas-entrevistas.md` (entrevista 7), `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` (§2.1, §8), `.context/Confluence-corporativo/04-notas-tecnicas.md` (`tablas`, `row level security`, `endpoints`, `limite del plan gratuito`), `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md`, `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` (#46, #50, #61) y `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` (`00:09:14`–`00:09:29`).

## User Stories
- [ ] SCRUM-20: Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas
- [ ] SCRUM-21: Como plataforma, quiero contabilizar hasta 10 clientes únicos por correo electrónico por profesional en el plan gratuito, para permitir reservas ilimitadas a clientes existentes y bloquear al cliente número 11
- [ ] SCRUM-22: Como cliente final nuevo, quiero recibir un mensaje claro si el profesional alcanzó el límite de su plan gratuito, para saber que debo contactarlo directamente en lugar de pensar que ocurrió un error
- [ ] SCRUM-23: Como profesional independiente, quiero recibir un correo celebratorio y ver un banner permanente en mi panel al alcanzar los 10 clientes, para entender que mis clientes actuales siguen reservando y poder expresar interés en un plan superior

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance general de la Epic («Límite del plan gratuito») y tratamiento como área aparte de negocio | `.context/architecture/prd.md` · §3 Feature 5, §4; `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:09:14`–`00:09:29` |
| Modelo freemium de 10 clientes únicos, un calendario, tono celebratorio y botón de interés sin plan pago aún | `.context/Confluence-corporativo/01-minuta-kickoff.md` · «El modelo: freemium» |
| Necesidad de listado de clientes y carga manual desde el panel | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 7; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.1, §8.1 |
| Reglas de aplicación del límite, mensajes y banner | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §8 (borrador histórico; sujeto a verificación) |
| Implementación (`FREE_PLAN_CLIENT_LIMIT = 10`, `LIMIT_REACHED` 403, `GET /api/clients`, `clients.email` único global) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `row level security`, `endpoints`, `limite del plan gratuito` |
| Decisión más reciente sobre etiqueta del botón («Más información sobre el Plan Pro») | `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` · 22/02/2026 y 03/03/2026 |
| Consultas reales de soporte sobre el límite (#46 dudas de continuidad, #50 carga manual bloqueada, #61 cliente #11 confundido) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · «Plan gratuito» |
