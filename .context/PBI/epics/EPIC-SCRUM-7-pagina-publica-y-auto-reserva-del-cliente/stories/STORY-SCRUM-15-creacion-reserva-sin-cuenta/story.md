# Story: Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional
**ID:** SCRUM-15
**Epic:** SCRUM-7
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de disponibilidad pública visible (`SCRUM-14`). |
| Negociable | Sí | La UI del formulario y de `/booking/success` admite ajustes preservando los dos campos (`Nombre Completo` y `Correo Electrónico`). |
| Valiosa | Sí | Es el flujo central de conversión y auto-reserva del producto. |
| Estimable | Parcial | Se verificó en vivo el flujo completo (`POST /api/public/appointments` → `201` en 889 ms, reutilización de `client_id`, `/booking/success` y desaparición inmediata del slot); siguen pendientes límite de longitud de campos (`maxLength: -1`), reserva para terceros (`#40`), rechazo de fecha pasada en `POST` (`RN-03`) y rate limiting. |
| Pequeña | Sí | Abarca selección de horario, envío de nombre/correo, creación del turno confirmado y pantalla de confirmación. |
| Testeable | Sí | Verificable por creación de turno `confirmed`, reutilización de cliente, desaparición inmediata del slot (`RN-01`) y validaciones de entrada. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Reserva exitosa sin cuenta y confirmación inmediata (Happy Path)
**Given** que un cliente final sin sesión abre `https://cita-ai.vercel.app/<slug>` y selecciona un horario futuro disponible (p. ej., `14:00`)
**And** el profesional no ha alcanzado el límite del plan gratuito (o el cliente ya figura entre sus 10 clientes)
**When** completa `"Nombre Completo"` y `"Correo Electrónico"` válidos y pulsa `"Confirmar Reserva"` (`POST /api/public/appointments`)
**Then** el sistema devuelve HTTP `201`, crea el turno en `appointments` en estado `confirmed` (sin aprobación previa) y redirige a `/booking/success` mostrando profesional, fecha y hora confirmada (`"¡Cita Confirmada!"`)
**And** el horario reservado deja de ofrecerse inmediatamente como disponible en la página pública (`RN-01`)
**And** se envían los correos de confirmación al cliente y aviso al profesional *(entrega de correo actualmente bloqueada en Producción — ver `SCRUM-18`)*

### Escenario 2: Reserva de un cliente existente reutilizando su registro por correo (Regla de Negocio)
**Given** que `"qa-cliente-20261223@mailinator.com"` ya existía en `clients` (`client_id: 7ba7a486-ca6a-4697-b996-969b4c3fc80c`)
**When** vuelve a reservar un nuevo turno con ese mismo correo electrónico
**Then** `POST /api/public/appointments` asocia el nuevo turno al `client_id` existente y devuelve HTTP `201` sin fallar por restricción de unicidad en `clients.email`

### Escenario 3: Validación de campos obligatorios, formato de correo y longitud (Caso Borde)
**Given** que el cliente seleccionó un horario disponible en el portal público
**When** intenta confirmar con `"Nombre Completo"` vacío, con `"Correo Electrónico"` vacío o inválido (p. ej., `"sofia@"`), o con cadenas excesivamente largas
**Then** ante campos vacíos o correo inválido el formulario impide enviar `POST /api/public/appointments` mostrando la validación correspondiente
**And** *[PENDIENTE DE DEFINIR — Hipótesis]* define límites máximos de longitud para nombre y correo *(hoy ambos inputs tienen `maxLength: -1`)*

