# Reporte de Inspección de Requisitos: Bloqueo de horarios y días puntuales

**Historia:** SCRUM-11 (Epic SCRUM-6)
**Fecha:** 23/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Ambigüedad / Incompletitud bloqueante (Análisis 1 y 4) | El Escenario 4 deja el resultado abierto (`"pendiente de definición por Producto"`) con 3 opciones alternativas sobre bloqueos que se superponen con turnos confirmados (`#52`, `#58`). Una historia con criterio no decidido no es estimable ni testeable. | Obtener decisión vinculante del Product Owner antes de cerrar el Escenario 4 (no asumir ni validar el comportamiento actual silencioso como requisito). |
| 2 | Comportamiento riesgoso sin respaldo (Análisis 5) | En Producción (`23/12/2026`) crear un bloqueo `09:00–11:00` sobre un turno confirmado de las `10:00` se guarda en silencio sin advertencia y deja el turno confirmado en `"Próximas Citas"` (`2026-12-23-bloqueo-sobre-turno-confirmado.png`), reproduciendo exactamente los tickets `#52` y `#58`. | Registrar como defecto/brecha abierta y bloquear la promoción de esta historia a «Aprobado» hasta decidir cómo informar o cancelar turnos impactados. |
| 3 | Contradice a notas técnicas (Análisis 5) | `04-notas-tecnicas.md` afirma que `time_blocks.reason` no se usa en ningún lado; Producción sí expone `"Motivo (Opcional)"` en el formulario y lo muestra en `"Bloqueos Activos"` (`2026-12-23-bloqueo-creado-activo.png`). | Alinear la documentación y confirmar límites de longitud/sanitización del campo `Motivo (Opcional)`. |
| 4 | Casos Borde faltantes (Análisis 2) | No se definen: bloqueos en fechas completamente pasadas, bloqueos solapados entre sí, bloqueo de día completo, longitud máxima de `Motivo`, y manejo de error de red/API (`500`) al crear o eliminar un bloqueo. | Incorporar escenarios explícitos para fechas pasadas, bloqueos solapados, longitud máxima de motivo y error de servidor (hipótesis a confirmar). |
| 5 | Observado sin documento (Análisis 5) | El sistema valida rango invertido con `"La fecha de fin debe ser posterior a la de inicio"` y usa `window.confirm` nativo (`"¿Estás seguro de eliminar este bloqueo?"`) al borrar; ningún documento acordó estos textos ni el diálogo nativo. | Confirmar con Producto/Diseño si estos textos y el diálogo nativo son definitivos o deben migrarse a un modal de la UI. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Creación de bloqueo puntual que oculta slots públicos
**Given** que el profesional tiene disponibilidad recurrente configurada y sin turnos en el rango
**When** ingresa fecha/hora de inicio y fin válidas y un motivo opcional (máx. 200 caracteres — hipótesis) y presiona `"Crear Bloqueo"`
**Then** el sistema persiste el bloqueo en `time_blocks`, lo lista en `"Bloqueos Activos"` con su motivo y rango, y oculta esos slots en la página pública

### Escenario 2: Eliminación de bloqueo y reactivación de horarios
**Given** que existe un bloqueo activo sin turnos confirmados en ese rango
**When** el profesional elimina el bloqueo y confirma la acción
**Then** el bloqueo se elimina de `"Bloqueos Activos"` y los slots vuelven a ofrecerse en la página pública

### Escenario 3: Rechazo por rango invertido o fecha pasada
**Given** que el profesional está creando un bloqueo
**When** ingresa fin menor o igual a inicio, o un rango completamente en el pasado (regla de pasado pendiente de confirmar)
**Then** el sistema rechaza el guardado sin crear el bloqueo y muestra `"La fecha de fin debe ser posterior a la de inicio"` (o error de fecha pasada)

### Escenario 4: Bloqueo sobre período con turnos confirmados (BLOQUEADO POR DECISIÓN DE NEGOCIO — #52, #58)
**Given** que existen turnos `confirmed` dentro del rango que se intenta bloquear
**When** el profesional solicita crear el bloqueo
**Then** [PENDIENTE DE DECISIÓN DE PRODUCTO: definir si (a) se advierte listando turnos afectados con opción de cancelarlos y notificar, (b) se impide crear el bloqueo hasta cancelar, o (c) se crea con advertencia explícita]

### Escenario 5: Error de servidor al crear o eliminar un bloqueo
**Given** que el servicio `POST` o `DELETE /api/availability/blocks` devuelve error `500` o falla la red
**When** el profesional ejecuta la acción
**Then** el sistema conserva el estado consistente previo y muestra un mensaje de error claro permitiendo reintentar
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — hueco funcional crítico en Escenario 4 confirmado en vivo en Producción (`#52`, `#58`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados e historial INVEST | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/story.md` |
| Hueco documentado de bloqueo sobre turnos existentes | `.context/architecture/prd.md` · §3 Feature 2, §4 Cancelación, Preguntas abiertas |
| Uso real de `"Motivo (Opcional)"` en formulario y `"Bloqueos Activos"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/evidence/2026-12-23-bloqueo-creado-activo.png` |
| Validación literal `"La fecha de fin debe ser posterior a la de inicio"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/evidence/2026-12-23-bloqueo-rango-invalido.png` |
| Diálogo nativo de eliminación y limpieza de `"Bloqueos Activos"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/evidence/2026-12-23-bloqueo-eliminado.png` |
| Creación silenciosa de bloqueo sobre turno confirmado `10:00` sin advertencia | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-11-bloqueo-de-horarios-y-dias/evidence/2026-12-23-bloqueo-sobre-turno-confirmado.png` |
| Longitud máxima de 200 caracteres en motivo, bloqueo de fechas pasadas y manejo de error `500` | **Hipótesis** — propuesta de corrección QA sin documento que lo respalde |

## Contradicciones detectadas
* **`04-notas-tecnicas.md` vs. Producción:** `04-notas-tecnicas.md` indicaba que `time_blocks.reason` no se utilizaba; Producción lo muestra y persiste en UI.

## Preguntas abiertas
* ¿Cuál de las opciones de negocio elige Producto para bloqueos que coinciden con turnos ya confirmados (`#52`, `#58`)?
* ¿Se deben rechazar bloqueos en fechas pasadas o bloqueos solapados entre sí, y cuál es la longitud máxima de `Motivo (Opcional)`?
* ¿Se reemplazará el `confirm` nativo de eliminación por un modal integrado en la interfaz?
