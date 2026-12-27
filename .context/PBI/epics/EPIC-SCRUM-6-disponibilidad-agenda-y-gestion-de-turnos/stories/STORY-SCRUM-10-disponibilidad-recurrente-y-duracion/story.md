# Story: Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes
**ID:** SCRUM-10
**Epic:** SCRUM-6
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero configurar mis franjas horarias recurrentes por día de la semana y la duración estándar de mis turnos, para definir cuándo pueden reservar mis clientes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere sesión profesional activa (`SCRUM-3`). |
| Negociable | Sí | La interfaz semanal y el selector de duración pueden ajustarse manteniendo simplicidad. |
| Valiosa | Sí | Sin disponibilidad y duración configuradas no hay slots que ofrecer a los clientes. |
| Estimable | Parcial | Se verificaron endpoints reales (`PUT /api/professionals/settings` con `appointment_duration` y `POST /api/availability/rules` con `day_of_week` 0–6) y validación de solapamiento; faltan decidir si se habilitará `50 min`, aviso preventivo de reemplazo total, precarga al activar un día y soporte de medianoche. |
| Pequeña | Parcial | Agrupa dos operaciones independientes con botones y endpoints separados (`"Guardar"` duración y `"Guardar Cambios"` horario semanal); si se amplía la lógica de duraciones o medianoche, conviene dividirla en dos historias. |
| Testeable | Sí | Cada regla (duración, reemplazo total, no superposición, rango invertido y generación de slots) es verificable en UI y API. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Guardado exitoso de duración estándar de citas (Happy Path)
**Given** que el profesional tiene sesión activa en `/dashboard/availability`
**When** selecciona una duración válida en `"Duración de la Cita (minutos)"` (actualmente `15`, `30`, `45`, `60`, `90` o `120` minutos; inclusión de `50` minutos pendiente de definición) y pulsa `"Guardar"`
**Then** el sistema envía `PUT /api/professionals/settings` con `appointment_duration` y devuelve HTTP `200` (`{"success":true}`)
**And** muestra confirmación visual (`"Duración actualizada"` observado en Producción) y la nueva duración se aplica al cálculo de slots públicos

### Escenario 2: Guardado exitoso de disponibilidad recurrente con reemplazo completo (Happy Path / Regla de Negocio)
**Given** que el profesional tenía configurada disponibilidad los jueves y viernes de `09:00` a `17:00`
**When** configura nuevas franjas por día (`day_of_week` `0 = domingo` a `6 = sábado`, p. ej., lunes a viernes `09:00` a `13:00` con duración `30` min) y pulsa `"Guardar Cambios"`
**Then** el sistema envía `POST /api/availability/rules` reemplazando por completo las reglas previas en `availability_rules` (HTTP `200`, `{"success":true}`)
**And** la página pública genera 8 slots disponibles por cada día configurado
**And** *[PENDIENTE DE DEFINICIÓN — Hipótesis]* el panel informa o advierte antes/al guardar que la operación sobrescribe toda la disponibilidad previa *(hoy guarda sin aviso preventivo)*

### Escenario 3: Rechazo por bloques horarios superpuestos en el mismo día (Caso Borde)
**Given** que el profesional está editando `"Horario Semanal Recurrente"` en `/dashboard/availability`
**When** agrega un segundo intervalo en `Jueves` (`11:00–14:00`) que se superpone con `09:00–17:00` y pulsa `"Guardar Cambios"`
**Then** el sistema rechaza el guardado sin sobrescribir la disponibilidad previa (ni en UI ni mediante `POST /api/availability/rules` directo — validación backend a verificar en API)
**And** muestra el mensaje de conflicto horario (`"Horarios superpuestos en Jueves"` observado en cliente)

### Escenario 4: Rechazo por hora de fin menor o igual a inicio o cruce de medianoche (Caso Borde)
**Given** que el profesional edita un intervalo horario en `/dashboard/availability`
**When** ingresa una hora de fin menor o igual a la hora de inicio (p. ej., `15:00` a `12:00`), o un bloque que cruza medianoche (`22:00` a `02:00`)
**Then** el sistema impide guardar la configuración inválida y muestra un mensaje de validación explicativo *(texto exacto pendiente de verificación y confirmación — Hipótesis)*

