# Story: Como cliente final nuevo, quiero recibir un mensaje claro si el profesional alcanzó el límite de su plan gratuito, para saber que debo contactarlo directamente en lugar de pensar que ocurrió un error
**ID:** SCRUM-22
**Epic:** SCRUM-9
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final nuevo, quiero recibir un mensaje claro si el profesional alcanzó el límite de su plan gratuito, para saber que debo contactarlo directamente en lugar de pensar que ocurrió un error.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de que la regla de bloqueo (`SCRUM-21`) devuelva `LIMIT_REACHED` (403). |
| Negociable | Sí | La redacción y el diseño del aviso son negociables (y prioritarios de mejorar según `#61`). |
| Valiosa | Sí | Sol advierte en `#61` que este es el problema más importante del límite: el cliente no entiende qué pasó y el profesional pierde la reserva. |
| Estimable | Parcial | Falta definir si se mantendrá el texto de v0.3 o se redactará un mensaje más claro, y si se mostrará antes o después de elegir horario. |
| Pequeña | Sí | Cubre el manejo en frontend del rechazo `LIMIT_REACHED` para el cliente #11. |
| Testeable | Sí | Verificable simulando reserva de cliente #11 contra un profesional en el tope y comprobando mensaje y slot intacto. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Mensaje claro al cliente número 11 al intentar reservar (Happy Path de bloqueo)
**Given** que un profesional en plan gratuito ya tiene 10 clientes únicos registrados
**And** un cliente nuevo (número 11) abre la página pública, elige un horario disponible e ingresa su nombre y correo
**When** intenta confirmar la reserva (`POST /api/public/appointments` devuelve `403 LIMIT_REACHED`)
**Then** la interfaz bloquea la reserva y muestra el mensaje `"Este profesional no puede aceptar nuevos clientes a través de esta plataforma en este momento. Por favor, contactalo directamente."`
**And** no expone códigos técnicos internos (`403`, `LIMIT_REACHED`) ni errores genéricos de servidor

### Escenario 2: Integridad del horario tras el intento bloqueado (Regla de Negocio)
**Given** que el cliente número 11 recibió el bloqueo por límite al intentar reservar mañana a las `11:00`
**When** uno de los 10 clientes existentes del profesional consulta la disponibilidad para mañana a las `11:00`
**Then** el horario de las `11:00` sigue apareciendo disponible y puede ser reservado normalmente por el cliente existente

### Escenario 3: Cliente que ingresó mal su propio correo y luego corrige al correo ya registrado (Caso Borde)
**Given** que un cliente existente entre los 10 escribió por error un correo distinto y recibió el aviso de límite
**When** corrige el campo de correo electrónico a su correo previamente registrado y vuelve a confirmar el mismo horario
**Then** el sistema acepta la reserva normalmente sin quedar bloqueado en un estado de error permanente

## Notas de QA
* **Usabilidad (#61):** verificar en el producto real si el mensaje actual se muestra con un `alert` nativo (mencionado en `04-notas-tecnicas.md`: *«toasts, hoy uso alerts nativos»*) o en un componente visual de la página, y documentar si confunde al cliente.
* **Probar también en móvil:** la reserva de `#61` involucró un entrenador y contacto por Instagram; validar lectura clara en pantalla móvil.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Texto exacto del mensaje para el cliente número 11 al alcanzar el límite | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §8.2 (borrador histórico); `.context/architecture/prd.md` · §3 Feature 5 |
| Respuesta backend `LIMIT_REACHED` (HTTP 403) antes de insertar turno | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `la reserva`, `limite del plan gratuito` |
| Fricción real en soporte: el cliente #11 no entendió qué pasó y el profesional perdió la reserva | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #61 |
| Uso de `alert` nativos en vez de toasts | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `lo que no esta hecho` |
| No exposición de códigos técnicos, recuperación tras corregir el correo en el formulario y posible mejora de redacción | **Hipótesis** — ningún documento define la recuperación en el formulario ni un nuevo texto mejorado frente a v0.3 |

## Contradicciones detectadas
* Ninguna contradicción documental, pero el ticket `#61` evidencia que el mensaje/experiencia actual no cumple el objetivo de claridad para el cliente final.

## Preguntas abiertas
* ¿Se actualizará el texto del mensaje mostrado al cliente #11 para evitar la confusión reportada en `#61` (y se mostrará algún dato de contacto del profesional)?
* ¿Se notificará al profesional en tiempo real cuando un cliente #11 es bloqueado para que no pierda la oportunidad de negocio (`#61`)?
* ¿Se reemplazará el `alert` nativo por un componente visual claro integrado en el formulario de reserva?
