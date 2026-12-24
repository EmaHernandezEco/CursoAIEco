# Story: Como cliente final, quiero cancelar mi turno desde el enlace incluido en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional
**ID:** SCRUM-17
**Epic:** SCRUM-8
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero cancelar mi turno desde el enlace incluido en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de contar con una reserva creada y su enlace de cancelación (`SCRUM-15`, `SCRUM-18`). |
| Negociable | Sí | La interfaz de la pantalla de confirmación de cancelación admite ajustes. |
| Valiosa | Sí | Elimina fricción de cancelar por chat (Sofía) y evita fallas graves de confianza como el incidente de marzo (`#19`, `#24`, `#26`). |
| Estimable | Parcial | Siguen pendientes la ventana mínima de cancelación (`TBD`, hoy hasta 1 minuto antes) y el mecanismo seguro de autorización en reemplazo del ID directo con *service role*. |
| Pequeña | Sí | Cubre únicamente el flujo público de cancelación (`POST /api/public/appointments/[id]/cancel`). |
| Testeable | Sí | Verificable mediante enlace del correo, liberación de slot y pruebas de casos borde (pasado, repetido, ID inexistente). |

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

## Notas de QA
* **Riesgo de seguridad crítico:** `04-notas-tecnicas.md` advierte explícitamente que este endpoint usa *service role* y es el lugar más delicado del código; verificar el tipo de ID/token usado en el enlace real.
* **Regresión histórica:** los tickets `#19`, `#24` y `#26` reportaron error 404 y fallo de permisos durante una semana en marzo 2026; verificar en el flujo real que la corrección sigue vigente.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Cancelación sin cuenta ni contraseña desde el enlace del correo de confirmación | `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 4 (Sofía); `.context/architecture/prd.md` · §3 Feature 4 |
| Restricción de turno no pasado, cambio a `cancelled`, liberación del horario y aviso a la otra parte | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.1, §6.3 (borrador histórico) |
| Endpoint `POST /api/public/appointments/[id]/cancel` con *service role* y advertencia de seguridad si se adivina un ID | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `endpoints` |
| Incidente de 404/permisos en marzo 2026 (#19, #24, #26) y ausencia de ventana mínima (hoy hasta 1 minuto antes) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #19, #24, #26; `transcripcion-reunion-2026-05-19.md` · `00:02:24`, `00:11:01`–`00:11:26` |
| Textos exactos ante turno pasado/ya cancelado/inexistente y requisito de token firmado o UUID no secuencial | **Hipótesis** — ningún documento define mensajes de error exactos ni el mecanismo formal de autorización del enlace |

## Contradicciones detectadas
* Ninguna contradicción entre documentos, pero existe una brecha entre la necesidad de los entrenadores (cancelaciones 15 minutos antes, entrevista Carlos) y el comportamiento actual sin ventana mínima.

## Preguntas abiertas
* ¿Se definirá una ventana mínima para cancelar (p. ej., 2 horas o 24 horas antes, o configurable por profesional), o seguirá abierto hasta el minuto previo (`transcripcion-reunion-2026-05-19.md` `00:11:01`)?
* ¿Qué mecanismo de autorización seguro (token firmado/opaco, UUID con verificación adicional) protege hoy `POST /api/public/appointments/[id]/cancel` dado el uso de *service role*?
* ¿El enlace de cancelación requiere una confirmación explícita en pantalla (botón «Confirmar cancelación») o cancela automáticamente al hacer `GET` (riesgo ante previsualizadores de correo)?
* ¿Cuál es el mensaje exacto que debe ver el cliente ante un turno pasado, ya cancelado o con enlace inválido?
