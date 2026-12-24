# Story: Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes
**ID:** SCRUM-10
**Epic:** SCRUM-6
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere sesión profesional activa (`SCRUM-3`). |
| Negociable | Sí | La interfaz de carga semanal es flexible siempre que respete la simplicidad radical. |
| Valiosa | Sí | Sin disponibilidad y duración configuradas no hay slots que ofrecer a los clientes. |
| Estimable | Parcial | Siguen pendientes la restricción de duración a múltiplos (`TBD`), el soporte de medianoche y el impacto de cambiar horarios sobre turnos ya existentes. |
| Pequeña | Parcial | Combina dos endpoints distintos (`POST /api/availability/rules` y `PUT /api/professionals/settings`); si la lógica de reglas crece, conviene dividir disponibilidad recurrente y duración estándar. |
| Testeable | Sí | Las validaciones de solapamiento, hora fin > inicio, reemplazo total y cálculo de grilla son verificables. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Guardado exitoso de disponibilidad recurrente y duración estándar (Happy Path)
**Given** que el profesional tiene sesión activa en el panel
**When** configura bloques de lunes a viernes de `09:00` a `13:00` (`day_of_week` 1 a 5) y duración estándar de `30` minutos, y guarda los cambios
**Then** el sistema persiste las reglas en `availability_rules` (`POST /api/availability/rules`) y la duración en `professionals.appointment_duration_minutes` (`PUT /api/professionals/settings`)
**And** la grilla resultante genera 8 slots disponibles por cada día configurado

### Escenario 2: Reemplazo completo de las reglas previas al guardar (Regla de Negocio)
**Given** que el profesional tenía configurada disponibilidad los lunes y martes de `09:00` a `18:00`
**When** guarda una nueva configuración que contiene únicamente miércoles de `10:00` a `14:00`
**Then** el sistema reemplaza por completo la configuración previa (elimina lunes y martes y guarda solo miércoles)
**And** el panel informa de manera clara antes o al guardar que la operación sobrescribe toda la disponibilidad anterior

### Escenario 3: Rechazo por hora de fin menor o igual a hora de inicio o bloques solapados (Caso Borde)
**Given** que el profesional está editando su disponibilidad recurrente
**When** intenta guardar un bloque con hora de fin menor o igual a la de inicio (p. ej., `14:00` a `12:00`), o dos bloques solapados en el mismo día (p. ej., `09:00–12:00` y `11:00–14:00`)
**Then** el sistema rechaza la operación sin sobrescribir la disponibilidad previa
**And** muestra un mensaje de validación indicando el conflicto horario

### Escenario 4: Rechazo por duración inválida o horario que cruza medianoche (Caso Borde)
**Given** que el profesional está configurando su duración o franjas
**When** intenta guardar una duración menor o igual a `0` minutos, o un bloque que cruza la medianoche (p. ej., `22:00` a `02:00`)
**Then** el sistema impide guardar la configuración inválida y muestra un mensaje de error explicativo

## Notas de QA
* **Convención técnica:** verificar `day_of_week` (`0 = domingo`, `6 = sábado`), ya que `04-notas-tecnicas.md` advierte que hubo dos errores previos con esa numeración.
* **Impacto en datos reales:** probar con una cuenta propia de prueba solo en entorno autorizado; guardar horarios reemplaza todos los bloques previos.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Configuración de franjas recurrentes por día y duración única estándar (45, 50, 60 min; 9–18 habitual) | `.context/architecture/prd.md` · §3 Feature 2; `.context/Confluence-corporativo/02-notas-entrevistas.md` |
| Validaciones (fin > inicio, no solapamiento, duración > 0), ejemplo 9–13 con 30 min = 8 slots y reemplazo completo | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §4.1, §4.2 (borrador histórico) |
| Convención `day_of_week` (0–6), endpoints `POST /api/availability/rules` y `PUT /api/professionals/settings`, y limitación de cruce de medianoche | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `slots`, `endpoints` |
| Advertencia operativa de reemplazo total al guardar horarios | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `los horarios` |
| Aviso explícito en UI sobre reemplazo total y textos exactos de error por solapamiento, duración inválida o cruce de medianoche | **Hipótesis** — ningún documento define los textos exactos ni el aviso preventivo en pantalla |

## Contradicciones detectadas
* Ninguna detectada (la duración única y el reemplazo completo son consistentes entre `03-especificacion-funcional-v0.3.md`, `04-notas-tecnicas.md` y `nota-ambientes-y-accesos.md`).

## Preguntas abiertas
* ¿Debe restringirse `appointment_duration_minutes` a múltiplos de 5 o 15 minutos, o seguir aceptando cualquier entero positivo (`TBD` en `03-especificacion-funcional-v0.3.md` §4.2)?
* ¿Qué ocurre con turnos futuros ya confirmados si el profesional reduce su franja horaria o cambia la duración estándar?
* ¿Qué mensaje preventivo o de confirmación debe mostrar la UI para evitar que el profesional pierda días configurados al sobrescribir la disponibilidad?
* ¿Se requerirá soporte para horarios que cruzan la medianoche o queda descartado?
