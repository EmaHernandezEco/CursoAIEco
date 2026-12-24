# Reporte de Inspección de Requisitos: Cancelación pública por enlace del correo

**Historia:** SCRUM-17 (Epic SCRUM-8)
**Fecha:** 23/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema / Bloqueo operativo (Análisis 5 — Bloqueante) | Aunque `/booking/success` anuncia que se envió el correo con el enlace de cancelación (`2026-12-23-confirmacion-reserva-aviso-link-cancelacion.png`), tras >18 minutos no llegó ningún correo a Mailinator (`2026-12-23-mailinator-sin-correo-confirmacion.png`). Sin el correo, el usuario final no tiene forma de llegar a la cancelación pública (`Implementación: Sin verificar`). | Resolver la entrega real de correos transaccionales (verificación de dominio propio / configuración de Resend) y definir si el enlace de cancelación también debe mostrarse en `/booking/success` o solo por correo. |
| 2 | Ambigüedad (Análisis 1) | Expresiones como `"respuesta controlada"`, `"fácilmente adivinable"`, `"informa la situación"` y `"error de permisos"` no fijan códigos HTTP, textos esperados ni requisitos concretos de autorización del enlace. | Especificar códigos HTTP (`400`/`404`/`409` según caso — hipótesis), textos concretos y requisito explícito de token firmado/opaco de alta entropía sobre `POST /api/public/appointments/[id]/cancel`. |
| 3 | Casos Borde faltantes (Análisis 2) | No se definen: (a) protección contra bots/previsualizadores de correo si la cancelación ocurriera en `GET` en lugar de exigir confirmación explícita en pantalla (`POST`), (b) ventana mínima de cancelación (`TBD`), (c) cancelación de un turno que además cae dentro de un bloqueo activo, y (d) error `500`/pérdida de conexión al confirmar. | Agregar escenarios de confirmación explícita en dos pasos (`GET` muestra detalle + botón `POST` cancela), turno dentro de rango bloqueado y fallo de red/API. |
| 4 | Dependencia no aislada (Análisis 3) | El Escenario 1 depende íntegramente del envío exitoso de correo (`SCRUM-18`) y no define recuperación si el proveedor de correo falla o el usuario borra el correo. | Documentar explícitamente la dependencia con `SCRUM-18` y consultar a Producto si habrá un mecanismo alternativo o enlace en la pantalla de confirmación. |
| 5 | Regla no acordada en PRD (Análisis 4) | El Escenario 4 exige UUID/token firmado para mitigar el riesgo de *service role* documentado en `04-notas-tecnicas.md`, pero `prd.md` §5 indica que no hay política formal de seguridad ni autorización definida. | Elevar el mecanismo de autorización del enlace como decisión formal de arquitectura/seguridad junto con Desarrollo. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como cliente final, quiero cancelar mi turno desde un enlace seguro en el correo de confirmación sin iniciar sesión, para liberar el horario de forma autónoma sin escribir al profesional

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Cancelación pública en dos pasos sin sesión
**Given** que el cliente final recibió el enlace único de cancelación de su turno futuro `confirmed`
**When** abre el enlace en el navegador sin sesión activa
**Then** el sistema muestra el detalle del turno sin cancelarlo automáticamente por `GET` y presenta un botón explícito de confirmación
**When** confirma la cancelación (`POST /api/public/appointments/[id]/cancel`)
**Then** el turno cambia a `cancelled`, el slot vuelve a ofrecerse (si no existe bloqueo activo), se muestra confirmación visual y se notifica al profesional

### Escenario 2: Rechazo de cancelación de turno pasado o fuera de ventana permitida
**Given** que el turno ya pasó (o incumple la ventana mínima si Producto define una — actualmente `TBD`)
**When** el cliente abre el enlace o invoca la cancelación
**Then** el sistema rechaza la operación (HTTP `400` — hipótesis) sin modificar el turno y muestra un mensaje claro

### Escenario 3: Enlace de turno ya cancelado o token/ID inválido
**Given** que el turno ya está en estado `cancelled` o el identificador/token es inválido o inexistente
**When** el cliente abre el enlace o invoca `POST /api/public/appointments/[id]/cancel`
**Then** ante turno ya cancelado informa el estado sin enviar correos duplicados (HTTP `409` o respuesta idempotente — hipótesis)
**And** ante identificador/token inválido responde HTTP `404` con mensaje controlado sin error `500` ni fuga de datos

### Escenario 4: Autorización segura del enlace público (mitigación de *service role*)
**Given** que el endpoint público opera con *service role* para eludir RLS
**When** se genera el enlace de cancelación
**Then** el enlace incluye un token opaco/firmado no secuencial (mín. 128 bits de entropía — hipótesis) y rechaza peticiones sin token válido
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — entrega de correo con enlace de cancelación no observada en Producción (impide verificar la funcionalidad) + riesgo crítico de seguridad (*service role*) y ventana mínima sin definir.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados e historial INVEST | `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/story.md` |
| Alcance de cancelación por enlace, ventana no definida y correo en dominio no verificado | `.context/architecture/prd.md` · §3 Feature 4, §4 Cancelación, §5 Correo |
| Pantalla `/booking/success` indicando buscar el enlace de cancelación en el correo | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/evidence/2026-12-23-confirmacion-reserva-aviso-link-cancelacion.png` |
| Buzón descartable del cliente sin correo de confirmación tras >18 min de la reserva | **Observado** — Producción (`https://cita-ai.vercel.app/` + Mailinator), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/stories/STORY-SCRUM-17-cancelacion-publica-por-enlace/evidence/2026-12-23-mailinator-sin-correo-confirmacion.png` |
| Flujo en dos pasos (`GET` + `POST`), códigos HTTP `400`/`404`/`409` y token de ≥ 128 bits | **Hipótesis** — propuesta de corrección QA sin documento que lo respalde |

## Contradicciones detectadas
* **`05-hilo-mail-cambio-de-alcance.md` + `nota-ambientes-y-accesos.md` vs. Producción:** los documentos indican que los correos con enlace de cancelación funcionan y pueden abrirse en Mailinator; en Producción el 23/12/2026 no llegó ningún correo de reserva al cliente ni al profesional en Mailinator.

## Preguntas abiertas
* ¿Por qué Producción no entregó el correo de confirmación ni el enlace de cancelación a Mailinator el 23/12/2026?
* ¿Cuál es la ruta real y el mecanismo de autorización (token firmado vs. ID simple) de la pantalla y endpoint de cancelación pública?
* ¿Debe exigirse confirmación explícita en pantalla (`GET` → botón `POST`) para evitar cancelaciones accidentales por previsualizadores de correo?
* ¿Se definirá una ventana mínima de cancelación (`TBD`, hoy hasta 1 minuto antes)?
