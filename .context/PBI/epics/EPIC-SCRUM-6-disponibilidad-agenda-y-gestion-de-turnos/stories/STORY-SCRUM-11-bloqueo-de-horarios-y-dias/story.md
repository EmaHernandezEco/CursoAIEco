# Story: Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales
**ID:** SCRUM-11
**Epic:** SCRUM-6
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 23/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero bloquear días completos o rangos horarios puntuales en mi agenda, para impedir nuevas reservas durante vacaciones o compromisos personales.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende de contar con sesión y disponibilidad configurada (`SCRUM-10`). |
| Negociable | Sí | La UI para elegir rango y motivo opcional es flexible. |
| Valiosa | Sí | Pedido en 4 de 7 entrevistas y origen de incidentes activos de soporte (`#52`, `#58`). |
| Estimable | No | **Bloqueador de definición:** confirmado en vivo que bloquear sobre turnos confirmados no emite aviso ni altera los turnos (`#52`, `#58`); falta decisión de Producto. |
| Pequeña | Sí | Cubre CRUD básico de bloqueos (`GET/POST/DELETE /api/availability/blocks`) y su efecto sobre slots. |
| Testeable | Parcial | Alta, validación de rango invertido, ocultación de slots y eliminación fueron verificados en vivo; falta definir la regla sobre turnos ya confirmados y fechas pasadas. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Creación de un bloqueo puntual que oculta horarios disponibles (Happy Path)
**Given** que el profesional tiene disponibilidad recurrente configurada (`09:00–17:00` los jueves, turnos de `60` min) y no tiene turnos en el rango indicado
**When** crea un bloqueo (`POST /api/availability/blocks`) para el jueves `24/12/2026` de `14:00` a `16:00` con motivo opcional `"Turno médico"`
**Then** el sistema guarda el bloqueo en `time_blocks` y lo muestra en `"Bloqueos Activos"` con su motivo y rango
**And** la página pública deja de ofrecer los slots de `14:00` y `15:00` para ese día

### Escenario 2: Eliminación de un bloqueo y reactivación de horarios (Happy Path)
**Given** que existe un bloqueo activo para el `24/12/2026` de `14:00` a `16:00` sin turnos confirmados
**When** el profesional elimina el bloqueo (`DELETE /api/availability/blocks`) y confirma el diálogo
**Then** el bloqueo desaparece de `"Bloqueos Activos"` y los horarios `14:00` y `15:00` vuelven a ofrecerse como disponibles en la página pública

### Escenario 3: Validación de rango inválido al crear un bloqueo (Caso Borde)
**Given** que el profesional está creando un bloqueo en `/dashboard/availability`
**When** ingresa una fecha/hora de fin anterior o igual a la de inicio (p. ej., `15:00` a `14:00` del mismo día)
**Then** el sistema rechaza la operación sin guardar el bloqueo
**And** muestra el mensaje `"La fecha de fin debe ser posterior a la de inicio"`

### Escenario 4: Bloqueo sobre un período que ya tiene turnos confirmados — comportamiento pendiente de decisión (Regla de Negocio abierta)
**Given** que el profesional tiene al menos un turno en estado `confirmed` dentro del rango que intenta bloquear (p. ej., turno confirmado `10:00` y bloqueo `09:00–11:00`, tickets `#52` y `#58`)
**When** solicita crear el bloqueo sobre ese rango
**Then** el sistema impide nuevas reservas en ese rango
**And** *pendiente de definición por Producto:* debe acordarse si el sistema debe (a) advertir y ofrecer cancelar/notificar en lote los turnos afectados, (b) bloquear la creación hasta cancelarlos, o (c) mantenerlos confirmados con advertencia explícita (hoy los deja confirmados sin aviso)

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| En `/dashboard/availability` existe la sección `"Bloqueos de Tiempo"` con campos `Fecha Inicio`, `Hora Inicio` (`09:00`), `Fecha Fin`, `Hora Fin` (`17:00`), `Motivo (Opcional)` (`"Ej: Vacaciones, Cita médica"`), botón `"Crear Bloqueo"` y lista `"Bloqueos Activos"` (`"No hay bloqueos activos"`) | `evidence/2026-12-23-disponibilidad-bloqueos-inicial.png` | `03-especificacion-funcional-v0.3.md` §4.3 describe inicio, fin y motivo opcional; **contradice** `04-notas-tecnicas.md` (`tablas`), que afirmaba que `time_blocks.reason` no se usaba en ningún lado todavía |
| Al intentar crear un bloqueo con fin anterior a inicio (`2026-12-24 15:00` a `14:00`), rechaza el alta y muestra el mensaje literal `"La fecha de fin debe ser posterior a la de inicio"` | `evidence/2026-12-23-bloqueo-rango-invalido.png` | **Nada: ningún documento mencionaba** este mensaje literal ni la validación de rango invertido en bloqueos |
| Al crear un bloqueo válido (`2026-12-24 14:00–16:00`, motivo `"Turno médico"`), `POST /api/availability/blocks` devuelve `200`, limpia el formulario y lo lista en `"Bloqueos Activos"` mostrando `"Turno médico"` y `"24/12/26, 2:00 p. m. - 24/12/26, 4:00 p. m."` | `evidence/2026-12-23-bloqueo-creado-activo.png` | Coincide con `03-especificacion-funcional-v0.3.md` §4.3 y `04-notas-tecnicas.md` (`POST /api/availability/blocks`); el motivo SÍ se muestra en pantalla |
| Con el bloqueo `14:00–16:00` activo, la página pública para `2026-12-24` ofrece `09:00`, `10:00`, `11:00`, `12:00`, `13:00` y `16:00`, ocultando efectivamente `14:00` y `15:00` | `evidence/2026-12-23-perfil-publico-con-bloqueo-14-16.png` | Coincide con `03-especificacion-funcional-v0.3.md` §4.3 y `04-notas-tecnicas.md` (`slots`) |
| Al pulsar el botón de eliminar bloqueo aparece un diálogo nativo `confirm` con el texto literal `"¿Estás seguro de eliminar este bloqueo?"`; al aceptar, `DELETE /api/availability/blocks?id=...` devuelve `200` y vuelve a mostrar `"No hay bloqueos activos"` | `evidence/2026-12-23-bloqueo-eliminado.png` | `04-notas-tecnicas.md` lista `DELETE /api/availability/blocks` y señala el uso de diálogos nativos; **ningún documento especificaba** este texto de confirmación |
| Tras eliminar el bloqueo `14:00–16:00`, los horarios `14:00` y `15:00` vuelven a ofrecerse en la página pública | `evidence/2026-12-23-perfil-publico-tras-eliminar-bloqueo.png` | Consistente con el cálculo al vuelo descrito en `04-notas-tecnicas.md` (`slots`) |
| Al crear un bloqueo (`2026-12-24 09:00–11:00`, `"Vacaciones sobre turno confirmado"`) sobre un turno ya confirmado a las `10:00`, el sistema lo crea sin advertencia alguna y el turno `QA Cliente Eco` (`24 de diciembre`, `10:00`) permanece activo en `/dashboard` bajo `"Próximas Citas"` | `evidence/2026-12-23-bloqueo-sobre-turno-confirmado.png` | Coincide con lo descrito por Diego en `transcripcion-reunion-2026-05-19.md` (`00:10:38`) y los tickets `#52` y `#58`: sigue sin definición de Producto ni manejo de turnos afectados |

