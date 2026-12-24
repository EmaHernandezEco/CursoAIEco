# Story: Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional
**ID:** SCRUM-15
**Epic:** SCRUM-7
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero seleccionar un horario disponible e ingresar mi nombre y correo electrónico para confirmar un turno, para obtener una confirmación inmediata sin esperar respuesta del profesional.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de disponibilidad pública visible (`SCRUM-14`). |
| Negociable | Sí | La UI del formulario y de la pantalla de confirmación admite ajustes preservando los dos únicos campos (nombre y correo). |
| Valiosa | Sí | Es el flujo central de conversión y auto-reserva del producto. |
| Estimable | Parcial | Faltan reglas exactas de validación/errores del formulario (`prd.md` §4), tratamiento de reserva para terceros (`#40`) y rate limiting en el endpoint público. |
| Pequeña | Sí | Abarca selección de horario, envío de nombre/correo, creación del turno confirmado y pantalla de confirmación. |
| Testeable | Sí | Verificable por creación de turno `confirmed`, desaparición inmediata del slot (`RN-01`) y validaciones de entrada. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Reserva exitosa sin cuenta y confirmación inmediata (Happy Path)
**Given** que un cliente final sin sesión abre la página pública del profesional y selecciona un horario futuro disponible
**And** el profesional no ha alcanzado el límite del plan gratuito (o el cliente ya figura entre sus 10 clientes)
**When** ingresa nombre `"Sofía Gómez"` y correo válido `"sofia.gomez@mailinator.com"` y confirma la reserva (`POST /api/public/appointments`)
**Then** el sistema busca o crea el registro del cliente en `clients` e inserta el turno en `appointments` en estado `confirmed` (sin aprobación previa)
**And** muestra una página de confirmación con el detalle del turno reservado
**And** el horario reservado deja de ofrecerse inmediatamente como disponible (`RN-01`) y se disparan los correos al cliente y al profesional

### Escenario 2: Reserva de un cliente existente reutilizando su registro por correo (Regla de Negocio)
**Given** que `"sofia.gomez@mailinator.com"` ya existía en `clients` (por haber reservado antes con el mismo u otro profesional)
**When** vuelve a reservar un nuevo turno con ese mismo correo electrónico
**Then** el sistema asocia el nuevo turno al registro de cliente existente sin fallar por restricción de unicidad en `clients.email`

### Escenario 3: Validación de campos obligatorios y formato de correo (Caso Borde)
**Given** que el cliente seleccionó un horario disponible en el portal público
**When** intenta confirmar con el nombre vacío, con un correo vacío o con un correo de formato inválido (p. ej., `"sofia@"`)
**Then** el sistema impide enviar la reserva, no crea ningún registro en `appointments` ni en `clients` y muestra mensajes de validación en los campos inválidos

### Escenario 4: Intento de reservar un horario pasado vía manipulación de solicitud (Caso Borde)
**Given** que un horario ya quedó en el pasado (o se invoca directamente `POST /api/public/appointments` con un `start_time` pasado)
**When** se envía la solicitud de reserva
**Then** el sistema rechaza la operación en el backend sin crear el turno (`RN-03`)

## Notas de QA
* **Latencia síncrona:** `nota-ambientes-y-accesos.md` advierte que el envío de correos ocurre dentro del request de reserva; medir tiempo de respuesta y observar si hay doble envío por clics repetidos en el botón Confirmar.
* **Ambiente real:** toda reserva en Producción crea un turno real y envía correos reales; usar casillas descartables (Mailinator) solo en entorno autorizado.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Reserva sin cuenta (solo nombre y mail), confirmación inmediata y aviso al profesional | `.context/architecture/prd.md` · §3 Feature 3, §4 Reserva; `.context/Confluence-corporativo/01-minuta-kickoff.md` |
| Flujo paso a paso, `RN-01` (sin superposición), `RN-03` (solo hacia adelante), estado inicial `confirmed` sin aprobación | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.1, §5.2, §9 (borrador histórico) |
| `POST /api/public/appointments`, búsqueda/alta por `clients.email` único global, inserción de turno y correos síncronos | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `endpoints`, `la reserva`, `mails` |
| Validaciones exactas de longitud/formato, textos de error del formulario público, protección contra doble clic y comportamiento al cambiar el nombre de un correo existente | **Hipótesis** — `.context/architecture/prd.md` §4 indica explícitamente que validaciones y errores no están especificados |

## Contradicciones detectadas
* **Unicidad global de `clients.email` vs. clientes por profesional:** `04-notas-tecnicas.md` advierte que `clients.email` es único globalmente, por lo que una persona que reserva con dos profesionales comparte un único registro `clients` (incluyendo un solo `name`). Se registra como riesgo para confirmar cómo se maneja si el mismo correo reserva con otro nombre (p. ej., madre reservando para dos hijos).

## Preguntas abiertas
* ¿Cuáles son las reglas exactas de validación (longitudes, caracteres permitidos) y mensajes de error del formulario público de reserva?
* ¿Cómo debe manejarse cuando una persona reserva para otra (p. ej., madre/padre para un hijo, entrevista #6 y ticket `#40`), dado que solo se pide nombre y correo y `clients.email` es único global?
* ¿Qué ocurre si un correo ya registrado en `clients` vuelve a reservar ingresando un nombre diferente: se mantiene el nombre original o se sobrescribe globalmente?
* ¿Se agregará protección contra envíos duplicados (doble clic) y rate limiting en `POST /api/public/appointments`?
