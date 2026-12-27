# Reporte de Inspección de Requisitos: Disponibilidad recurrente y duración estándar

**Historia:** SCRUM-10 (Epic SCRUM-6)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema y entrevistas (Análisis 4 y 5) | `prd.md` §2 y `02-notas-entrevistas.md` señalan necesidades diversas de duración (ej. `50 minutos` en psicólogos), y v0.3 §4.2 dejaba abierta la restricción a múltiplos (`TBD`), pero Producción restringe a un desplegable cerrado (`15, 30, 45, 60, 90, 120` min) que excluye `50` minutos. | Confirmar con Producto si `50` minutos queda fuera o debe agregarse al desplegable. |
| 2 | Contradice al sistema (Análisis 5) | Escenario 2 requiere informar antes/al guardar que `"Guardar Cambios"` reemplaza toda la disponibilidad previa, pero Producción persiste `POST /api/availability/rules` (`200`) sin ningún aviso preventivo ni confirmación. | Decidir si se añade advertencia/confirmación en UI o si el reemplazo silencioso se acepta como definitivo. |
| 3 | Observado sin documento / UX (Análisis 5) | Al activar el interruptor de un día inactivo (`Sábado`), no precarga ningún intervalo horario y exige pulsar `"+ Añadir intervalo"`; tampoco hay validación verificada de solapamiento o rango invertido en el servidor (`POST /api/availability/rules` no se llamó cuando UI rechazó `"Horarios superpuestos en Jueves"`). | Confirmar comportamiento esperado al activar un día y exigir validación espejo en el backend (Capa API). |
| 4 | Historia compuesta / Granularidad (Análisis 6 — INVEST) | Combina dos flujos, botones y endpoints distintos (`PUT /api/professionals/settings` con `appointment_duration` vs. `POST /api/availability/rules`). | Evaluar dividir en dos historias si evoluciona la lógica de duraciones o cruce de medianoche. |
| 5 | Casos Borde faltantes (Análisis 2) | No se define qué ocurre con turnos futuros ya confirmados si el profesional acorta su horario semanal o cambia la duración de `60` a `30` minutos, ni el manejo de error `500` al guardar. | Incorporar regla de negocio sobre turnos existentes al editar disponibilidad/duración y escenario de error de red/servidor (hipótesis). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Actualización de duración estándar
**Given** que el profesional está en `/dashboard/availability`
**When** selecciona una duración permitida (lista actual `15, 30, 45, 60, 90, 120` min; inclusión de `50` min pendiente de confirmar) y pulsa `"Guardar"`
**Then** `PUT /api/professionals/settings` (`appointment_duration`) devuelve HTTP `200`, muestra `"Duración actualizada"` y la página pública recalcula slots con la nueva duración (turnos ya confirmados permanecen sin alterarse — hipótesis)

### Escenario 2: Guardado de horario semanal recurrente con reemplazo completo
**Given** que el profesional edita `"Horario Semanal Recurrente"` (`day_of_week` `0` domingo a `6` sábado)
**When** guarda uno o más intervalos válidos (`hora_fin > hora_inicio` sin solapamiento)
**Then** `POST /api/availability/rules` reemplaza las reglas previas (HTTP `200`) y aplica aviso/confirmación de sobrescritura según definición de Producto

### Escenario 3: Rechazo en cliente y servidor por solapamiento, fin <= inicio o duración inválida
**Given** que se intentan guardar intervalos superpuestos, un intervalo con `fin <= inicio`, cruce de medianoche o `appointment_duration <= 0`
**When** se ejecuta desde UI o directamente contra la API
**Then** el sistema rechaza la operación sin sobrescribir la configuración previa y muestra el mensaje correspondiente (`"Horarios superpuestos en <Día>"` en solapamiento; resto de textos a confirmar)

### Escenario 4: Error `500` o caída de red al guardar
**Given** que `PUT /api/professionals/settings` o `POST /api/availability/rules` falla
**Then** muestra error claro conservando los datos editados en pantalla para reintentar (hipótesis)
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — faltan definiciones sobre `50` minutos, impacto sobre turnos ya confirmados y validación espejo en backend.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-10-disponibilidad-recurrente-y-duracion/story.md` |
| Diversidad de duraciones y huecos de disponibilidad | `.context/architecture/prd.md` · §2, §3 Feature 2 |
| Desplegable `15–120` min, `PUT /api/professionals/settings` (`"Duración actualizada"`), `"Horarios superpuestos en Jueves"`, `POST /api/availability/rules` sin aviso de reemplazo y activación de día sin intervalo por defecto | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-10-disponibilidad-recurrente-y-duracion/evidence/2026-12-24-disponibilidad-intervalo-solapado.png` |
| Preservación de turnos existentes al cambiar duración y manejo de error `500` | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Duración `50` minutos:** mencionada en entrevistas y dejada abierta en v0.3 §4.2, pero imposible de seleccionar en el desplegable actual de Producción.
* **Aviso de reemplazo total:** planteado en la historia y nota operativa, ausente en la UI actual.

## Preguntas abiertas
* ¿Se agregará `50 minutos` al desplegable de duración?
* ¿Qué ocurre con turnos futuros ya confirmados si se cambia la duración o se recorta la franja horaria?
* ¿Debe mostrarse un aviso antes de sobrescribir la disponibilidad y precargarse un intervalo al activar un día?
