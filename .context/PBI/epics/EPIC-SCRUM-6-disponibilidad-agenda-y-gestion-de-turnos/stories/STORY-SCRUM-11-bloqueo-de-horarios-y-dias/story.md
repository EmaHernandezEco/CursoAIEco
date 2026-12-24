# Story: Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales
**ID:** SCRUM-11
**Epic:** SCRUM-6
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de contar con sesión y disponibilidad configurada (`SCRUM-10`). |
| Negociable | Sí | La UI para elegir rango y motivo opcional es flexible. |
| Valiosa | Sí | Pedido en 4 de 7 entrevistas y genera incidentes activos de soporte (`#52`, `#58`). |
| Estimable | No | **Bloqueador de definición:** no está decidido qué hacer cuando un bloqueo cubre turnos ya confirmados (`03` §4.3, `#52`, `#58`, transcripción `00:10:24`). |
| Pequeña | Sí | Cubre CRUD básico de bloqueos (`GET/POST/DELETE /api/availability/blocks`) y su efecto sobre slots. |
| Testeable | Parcial | Crear/eliminar bloqueos sobre horarios libres es testeable, pero el escenario con turnos existentes carece de comportamiento esperado acordado. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Creación de un bloqueo puntual que oculta horarios disponibles (Happy Path)
**Given** que el profesional tiene disponibilidad recurrente de lunes a viernes de `09:00` a `18:00` y no tiene turnos en el rango indicado
**When** crea un bloqueo (`POST /api/availability/blocks`) para el jueves de `14:00` a `16:00` con motivo opcional `"Turno médico"`
**Then** el sistema guarda el bloqueo en `time_blocks` y lo muestra en el listado del profesional (`GET /api/availability/blocks`)
**And** la consulta pública de disponibilidad deja de ofrecer slots dentro de `14:00–16:00` de ese jueves

### Escenario 2: Eliminación de un bloqueo y reactivación de horarios (Happy Path)
**Given** que existe un bloqueo activo para el jueves de `14:00` a `16:00` y no hay turnos confirmados en ese rango
**When** el profesional elimina el bloqueo (`DELETE /api/availability/blocks`)
**Then** el bloqueo desaparece de su agenda y los horarios comprendidos dentro de su disponibilidad recurrente vuelven a ofrecerse como disponibles

### Escenario 3: Validación de rango inválido al crear un bloqueo (Caso Borde)
**Given** que el profesional está creando un bloqueo en el panel
**When** ingresa una fecha/hora de fin anterior o igual a la de inicio, o intenta bloquear un período completamente en el pasado
**Then** el sistema rechaza la operación y muestra un mensaje de error indicando que el rango horario es inválido

### Escenario 4: Bloqueo sobre un período que ya tiene turnos confirmados — comportamiento pendiente de decisión (Regla de Negocio abierta)
**Given** que el profesional tiene al menos un turno en estado `confirmed` dentro del rango que intenta bloquear (p. ej., vacaciones de dos semanas con 14 turnos ya dados, `#52`)
**When** solicita crear el bloqueo sobre ese rango
**Then** el sistema impide nuevas reservas en ese rango
**And** *pendiente de definición por Producto:* debe acordarse si el bloqueo (a) avisa y ofrece cancelar/notificar en lote los turnos afectados, (b) bloquea la creación hasta cancelarlos, o (c) los deja confirmados con advertencia explícita al profesional

## Notas de QA
* **Riesgo de producto (#52 y #58):** hoy según Diego (`transcripcion-reunion-2026-05-19.md` `00:10:38`) los turnos previos quedan `confirmed` y el cliente sigue viéndolos confirmados aunque el profesional bloquee las fechas. Validar esto en la app con `documentar-historia` y confirmar la regla con Producto antes de cerrar el criterio definitivo.
* **Campo `reason`:** `04-notas-tecnicas.md` indica que `time_blocks.reason` existía en la base pero no se usaba en UI; verificar si ya está expuesto.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Necesidad de bloquear días u horarios (vacaciones, compromisos) en 4 de 7 entrevistas | `.context/Confluence-corporativo/02-notas-entrevistas.md` · «Para la especificación» |
| Bloqueo con inicio, fin y motivo opcional; exclusión de slots y pregunta abierta sobre turnos existentes | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §4.3 (borrador histórico) |
| Tabla `time_blocks` (`reason` sin uso), resta de bloqueos en slots y endpoints `GET/POST/DELETE /api/availability/blocks` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `slots`, `endpoints` |
| Evidencia real de soporte y confirmación de Diego de que hoy los turnos existentes quedan confirmados | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #52, #58; `transcripcion-reunion-2026-05-19.md` · `00:10:24`–`00:11:01` |
| Validación contra rangos pasados o invertidos y opciones propuestas en Escenario 4 | **Hipótesis** — no hay especificación que defina validaciones de rango pasado ni la regla definitiva sobre turnos ya reservados |

## Contradicciones detectadas
* Ninguna contradicción entre documentos, pero existe un vacío funcional crítico reconocido por todo el equipo (Escenario 4).

## Preguntas abiertas
* ¿Qué debe ocurrir cuando un profesional bloquea fechas que ya tienen turnos confirmados (#52, #58): impedir el bloqueo, cancelarlos en lote notificando a los clientes, o permitirlo mostrando un listado de turnos afectados?
* ¿Se debe habilitar y mostrar el campo `reason` (`time_blocks.reason`) en el panel del profesional?
* ¿Se permite crear bloqueos en fechas pasadas o solapados entre sí, y cómo se validan rangos de días completos?
