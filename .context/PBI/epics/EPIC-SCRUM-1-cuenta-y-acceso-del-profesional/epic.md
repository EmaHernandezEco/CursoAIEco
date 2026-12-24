# Epic: [Epic] Cuenta y acceso del profesional
**ID:** SCRUM-1
**Estado de sincronización:** Sincronizado con Jira
**Estado:** To Do

## Descripción
Cubre el ciclo completo de alta y acceso del profesional independiente en Cita.ai: registro con generación automática de su URL pública (`slug`), inicio y cierre de sesión con protección de rutas del panel, recuperación de contraseña y visualización/copia de la URL pública dentro del panel para cumplir la promesa de puesta en marcha en menos de 5 minutos.

Sale principalmente de `.context/architecture/prd.md` (§3 Feature 1: Cuenta del profesional, §4 Alta y publicación, §5 Seguridad y acceso) y se contrasta con `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md`, `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` (§3), `.context/Confluence-corporativo/04-notas-tecnicas.md`, `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` (#15, #38, #44, #69) y `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md`.

## User Stories
- [ ] SCRUM-2: Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas
- [ ] SCRUM-3: Como profesional independiente, quiero iniciar y cerrar sesión de forma segura, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión
- [ ] SCRUM-4: Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé
- [ ] SCRUM-5: Como profesional independiente, quiero ver y copiar mi URL pública de reservas desde el panel, para compartirla con mis clientes en menos de 5 minutos sin pedir ayuda a soporte

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance general de la Epic («Cuenta del profesional»: registro, ingreso, acceso, enlace público) | `.context/architecture/prd.md` · §3 Feature 1, §4 Alta y publicación, §5 Seguridad y acceso |
| Partición del producto con «la cuenta del profesional» como área de trabajo y priorización de la brecha del enlace público | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:01:17`–`00:02:20`, `00:08:47` |
| Reglas detalladas de registro, login, recuperación de contraseña y generación de `slug` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3 (borrador histórico; sujeto a verificación contra la app) |
| Implementación con Supabase Auth, cookies `httpOnly`, `middleware.ts`, tabla `professionals` y deuda de UI en la URL pública | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `auth`, `la url publica` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` y registro abierto sin distinción de rol | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion`, `como entrar` |
| Incidencias reales de soporte: error de registro (#15), 6 consultas por URL pública no visible (#38, #44), acceso al panel tras logout (#69) y volumen de contraseñas olvidadas | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · encabezado y sección «Registro y acceso» |
| Promesa de registrarse y tener el enlace funcionando en menos de 5 minutos | `.context/Confluence-corporativo/01-minuta-kickoff.md` · «Qué queremos que pase (las hipótesis)»; `.context/architecture/prd.md` · §3 Feature 1 |
