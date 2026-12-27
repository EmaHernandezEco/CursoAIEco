# Story: Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes
**ID:** SCRUM-16
**Epic:** SCRUM-7
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Refuerza y valida reglas críticas de integridad sobre `SCRUM-15`. |
| Negociable | Sí | La implementación técnica (transacción/función en PostgreSQL, caché/revalidación y visualización de zona horaria) es negociable con desarrollo. |
| Valiosa | Sí | Previene dobles reservas, identificadas en el kickoff como el problema más humillante para el profesional (tickets `#33` y `#35`). |
| Estimable | Parcial | Se verificó en vivo el rechazo `409 SLOT_OCCUPIED` con conservación de datos (`#41`), pero emergieron **dos brechas graves en zona horaria/caché** (`America/Mexico_City` mostró etiquetas en `UTC-3` sin indicarlo y además reapareció el slot `14:00` ya ocupado); sigue pendiente también la causa de `#33` y la transacción atómica en DB. |
| Pequeña | Parcial | Combina dos mecanismos de integridad distintos (concurrencia/colisión y zonas horarias/caché); conviene dividirla si las remediaciones técnicas van en sprints distintos. |
| Testeable | Sí | Verificable con dos sesiones sobre el mismo slot, solicitudes concurrentes en entorno aislado y emulación de `timezoneId` en Playwright. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Rechazo controlado cuando otro cliente tomó el horario segundos antes (Happy Path de control `RN-02`)
**Given** que dos clientes A y B consultaron la disponibilidad y ven libre el horario de las `14:00`
**And** el cliente A completa y confirma la reserva a las `14:00` primero
**When** el cliente B intenta confirmar el mismo horario de las `14:00` habiendo ingresado su nombre `"QA Cliente Colision"` y correo `"qa-cliente-20261223@mailinator.com"`
**Then** el sistema rechaza la reserva del cliente B devolviendo HTTP `409` (`code: "SLOT_OCCUPIED"`) sin crear un segundo turno confirmado en `appointments`
**And** muestra el mensaje claro de colisión (`"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro."` observado en Producción; alinear redacción con v0.3 si aplica)
**And** conserva el nombre y correo ingresados en el formulario y permite elegir otro horario actualizado *(hoy permanece en el formulario requiriendo pulsar `"Cambiar horario"`)*

### Escenario 2: Dos solicitudes estrictamente simultáneas sobre el mismo slot (Regla de Negocio / Concurrencia)
**Given** que un horario futuro está disponible
**When** dos solicitudes `POST /api/public/appointments` para ese profesional y horario llegan al backend al mismo instante
**Then** exactamente una reserva se confirma en `appointments` (HTTP `201`) y la segunda falla limpiamente con HTTP `409` (`SLOT_OCCUPIED`) sin generar superposición ni error `500` *(pendiente de probar en entorno aislado con transacción/constraint en PostgreSQL — Hipótesis)*

### Escenario 3: Visualización y bloqueo consistente desde otro huso horario (Caso Borde — Ticket #35)
**Given** que el profesional opera en `UTC-3` (Argentina) y el turno de las `14:00` (`17:00Z`) ya fue reservado
**When** un cliente en otro huso horario (p. ej., `America/Mexico_City`, `UTC-6`) consulta `https://cita-ai.vercel.app/<slug>`
**Then** el sistema presenta explícitamente la zona horaria (o convierte las etiquetas a la zona horaria del visitante) para evitar desfases de 3 horas
**And** el horario ya reservado (`17:00Z`) **no aparece como disponible** en ningún contexto/navegador *(hoy fallando en Producción: en `America/Mexico_City` las etiquetas salieron fijas en `UTC-3` sin aclaración y `14:00` reapareció como disponible tras haberse reservado)*