### Escenario 5: Rechazo por duración inválida vía API (Caso Borde)
**Given** que un cliente autenticado invoca directamente `PUT /api/professionals/settings`
**When** envía `appointment_duration` menor o igual a `0` o fuera de los valores permitidos
**Then** el servidor rechaza la petición con HTTP `400` sin modificar la configuración almacenada *(comportamiento backend pendiente de verificar en Capa API — Hipótesis)*

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| En `/dashboard/availability`, `"Configuración General"` expone un desplegable cerrado `"Duración de la Cita (minutos)"` con 6 opciones fijas (`15`, `30`, `45`, `60`, `90`, `120` minutos) y botón `"Guardar"`; `"Horario Semanal Recurrente"` lista `Domingo` a `Sábado` con interruptores, intervalos `HH:MM - HH:MM`, botón `"Añadir intervalo"` y `"Guardar Cambios"` | `evidence/2026-12-24-disponibilidad-recurrente-inicial.png` | `03-especificacion-funcional-v0.3.md` §4.2 planteaba entero positivo libre (con múltiplos como `TBD`, citando 45/50/60 min en entrevistas); en vivo **50 minutos no está disponible** porque el desplegable es cerrado |
| Al cambiar la duración a `30 minutos` y pulsar `"Guardar"`, envía `PUT /api/professionals/settings` con `{"appointment_duration":30}` (HTTP `200`, `{"success":true}`) y muestra el texto literal `"Duración actualizada"` | `evidence/2026-12-24-disponibilidad-duracion-guardada.png` | Coincide en el endpoint `PUT /api/professionals/settings` (`04-notas-tecnicas.md`), aunque el campo JSON es `appointment_duration` (la nota técnica llamaba `appointment_duration_minutes` a la columna); **ningún documento especificaba** el texto `"Duración actualizada"` |
| Al añadir un segundo intervalo solapado en `Jueves` (`09:00–17:00` + `11:00–14:00`) y pulsar `"Guardar Cambios"`, rechaza en cliente (`0` peticiones HTTP) y muestra el mensaje literal `"Horarios superpuestos en Jueves"`; al eliminar el segundo intervalo y guardar, envía `POST /api/availability/rules` con `day_of_week: 4` (Jueves) y `5` (Viernes) (HTTP `200`, `{"success":true}`) **sin mostrar ningún aviso preventivo de reemplazo total** | `evidence/2026-12-24-disponibilidad-intervalo-solapado.png` | Confirma la no superposición (`03-especificacion-funcional-v0.3.md` §4.1) y `day_of_week` 0–6 (`04-notas-tecnicas.md`); **ningún documento especificaba** el texto `"Horarios superpuestos en Jueves"`, y falta un aviso preventivo sobre reemplazo completo |
| Al activar el interruptor de un día inactivo (`Sábado`), no crea automáticamente una fila horaria por defecto: exige pulsar `"+ Añadir intervalo"` antes de cargar horas | `evidence/2026-12-24-disponibilidad-rango-invertido.png` | **Nada: ningún documento mencionaba** este comportamiento al habilitar un día inactivo |

## Notas de QA
* **Pendiente por verificar:** validación de rango invertido aislado (`15:00`–`12:00` en un único intervalo sin solapamiento), comportamiento de horarios que cruzan medianoche (`22:00`–`02:00`) y verificación en capa API de si `POST /api/availability/rules` y `PUT /api/professionals/settings` validan en servidor.
* **Convención técnica confirmada:** `day_of_week: 4` corresponde a Jueves y `5` a Viernes (`0 = domingo` a `6 = sábado`).
* **Impacto en datos reales:** la cuenta descartable se restauró a `60 minutos` y `Jueves`/`Viernes` `09:00–17:00` al finalizar.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Configuración de franjas recurrentes por día y duración única estándar (45, 50, 60 min; 9–18 habitual) | `.context/architecture/prd.md` · §3 Feature 2; `.context/Confluence-corporativo/02-notas-entrevistas.md` |
| Validaciones (fin > inicio, no solapamiento, duración > 0), ejemplo 9–13 con 30 min = 8 slots y reemplazo completo | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §4.1, §4.2 (borrador histórico) |
| Convención `day_of_week` (0–6), endpoints `POST /api/availability/rules` y `PUT /api/professionals/settings`, y limitación de cruce de medianoche | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `slots`, `endpoints` |
| Advertencia operativa de reemplazo total al guardar horarios | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `los horarios` |
| Desplegable fijo de duración (`15, 30, 45, 60, 90, 120` min) y grilla semanal `Domingo`–`Sábado` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-recurrente-inicial.png` |
| `PUT /api/professionals/settings` (`{"appointment_duration":30}` → `200`) y texto literal `"Duración actualizada"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-duracion-guardada.png` |
| Rechazo en cliente `"Horarios superpuestos en Jueves"` y guardado `POST /api/availability/rules` (`day_of_week: 4, 5`) sin aviso de reemplazo total | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-intervalo-solapado.png` |
| Al activar un día (`Sábado`) no se precarga intervalo por defecto hasta pulsar `"+ Añadir intervalo"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-rango-invertido.png` |
| Aviso explícito en UI sobre reemplazo total, rechazo HTTP `400` en API para duración `<= 0` y textos exactos ante rango invertido aislado o cruce de medianoche | **Hipótesis** — ningún documento los define ni se verificó aún en capa API |

## Contradicciones detectadas
* **Duración estándar (múltiplos vs. valor libre):** `02-notas-entrevistas.md` menciona sesiones de `50 minutos` y `03-especificacion-funcional-v0.3.md` §4.2 dejaba abierta la restricción a múltiplos (`TBD`), mientras Producción impone un desplegable fijo (`15, 30, 45, 60, 90, 120` min) que impide configurar `50` minutos.

## Preguntas abiertas
* ¿Es definitiva la lista cerrada de duraciones (`15, 30, 45, 60, 90, 120` min) o debe permitirse `50 minutos` (como en las entrevistas de psicólogos)?
* ¿Qué ocurre con turnos futuros ya confirmados si el profesional reduce su franja horaria o cambia la duración estándar?
* ¿Debe añadirse un aviso preventivo o confirmación antes de sobrescribir toda la disponibilidad semanal al pulsar `"Guardar Cambios"`?
* ¿Debe precargarse un intervalo por defecto (ej. `09:00–17:00`) al activar el interruptor de un día inactivo?
* ¿Se requerirá soporte para horarios que cruzan la medianoche o queda descartado?