### Escenario 4: Intento de reservar un horario pasado vía manipulación de solicitud (Caso Borde — `RN-03`)
**Given** que un horario ya quedó en el pasado (o se invoca directamente `POST /api/public/appointments` con un `start_time` pasado, dado que `GET /api/public/availability` hoy devuelve fechas pasadas)
**When** se envía la solicitud de reserva
**Then** el sistema rechaza la operación en el backend con HTTP `400` sin crear el turno (`RN-03`) *(comportamiento backend pendiente de verificar en Capa API — Hipótesis)*

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Al seleccionar el horario `14:00` en `/qa-curso-eco-2026-147`, despliega `"Resumen del turno: jueves, 24 de diciembre a las 14:00 hs"`, dos campos obligatorios sin `maxLength` (`"Nombre Completo"`, placeholder `"Ej: Sofía García"`, y `"Correo Electrónico"`, placeholder `"sofia@ejemplo.com"`), y botones `"Confirmar Reserva"` y `"Cambiar horario"` | `evidence/2026-12-24-reserva-formulario-inicial.png` | Coincide con solicitar únicamente nombre y correo (`prd.md` §3 Feature 3, `03-especificacion-funcional-v0.3.md` §5.1); **ningún documento especificaba** longitudes máximas ni el botón `"Cambiar horario"` |
| Al ingresar `"sofia@"` y pulsar `"Confirmar Reserva"`, la validación HTML5 nativa bloquea el envío (`"Introduce texto detrás del signo \"@\". La dirección \"sofia@\" está incompleta."`) sin disparar peticiones HTTP | `evidence/2026-12-24-reserva-validacion-email-invalido.png` | `prd.md` §4 señalaba que validaciones y errores no estaban especificados; se confirma validación HTML5 nativa en cliente |
| Al confirmar con cliente existente (`QA Cliente Eco` / `qa-cliente-20261223@mailinator.com`), `POST /api/public/appointments` responde HTTP `201` en `889 ms` reutilizando `client_id: 7ba7a486-ca6a-4697-b996-969b4c3fc80c`, crea `status: "confirmed"` y redirige a `/booking/success?date=2026-12-24&time=14%3A00&professional=QA+Curso+Eco+2026` mostrando `"¡Cita Confirmada!"`, profesional, fecha, hora y mención al email de confirmación/cancelación | `evidence/2026-12-24-reserva-confirmacion-exito.png` | Coincide con `POST /api/public/appointments`, confirmación inmediata sin aprobación y reutilización por `clients.email` (`04-notas-tecnicas.md`, `03` §5.1/§9); sin embargo el correo anunciado sigue sin llegar a Mailinator (`SCRUM-17`/`SCRUM-18`) |
| Al volver a `/qa-curso-eco-2026-147` tras confirmar la reserva de las `14:00`, el listado de `"Turnos Disponibles"` para `24/12/2026` ofrece `11:00`, `12:00`, `13:00`, `15:00` y `16:00`, desapareciendo inmediatamente las `14:00` | `evidence/2026-12-24-reserva-slot-ocupado-desaparece.png` | Coincide con `RN-01` (`03-especificacion-funcional-v0.3.md` §5.2) |

## Notas de QA
* **Latencia observada:** `889 ms` en `POST /api/public/appointments` (`201 Created`).
* **Pendiente por verificar:** rechazo en backend de `POST /api/public/appointments` con `start_time` en el pasado (`RN-03`, crítico dado que `SCRUM-14` mostró que `GET /api/public/availability` sí devuelve slots en fechas pasadas), comportamiento al enviar un nombre distinto para un correo existente (`#40`), protección contra doble clic y rate limiting.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Reserva sin cuenta (solo nombre y mail), confirmación inmediata y aviso al profesional | `.context/architecture/prd.md` · §3 Feature 3, §4 Reserva; `.context/Confluence-corporativo/01-minuta-kickoff.md` |
| Flujo paso a paso, `RN-01` (sin superposición), `RN-03` (solo hacia adelante), estado inicial `confirmed` sin aprobación | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.1, §5.2, §9 (borrador histórico) |
| `POST /api/public/appointments`, búsqueda/alta por `clients.email` único global, inserción de turno y correos síncronos | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `endpoints`, `la reserva`, `mails` |
| Formulario público de 2 campos sin `maxLength` y botones `"Confirmar Reserva"` / `"Cambiar horario"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-reserva-formulario-inicial.png` |
| Validación HTML5 nativa ante formato de correo incompleto (`"sofia@"`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-reserva-validacion-email-invalido.png` |
| `POST /api/public/appointments` (`201`, `889 ms`), reutilización de `client_id` existente y pantalla `/booking/success` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-reserva-confirmacion-exito.png` |
| Desaparición inmediata del slot `14:00` en `/qa-curso-eco-2026-147` tras confirmar (`RN-01`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-reserva-slot-ocupado-desaparece.png` |
| Límites de longitud de campos, rechazo backend `400` para fecha pasada, doble clic y cambio de nombre de cliente existente | **Hipótesis** — `.context/architecture/prd.md` §4 indica explícitamente que validaciones y errores no están especificados |

## Contradicciones detectadas
* **Mensaje de correo enviado en `/booking/success` vs. entrega real:** `/booking/success` afirma `"Te hemos enviado un email de confirmación..."` y `"Revisa el link de cancelación en tu correo"`, pero en Producción los correos transaccionales no llegan a Mailinator (`SCRUM-17`/`SCRUM-18`).
* **Unicidad global de `clients.email` vs. clientes por profesional:** `04-notas-tecnicas.md` advierte que `clients.email` es único globalmente, por lo que una persona que reserva con dos profesionales comparte un único registro `clients` (incluyendo un solo `name`).

## Preguntas abiertas
* ¿Cuáles son los límites máximos de longitud y caracteres permitidos en `"Nombre Completo"` y `"Correo Electrónico"` (hoy `maxLength: -1`)?
* ¿Rechaza `POST /api/public/appointments` un `start_time` en el pasado (`RN-03`), dado que `GET /api/public/availability` sí devuelve slots de `2025-12-18`?
* ¿Cómo debe manejarse cuando una persona reserva para otra (p. ej., madre/padre para un hijo, entrevista #6 y ticket `#40`), dado que `clients.email` es único global?
* ¿Qué ocurre si un correo ya registrado en `clients` vuelve a reservar ingresando un nombre diferente: se mantiene el nombre original o se sobrescribe globalmente?
* ¿Se agregará protección contra envíos duplicados (doble clic) y rate limiting en `POST /api/public/appointments`?
