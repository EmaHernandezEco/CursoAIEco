# Story: Como cliente final, quiero cancelar mi turno desde el enlace incluido en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional
**ID:** SCRUM-17
**Epic:** SCRUM-8
**Implementación:** Sin verificar
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 23/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero cancelar mi turno desde el enlace incluido en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | No | **Dependencia operativa bloqueante observada:** sin recepción del correo de confirmación (`SCRUM-18`) no es posible acceder al enlace de cancelación. |
| Negociable | Sí | La interfaz de la pantalla de confirmación de cancelación admite ajustes. |
| Valiosa | Sí | Elimina fricción de cancelar por chat (Sofía) y evita fallas graves de confianza como el incidente de marzo (`#19`, `#24`, `#26`). |
| Estimable | Parcial | Siguen pendientes la ventana mínima de cancelación (`TBD`), la seguridad del endpoint sobre *service role* y la causa por la que hoy no llegan los correos transaccionales a Mailinator. |
| Pequeña | Sí | Cubre únicamente el flujo público de cancelación (`POST /api/public/appointments/[id]/cancel`). |
| Testeable | Parcial | Actualmente **bloqueada para prueba E2E con casillas descartables**: el correo de confirmación nunca llegó a `qa-cliente-20261223@mailinator.com` tras 18 minutos. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Cancelación exitosa mediante el enlace del correo sin sesión (Happy Path)
**Given** que un cliente final tiene un turno futuro en estado `confirmed` y recibió el correo de confirmación con el enlace único de cancelación
**And** el cliente no tiene cuenta ni sesión iniciada en la plataforma
**When** abre el enlace de cancelación y confirma la operación (`POST /api/public/appointments/[id]/cancel`)
**Then** el sistema cambia el estado del turno a `cancelled` sin devolver error 404 ni error de permisos
**And** el horario vuelve a aparecer disponible en la página pública (si aplica disponibilidad sin bloqueo)
**And** dispara un correo de aviso de cancelación al profesional

### Escenario 2: Intento de cancelar un turno cuyo horario ya pasó (Regla de Negocio)
**Given** que un cliente abre el enlace de cancelación de un turno cuya fecha y hora de inicio ya pasaron
**When** intenta confirmar la cancelación
**Then** el sistema rechaza la cancelación sin modificar el turno y muestra un mensaje indicando que el turno ya pasó y no puede cancelarse

### Escenario 3: Reapertura del enlace de un turno ya cancelado o con identificador inexistente (Caso Borde)
**Given** que el turno ya se encuentra en estado `cancelled`, o el enlace contiene un `id` inexistente o alterado
**When** el usuario abre el enlace o invoca `POST /api/public/appointments/[id]/cancel`
**Then** ante un turno ya cancelado el sistema informa que el turno ya fue cancelado sin enviar correos duplicados
**And** ante un `id` inexistente devuelve una respuesta controlada (404/mensaje claro) sin error 500 ni exposición de datos internos

### Escenario 4: Seguridad del enlace público y protección frente a cancelación por ID adivinado (Caso Borde — Riesgo técnico)
**Given** que el endpoint `POST /api/public/appointments/[id]/cancel` opera sin sesión usando cliente de administrador (*service role*) para sortear RLS
**When** se inspecciona el formato del enlace y el mecanismo de autorización
**Then** el identificador no debe ser secuencial ni fácilmente adivinable (p. ej., UUID o token firmado de cancelación) para reducir el riesgo de cancelaciones no autorizadas

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Tras completar una reserva real (`POST /api/public/appointments` → `201`), la pantalla `/booking/success` muestra `"¡Cita Confirmada!"`, `"Te hemos enviado un email de confirmación. Revisa tu bandeja de entrada (y la carpeta de spam)."` y `"¿Necesitas hacer cambios? Revisa el link de cancelación en tu correo."` | `evidence/2026-12-23-confirmacion-reserva-aviso-link-cancelacion.png` | Coincide con `03-especificacion-funcional-v0.3.md` §5.1, §6.1 y `nota-ambientes-y-accesos.md` (el enlace de cancelación se entrega exclusivamente por correo) |
| Transcurridos más de 18 minutos desde la confirmación de la reserva, el buzón descartable del cliente (`qa-cliente-20261223@mailinator.com`) permanece vacío (y el del profesional tampoco recibió aviso de reserva, aunque el correo de Supabase Auth `Confirm Your Signup` sí había llegado en segundos) | `evidence/2026-12-23-mailinator-sin-correo-confirmacion.png` | **Contradice** `05-hilo-mail-cambio-de-alcance.md` (que afirmaba que los correos de confirmación/aviso estaban andando con Resend) y `nota-ambientes-y-accesos.md` (que indicaba usar Mailinator para abrir el enlace de cancelación). Probablemente bloqueado por dominio de prueba de Resend (que en plan gratuito solo permite enviar al correo del dueño de la cuenta), pero la causa exacta no fue confirmada en backend |