### Escenario 4: Consistencia frente a turnos cargados desde otro flujo (Caso Borde — Ticket #33)
**Given** que ya existe un turno `confirmed` a una hora determinada para el profesional
**When** un cliente intenta reservar ese mismo horario desde la página pública o invocando `POST /api/public/appointments`
**Then** el horario no se ofrece como disponible y cualquier intento directo es rechazado con HTTP `409`

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Al intentar confirmar en la pestaña B el horario `14:00` segundos después de que la pestaña A lo reservara, `POST /api/public/appointments` devuelve HTTP `409` con `{"error":"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro.","code":"SLOT_OCCUPIED"}`, la UI muestra ese texto en rojo y **conserva los valores ingresados** en `"Nombre Completo"` y `"Correo Electrónico"` (permanece en el formulario con botón `"Cambiar horario"` sin recargar automáticamente la grilla) | `evidence/2026-12-24-colision-horario-tomado.png` | Coincide con `RN-02` y la conservación de datos de `#41` (`03-especificacion-funcional-v0.3.md` §5.2); difiere levemente en el texto literal (`"¡Casi! Parece que alguien más..."` en v0.3) y en que no recarga automáticamente el calendario hasta pulsar `"Cambiar horario"` |
| Al abrir `/qa-curso-eco-2026-147` en un contexto limpio con `timezoneId: America/Mexico_City` (`UTC-6`) instantes después de reservar las `14:00` (`17:00Z`), `GET /api/public/availability?...&date=2026-12-24` devolvió `200` con etiquetas fijas en `UTC-3` (`14:00Z` etiquetado `"11:00"`, sin mostrar ninguna zona horaria en pantalla) **y además volvió a mostrar el slot `"14:00"` (`17:00Z`) ya reservado como disponible** | `evidence/2026-12-24-zona-horaria-mexico.png` | **Contradice** `03-especificacion-funcional-v0.3.md` (`RN-01`) y el cierre reportado de `#35` (`06-tickets-soporte-resumen.md`): los clientes en otros husos ven horarios en hora argentina sin advertencia y un contexto nuevo recibió disponibilidad desactualizada/cacheada mostrando un slot ya ocupado |

## Notas de QA
* **Hallazgo crítico de caché / zona horaria:** investigar en Capa API (`exploratory-api-test.md`) si `GET /api/public/availability` responde con `cache-control` / caché de Vercel Edge devolviendo slots viejos tras una reserva, además del hardcoding de etiquetas `label` en `UTC-3` sin indicador de zona horaria.
* **Pendiente por ejecutar en entorno aislado:** prueba de concurrencia estrictamente simultánea (`Escenario 2`, prohibida en Producción sin entorno aislado ni transacción atómica).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Regla `RN-02`, mensaje de colisión, recarga de calendario y conservación de datos ingresados | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.2; `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #41 |
| Doble verificación sin transacción atómica y advertencia sobre timestamps y zonas horarias (Argentina, México, Chile) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `la reserva`, `los horarios` |
| Dos incidentes de turnos duplicados (#33 y #35); segundo resuelto por zona horaria en abril 2026 y causa del primero sin confirmar | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #33, #35; `transcripcion-reunion-2026-05-19.md` · `00:03:08`–`00:03:58` |
| Respuesta HTTP `409` (`SLOT_OCCUPIED`), texto literal `"Lo sentimos, este horario acaba de ser reservado..."` y conservación de nombre y correo en el formulario | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-colision-horario-tomado.png` |
| Etiquetas `label` fijas en `UTC-3` sin indicación de huso horario en `America/Mexico_City` y reaparición del slot `14:00` ya reservado en contexto nuevo | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-zona-horaria-mexico.png` |
| Garantía atómica en PostgreSQL ante solicitudes estrictamente simultáneas sin error `500` y recarga automática del calendario | **Hipótesis** — `04-notas-tecnicas.md` menciona una función de PostgreSQL como mejora pendiente |

## Contradicciones detectadas
* **Estado del ticket `#35` (zonas horarias) y `RN-01`:** `06-tickets-soporte-resumen.md` (`#35`) daba por resuelto el problema de husos horarios en abril 2026; sin embargo, en Producción (24/12/2026) un visitante en `America/Mexico_City` (`UTC-6`) ve las etiquetas en hora de Argentina (`UTC-3`) sin ninguna leyenda de huso horario, y además recibió el slot `14:00` ya reservado como disponible (posible caché en `GET /api/public/availability`).
* **Causa de los turnos duplicados (`#33`):** `06-tickets-soporte-resumen.md` (#33) indica que ambos clientes reservaron por el link, mientras `transcripcion-reunion-2026-05-19.md` (`00:03:16`–`00:03:58`) aclara que en el primer caso uno fue cargado a mano y Diego asumió la causa.

## Preguntas abiertas
* ¿Por qué `GET /api/public/availability` volvió a mostrar el slot `14:00` (`17:00Z`) ya reservado al abrir un contexto nuevo en `America/Mexico_City` (caché HTTP/Next.js/Vercel sin `no-store`)?
* ¿Las etiquetas horarias de la página pública deben convertirse a la zona horaria del navegador del cliente o mostrarse fijas en la zona horaria del profesional con una etiqueta visible (p. ej., `Hora de Argentina UTC-3`)?
* ¿Cuál fue la causa real del primer caso de turno duplicado (`#33`) y cuándo se implementará una transacción atómica o restricción de exclusión en PostgreSQL?
* ¿Debe la UI recargar automáticamente la grilla de horarios tras un error `409 SLOT_OCCUPIED` o mantener el flujo actual con el botón `"Cambiar horario"`?