## Notas de QA
* **Comportamiento verificado de `#52` y `#58`:** el sistema bloquea nuevas reservas en `09:00–11:00`, pero deja intacto y sin aviso el turno ya confirmado de las `10:00`. No convertir esto en criterio aprobado hasta que Producto defina la regla.
* **Pendiente por explorar:** creación de bloqueos en fechas completamente pasadas y bloqueos solapados entre sí.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Necesidad de bloquear días u horarios en 4 de 7 entrevistas y especificación inicial §4.3 | `.context/Confluence-corporativo/02-notas-entrevistas.md`; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §4.3 |
| Tabla `time_blocks`, resta en `slots` y endpoints `GET/POST/DELETE /api/availability/blocks` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `slots`, `endpoints` |
| Problema abierto con turnos ya reservados dentro de un bloqueo | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #52, #58; `transcripcion-reunion-2026-05-19.md` · `00:10:24`–`00:11:01` |
| Formulario de `"Bloqueos de Tiempo"` con campo `Motivo (Opcional)` expuesto en UI | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-disponibilidad-bloqueos-inicial.png` |
| Validación literal `"La fecha de fin debe ser posterior a la de inicio"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-bloqueo-rango-invalido.png` |
| Alta de bloqueo y visualización del motivo `"Turno médico"` en `"Bloqueos Activos"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-bloqueo-creado-activo.png` |
| Exclusión de slots `14:00` y `15:00` en la página pública con bloqueo activo | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-perfil-publico-con-bloqueo-14-16.png` |
| Eliminación con diálogo nativo `"¿Estás seguro de eliminar este bloqueo?"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-bloqueo-eliminado.png` |
| Reactivación de slots `14:00` y `15:00` en la página pública tras eliminar el bloqueo | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-perfil-publico-tras-eliminar-bloqueo.png` |
| Creación silenciosa de bloqueo sobre turno confirmado `10:00` sin advertencia ni cancelación | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-bloqueo-sobre-turno-confirmado.png` |
| Validación de bloqueos en fechas pasadas y opciones propuestas para Escenario 4 | **Hipótesis** — ningún documento define validación de fechas pasadas ni la regla definitiva sobre turnos confirmados |

## Contradicciones detectadas
* **Uso de `time_blocks.reason`:** `04-notas-tecnicas.md` (30/10/2025) afirmaba que `time_blocks.reason` no se usaba en ningún lado; en Producción (23/12/2026) el campo `Motivo (Opcional)` está presente en el formulario y se muestra en `"Bloqueos Activos"`.

## Preguntas abiertas
* ¿Qué debe ocurrir cuando un profesional bloquea fechas que ya tienen turnos confirmados (`#52`, `#58`): impedir el bloqueo, cancelarlos en lote notificando a los clientes, o permitirlo mostrando un listado de turnos afectados?
* ¿Debe impedirse crear bloqueos en fechas completamente pasadas o solapados entre sí?
* ¿Se mantendrá el diálogo nativo `confirm` (`"¿Estás seguro de eliminar este bloqueo?"`) o se reemplazará por un modal integrado en la UI?