## Notas de QA
* **Por qué permanece `Sin verificar`:** al no recibirse el correo de confirmación en Mailinator, no fue posible obtener la URL real de cancelación ni recorrer el flujo completo de cancelación pública. (Además, probar manualmente `/cancel/<uuid>` y `/appointments/<uuid>/cancel` devolvió 404 genérico de Next.js.)
* **Impacto crítico para `SCRUM-17` y `SCRUM-18`:** si hoy Resend está restringido al dominio de prueba sin dominio verificado, **ningún cliente final externo está recibiendo el correo de confirmación ni el enlace de cancelación** en Producción. Verificar de inmediato con desarrollo.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Cancelación sin cuenta ni contraseña desde el enlace del correo de confirmación | `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 4 (Sofía); `.context/architecture/prd.md` · §3 Feature 4 |
| Restricción de turno no pasado, cambio a `cancelled`, liberación del horario y aviso a la otra parte | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.1, §6.3 (borrador histórico) |
| Endpoint `POST /api/public/appointments/[id]/cancel` con *service role* y advertencia de seguridad | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `endpoints` |
| Incidente de 404/permisos en marzo 2026 (#19, #24, #26) y ausencia de ventana mínima (hoy hasta 1 minuto antes) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #19, #24, #26; `transcripcion-reunion-2026-05-19.md` · `00:02:24`, `00:11:01`–`00:11:26` |
| Pantalla `/booking/success` remite al enlace de cancelación en el correo tras `POST /api/public/appointments` (`201`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-confirmacion-reserva-aviso-link-cancelacion.png` |
| Ausencia total de correo de confirmación (ni enlace de cancelación) en Mailinator tras >18 minutos de la reserva | **Observado** — Producción (`https://cita-ai.vercel.app/` + Mailinator), 23/12/2026. Evidencia: `evidence/2026-12-23-mailinator-sin-correo-confirmacion.png` |
| Textos exactos ante turno pasado/ya cancelado/inexistente, mecanismo de token firmado y causa exacta del no envío de correos | **Hipótesis** — ningún documento los especifica ni se accedió a logs de backend/Resend |

## Contradicciones detectadas
* **Entrega de correo de confirmación y enlace de cancelación:** `05-hilo-mail-cambio-de-alcance.md` (28/02/2026) asegura que los correos de confirmación, aviso y cancelación funcionan con Resend, y `nota-ambientes-y-accesos.md` (21/05/2026) indica usar Mailinator para leer el correo y abrir el enlace de cancelación; el 23/12/2026 no llegó ningún correo de reserva ni al cliente ni al profesional en Mailinator (aunque el correo de Supabase Auth sí llegó). Se reporta sin asumir si es restricción de dominio de prueba de Resend o un fallo de configuración.

## Preguntas abiertas
* ¿Por qué no se entregaron los correos de confirmación de reserva al cliente ni de aviso al profesional en Mailinator el 23/12/2026 (restricción del dominio de prueba de Resend, API key vencida o error silencioso)?
* ¿Cuál es la ruta real del enlace de cancelación pública y qué mecanismo de autorización seguro protege `POST /api/public/appointments/[id]/cancel` dado el uso de *service role*?
* ¿Se definirá una ventana mínima para cancelar (p. ej., 2 o 24 horas antes, o configurable por profesional), o seguirá abierto hasta el minuto previo (`transcripcion-reunion-2026-05-19.md` `00:11:01`)?
* ¿El enlace de cancelación requiere confirmación explícita en pantalla o cancela automáticamente al hacer `GET`?
* ¿Cuál es el mensaje exacto que debe ver el cliente ante un turno pasado, ya cancelado o con enlace inválido?
