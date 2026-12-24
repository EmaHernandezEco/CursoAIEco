# Story: Como cliente final y profesional, quiero recibir correos transaccionales inmediatos cuando se crea una reserva, para contar con la confirmación, el enlace de cancelación y el aviso de nuevo turno
**ID:** SCRUM-18
**Epic:** SCRUM-8
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final y profesional, quiero recibir correos transaccionales inmediatos cuando se crea una reserva, para contar con la confirmación, el enlace de cancelación y el aviso de nuevo turno.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Se dispara como consecuencia directa de `SCRUM-15` y habilita `SCRUM-17`. |
| Negociable | Sí | Plantillas visuales y asunto de los correos son negociables manteniendo los datos mínimos y el enlace de cancelación. |
| Valiosa | Sí | Da certeza al cliente (Sofía), informa al profesional y es el único camino para obtener el enlace de cancelación. |
| Estimable | Parcial | Conflicto documental sobre proveedor activo (SendGrid/Supabase/Resend), falta dominio propio verificado y no hay requisito de manejo de fallos si el proveedor de correo falla. |
| Pequeña | Sí | Cubre los dos correos disparados por el evento de creación de reserva. |
| Testeable | Sí | Verificable con casillas descartables (Mailinator) controlando llegada, contenido y validez del enlace. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Envío de correo de confirmación al cliente con enlace de cancelación (Happy Path)
**Given** que un cliente final confirma exitosamente una reserva con un profesional
**When** el turno queda registrado en estado `confirmed`
**Then** el sistema envía un correo de confirmación al correo ingresado por el cliente
**And** el correo incluye el detalle del turno (profesional, fecha y horario) y el enlace único funcional para cancelar el turno

### Escenario 2: Envío de correo de aviso de nueva reserva al profesional (Happy Path)
**Given** que un cliente final confirma exitosamente una reserva
**When** el turno queda registrado en estado `confirmed`
**Then** el sistema envía un correo de aviso al correo registrado del profesional con el detalle del turno y los datos del cliente (nombre y correo)

### Escenario 3: Comportamiento ante fallo o lentitud del servicio de correo (Caso Borde)
**Given** que los correos se envían de forma síncrona dentro del request de reserva según las notas técnicas
**When** el proveedor de correo responde con error o demora elevada durante `POST /api/public/appointments`
**Then** el sistema no debe dejar datos inconsistentes ni crear reservas duplicadas por reintento silencioso
**And** *pendiente de definición:* se debe acordar si el turno permanece confirmado cuando falla el correo y cómo se informa/recupera el enlace de cancelación

### Escenario 4: Entregabilidad y verificación de remitente (Regla de Negocio / Riesgo #66)
**Given** que el sistema despacha correos transaccionales de reserva
**When** el cliente o profesional revisa su casilla de correo
**Then** el correo debe llegar correctamente (nota de limitación conocida: hoy salen desde un dominio de prueba sin verificar y caen en spam en varios proveedores, ticket `#66`, por lo que requiere verificación de dominio propio)

## Notas de QA
* **Bandeja de spam:** `nota-ambientes-y-accesos.md` y `#66` confirman que hoy varios correos caen en correo no deseado por falta de dominio verificado; revisar siempre spam durante pruebas con Mailinator u otras casillas.
* **Ambiente real:** cada prueba de reserva envía correos reales; nunca usar correos de terceros.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Correos de confirmación al cliente (con enlace de cancelación) y aviso al profesional al reservar | `.context/architecture/prd.md` · §3 Feature 4; `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §7 |
| Migración a Resend y ausencia de dominio propio verificado | `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` · 28/02/2026 y 03/03/2026 |
| Envío síncrono dentro del request de reserva y remitente hardcodeado en `src/lib/email/send.ts` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `mails`; `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `como entrar` |
| Quejas de correos de confirmación cayendo en spam (3 en una semana) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #66 |
| Contenido exacto de las plantillas y manejo de fallo del proveedor de correo durante el request síncrono | **Hipótesis** — ningún documento especifica el comportamiento si Resend/correo falla al reservar ni los campos exactos del asunto/cuerpo |

## Contradicciones detectadas
* **Proveedor de correo activo:** `01-minuta-kickoff.md` menciona SendGrid, `04-notas-tecnicas.md` (30/10/2025) el servicio de Supabase y `05-hilo-mail-cambio-de-alcance.md` (28/02/2026) Resend. Se toma Resend como fuente más reciente, aunque sin verificación en ejecución.

## Preguntas abiertas
* ¿Qué proveedor de correo está efectivamente activo hoy en producción y cuándo se verificará un dominio propio para resolver el spam (`#66`)?
* Si el servicio de correo falla durante el envío síncrono de `POST /api/public/appointments`, ¿el turno queda confirmado sin enlace de cancelación, se revierte la reserva o se reintenta en segundo plano?
* ¿Cuándo se migrará el envío de correos a un proceso asíncrono para no penalizar la latencia de la reserva?
* ¿Qué campos exactos (zona horaria, dirección/modalidad, nombre del profesional) deben incluirse obligatoriamente en el correo de confirmación?
