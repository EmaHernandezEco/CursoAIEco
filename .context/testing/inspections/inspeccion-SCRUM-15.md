# Reporte de Inspección de Requisitos: Creación de reserva sin cuenta y confirmación inmediata

**Historia:** SCRUM-15 (Epic SCRUM-7)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema y al PRD — Bloqueante (Análisis 4 y 5) | `/booking/success` anuncia `"Te hemos enviado un email de confirmación..."` y `"Revisa el link de cancelación en tu correo"`, pero en Producción los correos de reserva no llegan a Mailinator (`SCRUM-17`/`SCRUM-18`). | Alinear el flujo de reserva reparando el envío de correo transaccional y definir qué debe mostrar `/booking/success` si el envío de correo falla. |
| 2 | Casos Borde / Validación ausente (Análisis 2 y 5) | Ambos campos públicos (`"Nombre Completo"` y `"Correo Electrónico"`) carecen de límite `maxLength` (`-1`), no se define protección contra doble clic en `"Confirmar Reserva"` ni rate limiting en `POST /api/public/appointments`, y no se validó aún si el backend rechaza `start_time` en el pasado (`RN-03`). | Definir longitudes máximas (ej. 100/254 — hipótesis), exigir rechazo `400` para `start_time` pasado en backend y agregar protección contra envíos duplicados/spam. |
| 3 | Ambigüedad de negocio (`#40` / PRD §2) (Análisis 1 y 4) | `prd.md` §2 y §3 señalan que la reserva para terceros (`#40`, padres reservando para hijos) está sin definir, mientras `clients.email` es único globalmente (`04-notas-tecnicas.md`): si el mismo correo vuelve a reservar con otro nombre, no está definido si se conserva o sobrescribe `clients.name`. | Definir la regla de negocio para correos existentes con nombre diferente y para reservas a nombre de un tercero. |
| 4 | Resiliencia / Latencia (Análisis 2 y 6) | Se midió `889 ms` en `POST /api/public/appointments` con envío síncrono de correo, pero falta escenario de timeout o error `500` durante la confirmación. | Añadir escenario de manejo de error `500`/timeout preservando los datos ingresados para reintentar (hipótesis). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Reserva exitosa con confirmación inmediata y desaparición del slot (`RN-01`)
**Given** que el cliente selecciona un horario futuro libre en `/<slug>` y el profesional está dentro del límite del plan gratuito
**When** ingresa `"Nombre Completo"` (máx. 100 chars — hipótesis) y `"Correo Electrónico"` válido (máx. 254 chars — hipótesis) y pulsa `"Confirmar Reserva"`
**Then** `POST /api/public/appointments` responde HTTP `201`, crea el turno `confirmed` (reutilizando `client_id` si el correo ya existe en `clients`), redirige a `/booking/success` y oculta inmediatamente el slot reservado en `/<slug>`
**And** dispara y entrega los correos de confirmación (con enlace de cancelación) al cliente y aviso al profesional

### Escenario 2: Validación de campos vacíos, correo inválido y protección contra doble envío
**Given** que el cliente intenta confirmar con campos vacíos, correo inválido (`"sofia@"`) o hace doble clic rápido en `"Confirmar Reserva"`
**Then** impide enviar datos inválidos en cliente y servidor, y evita crear reservas duplicadas

### Escenario 3: Rechazo backend ante horario pasado (`RN-03`) o error de servidor (`500`)
**Given** que se envía `POST /api/public/appointments` con `start_time` en el pasado o ocurre un error `500`
**Then** ante horario pasado devuelve HTTP `400` sin crear el turno; ante error `500` muestra un mensaje claro conservando los datos ingresados para reintentar (hipótesis)
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — `/booking/success` promete al cliente un correo con enlace de cancelación que hoy no llega, falta validar rechazo backend de `RN-03` y no existen límites `maxLength` ni rate limiting en un endpoint público.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-15-creacion-reserva-sin-cuenta/story.md` |
| Auto-reserva sin cuenta, reserva para terceros sin definir y validaciones no especificadas | `.context/architecture/prd.md` · §2, §3 Feature 3, §4 Reserva |
| Formulario público (`maxLength: -1`), validación HTML5 `"sofia@"`, `POST /api/public/appointments` (`201`, `889 ms`, reutilización `client_id`), `/booking/success` y desaparición inmediata de `14:00` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-15-creacion-reserva-sin-cuenta/evidence/2026-12-24-reserva-confirmacion-exito.png` |
| Límites 100/254 caracteres, rechazo `400` para fecha pasada y manejo de error `500` | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **`/booking/success` vs. entrega real de correos:** la pantalla afirma que se envió el correo con el enlace de cancelación, pero no se reciben correos en Mailinator (`SCRUM-17`/`SCRUM-18`).

## Preguntas abiertas
* ¿Rechaza `POST /api/public/appointments` un `start_time` en el pasado (`RN-03`)?
* ¿Qué ocurre con `clients.name` cuando un correo ya existente reserva ingresando otro nombre (reserva para terceros `#40`)?
* ¿Qué límites de longitud y controles anti-abuso (rate limiting / doble clic) se aplicarán al endpoint público?
