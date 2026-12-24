# Story: Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes
**ID:** SCRUM-16
**Epic:** SCRUM-7
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Refuerza y valida reglas críticas de integridad sobre `SCRUM-15`. |
| Negociable | Sí | La implementación técnica (transacción/función en PostgreSQL o constraint de exclusión) es negociable con desarrollo. |
| Valiosa | Sí | Previene dobles reservas, identificadas en el kickoff como el problema más humillante para el profesional (tickets `#33` y `#35`). |
| Estimable | Parcial | Sigue sin confirmarse la causa raíz del primer caso de turno duplicado (`#33` / transcripción `00:03:42`) y falta aprobar el mecanismo atómico en PostgreSQL. |
| Pequeña | Parcial | Combina dos mecanismos de integridad distintos (concurrencia y zonas horarias); si la remediación técnica requiere trabajo separado en DB, conviene dividir en dos historias. |
| Testeable | Sí | Verificable mediante dos clientes concurrentes sobre el mismo slot y pruebas con distintas zonas horarias de navegador. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Rechazo controlado cuando otro cliente tomó el horario segundos antes (Happy Path de control `RN-02`)
**Given** que dos clientes A y B consultaron la disponibilidad y ven libre el horario de mañana a las `10:00`
**And** el cliente A completa y confirma la reserva a las `10:00` primero
**When** el cliente B intenta confirmar el mismo horario de las `10:00` habiendo ingresado su nombre `"Sofía"` y correo `"sofia@mailinator.com"`
**Then** el sistema rechaza la reserva del cliente B sin crear un segundo turno confirmado en `appointments`
**And** muestra el mensaje `"¡Casi! Parece que alguien más reservó este horario. Por favor, elegí otro."`
**And** actualiza el calendario quitando las `10:00` y conserva `"Sofía"` y `"sofia@mailinator.com"` en el formulario

### Escenario 2: Dos solicitudes estrictamente simultáneas sobre el mismo slot (Regla de Negocio / Concurrencia)
**Given** que el horario de mañana a las `16:00` está disponible
**When** dos solicitudes `POST /api/public/appointments` para ese profesional y horario llegan al backend al mismo instante
**Then** exactamente una reserva se confirma en `appointments` y la segunda falla limpiamente sin generar superposición ni error 500 genérico

### Escenario 3: Reserva desde un huso horario distinto al del profesional (Caso Borde — Ticket #35)
**Given** que un profesional opera en huso horario de Argentina (`UTC-3`) y atiende a las `16:00` hora local
**And** un cliente en México (`UTC-6`) reserva ese turno por la página pública
**When** un segundo cliente (en Argentina o en Chile) consulta la disponibilidad e intenta reservar el mismo instante
**Then** el instante reservado queda bloqueado para todos los clientes independientemente de su huso horario y el profesional ve un único turno en su horario correcto (`16:00` local)

### Escenario 4: Consistencia frente a turnos cargados desde otro flujo (Caso Borde — Ticket #33)
**Given** que ya existe un turno `confirmed` a las `10:00` para el profesional (sea por reserva pública o cargado manualmente por el profesional)
**When** un cliente intenta reservar las `10:00` desde la página pública
**Then** el horario no se ofrece como disponible y cualquier intento directo contra `POST /api/public/appointments` es rechazado

## Notas de QA
* **Riesgo técnico conocido:** `04-notas-tecnicas.md` advierte que la reserva usa doble verificación sin transacción atómica en PostgreSQL; el Escenario 2 es especialmente propenso a fallar hasta implementar una función/constraint en DB.
* **Pruebas de zona horaria:** en Playwright se puede emular `timezoneId` (ej. `America/Mexico_City`, `America/Santiago`, `America/Argentina/Buenos_Aires`) para validar el Escenario 3 sin salir del mismo equipo.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Regla `RN-02`, mensaje exacto de colisión, recarga de calendario y conservación de datos ingresados | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.2; `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #41 |
| Doble verificación sin transacción atómica y advertencia sobre timestamps y zonas horarias (Argentina, México, Chile) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `la reserva`, `los horarios` |
| Dos incidentes de turnos duplicados (#33 y #35); segundo resuelto por zona horaria en abril 2026 y causa del primero sin confirmar | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #33, #35; `transcripcion-reunion-2026-05-19.md` · `00:03:08`–`00:03:58` |
| Garantía atómica ante solicitudes estrictamente simultáneas sin error 500 y código HTTP esperado (p. ej., 409) | **Hipótesis** — `04-notas-tecnicas.md` menciona una función de PostgreSQL como mejora pendiente pero no hay contrato HTTP especificado |

## Contradicciones detectadas
* **Causa de los turnos duplicados:** `06-tickets-soporte-resumen.md` (#33) indica que ambos clientes reservaron por el link y `resumen-automatico-reunion-2026-05-19.md` da ambos casos por resueltos por zona horaria; `transcripcion-reunion-2026-05-19.md` (`00:03:16`–`00:03:58`) aclara que en el primer caso uno fue cargado a mano por la profesional y Diego admitió que asumió la causa. Se toma la transcripción: causa del primer caso aún sin confirmar.

## Preguntas abiertas
* ¿Cuál fue la causa real del primer caso de turno duplicado (`#33`, donde uno se cargó a mano y otro por enlace)?
* ¿Cuándo se implementará una transacción atómica o restricción de exclusión en PostgreSQL para cerrar completamente la ventana de carrera en `POST /api/public/appointments`?
* ¿Cómo se almacena y selecciona la zona horaria del profesional (es un campo de configuración, se detecta del navegador o está fija)?
* ¿Qué código HTTP y formato de respuesta debe devolver `POST /api/public/appointments` ante colisión de concurrencia?
