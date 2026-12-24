# Plan de Pruebas: Disponibilidad, agenda y gestión de turnos

**Epic:** SCRUM-6 (`SCRUM-10`, `SCRUM-11`, `SCRUM-12`, `SCRUM-13`)
**Fecha:** 24/12/2026

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Bloqueos silenciosos sobre turnos ya confirmados (`#52`, `#58`):** confirmado en Producción el 23/12/2026 que bloquear `09:00–11:00` sobre un turno confirmado de las `10:00` no advierte ni actualiza el turno, dejando al cliente creyendo que su cita sigue en pie (`SCRUM-11`, `inspeccion-SCRUM-11.md`). | 5 | 5 | 25 (Crítico) | Bloquear liberación de `SCRUM-11` hasta que Producto defina la regla; cubrir con pruebas de integración (`POST /api/availability/blocks`) y E2E verificando detección/manejo de turnos afectados. |
| R2 | **Pérdida accidental de horarios al sobrescribir disponibilidad (`SCRUM-10`):** guardar `POST /api/availability/rules` reemplaza por completo las reglas anteriores sin aviso preventivo documentado (`nota-ambientes-y-accesos.md`). | 4 | 4 | 16 (Alto) | Pruebas de integración y E2E verificando reemplazo atómico (que un error de validación no borre reglas previas) y validación de consistencia con `day_of_week` (0 domingo a 6 sábado, donde hubo 2 bugs históricos). |
| R3 | **Desfasajes de zona horaria y fecha en el panel (`SCRUM-12`):** el 23/12/2026 a las 23:24 (UTC-3) se observó `"Citas Hoy: 1"` para un turno del `24/12`, evidenciando posible cálculo en UTC; además hubo incidentes previos entre Argentina y México (`#35`). | 4 | 4 | 16 (Alto) | Pruebas unitarias del cálculo de slots y fecha «hoy» con zonas horarias diversas (`America/Argentina/Buenos_Aires`, `America/Mexico_City`, `America/Santiago`) y pruebas E2E con `timezoneId` emulado en Playwright. |
| R4 | **Fuga de turnos entre profesionales o cancelación no autorizada (`SCRUM-12`, `SCRUM-13`):** si falla RLS en `appointments` (`auth.uid() = professional_id`), un profesional podría ver o cancelar turnos ajenos. | 2 | 5 | 10 (Alto) | Pruebas de integración de seguridad (multi-usuario con dos cuentas de prueba) contra `GET /api/appointments` y `POST /api/appointments/[id]/cancel`. |
| R5 | **Ruptura en horarios que cruzan medianoche y cambio de duración sobre turnos ya confirmados (`SCRUM-10`):** `04-notas-tecnicas.md` advierte que el cálculo de slots se rompe si una franja cruza las `00:00`, y no está definido el impacto de modificar la duración con citas existentes. | 3 | 3 | 9 (Medio) | Pruebas unitarias de particiones de equivalencia y valores límite en la generación de grilla (`15, 30, 45, 60, 90, 120` min y franjas borde `23:00–01:00`). |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados** según `04-notas-tecnicas.md`; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Generación al vuelo de slots por `availability_rules` + `appointment_duration_minutes`, descontando `appointments` (`confirmed`) y `time_blocks`.
  * Mapeo exacto de `day_of_week` (`0 = domingo` .. `6 = sábado`), validación de no solapamiento, fin > inicio y rechazo de cruce de medianoche.
  * Cálculo de «Citas Hoy» y ordenamiento de «Próximas Citas» respetando huso horario.
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest** contra Supabase aislado — hipótesis)*:
  * Contratos y validaciones de `PUT /api/professionals/settings`, `POST /api/availability/rules`, `GET/POST/DELETE /api/availability/blocks`, `GET /api/appointments` y `POST /api/appointments/[id]/cancel`.
  * Verificación de políticas RLS multi-tenant con dos profesionales distintos sobre `availability_rules`, `time_blocks` y `appointments`.
  * Rechazo de cancelación sobre turnos pasados y turnos ya cancelados sin disparar correos duplicados.
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Configurar días y duración (`15/30/45/60/90/120` min) en `/dashboard/availability` y comprobar reflejo exacto en la página pública (`SCRUM-10`).
  * Crear bloqueo con motivo, verificar exclusión de slots, probar rango invertido, eliminar bloqueo y comprobar reactivación (`SCRUM-11`).
  * Consultar `/dashboard` en vista `"Lista"` y `"Calendario"` y cancelar un turno futuro comprobando desaparición en panel y reaparición del slot público (salvo que exista bloqueo activo) (`SCRUM-12`, `SCRUM-13`).

## 3. Pruebas No Funcionales
* **Seguridad**:
  * Aislamiento estricto por RLS entre profesionales (intentos de lectura/modificación/cancelación cruzada por ID de turno o bloqueo de otro profesional).
  * Sanitización del campo `Motivo (Opcional)` en bloqueos (XSS/longitud excesiva).
* **Performance**:
  * No hay SLA acordados (`prd.md` §5); `04-notas-tecnicas.md` advierte que el cálculo al vuelo de slots puede degradarse en agendas muy cargadas (cientos de turnos/día). Como prueba de línea base (hipótesis, **k6** en entorno aislado), medir latencia de cálculo semanal con agendas pobladas de 50–200 turnos.

## 4. Necesidades de Entorno y Datos
> En `environments.md` solo consta **Producción** (`https://cita-ai.vercel.app/`), sin restauración ni seed. Probar cancelaciones y bloqueos con turnos reales impacta la base viva y dispara correos reales.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado (UAT o equivalente) con base Supabase separada y reset | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Dos cuentas profesionales sintéticas independientes para pruebas RLS multi-tenant | Entorno aislado | **No** | `test-data-strategy.md` · §2 (sin cuentas fijas; prohibido usar la cuenta de Fernando) |
| Seed con turnos pasados, futuros `confirmed`, `cancelled` y bloqueos solapados | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §3 (no hay seed ni factory documentados) |
| Casilla descartable o buzón mock (Mailhog/sandbox) para verificar correo al cancelar (`SCRUM-13`) | Entorno aislado / Producción | **Parcial** | `test-data-strategy.md` · §2; en Producción el 23/12/2026 no llegaron correos de reserva a Mailinator |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-6` y criterios de `SCRUM-10`..`SCRUM-13` | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/epic.md` y sus `story.md` |
| Comportamiento observado de bloqueos, `Motivo (Opcional)`, `"Citas Hoy: 1"` en cambio de día UTC y `#52/#58` | `.context/testing/inspections/inspeccion-SCRUM-11.md`; `STORY-SCRUM-11/story.md` |
| Errores históricos de `day_of_week`, limitación de medianoche, RLS y ausencia de tests | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Entornos y falta de seed/cuentas fijas/reset | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Preguntas abiertas de vistas (`#57`), *No se presentó* (`#71`) y motivo de cancelación (`TBD`) | `.context/dudas-abiertas.md` |
| Herramientas (Vitest/Jest, Postman/Newman, k6) y prueba de carga con 50–200 turnos | **Hipótesis** — propuesta de estrategia QA sin umbral ni herramienta aprobados en documentos |

## Contradicciones detectadas
* **Uso de `time_blocks.reason`:** `04-notas-tecnicas.md` afirma que no se usa; Producción el 23/12/2026 sí lo expone y muestra en `"Bloqueos Activos"` (`SCRUM-11`).
* **Duración de turno (entero libre vs. opciones fijas):** `03-especificacion-funcional-v0.3.md` §4.2 indica que se acepta cualquier entero positivo (`TBD` múltiplos); el 23/12/2026 en `/dashboard/availability` se observó un desplegable fijo con `15, 30, 45, 60, 90, 120` minutos.
* **Vista diaria vs. selector Lista/Calendario:** el ticket `#57` reportaba solo vista diaria; en `/dashboard` el 23/12/2026 se observó un selector `"Lista"` / `"Calendario"` bajo `"Próximas Citas"`.

## Preguntas abiertas
* **Bloqueante de negocio (`SCRUM-11`):** ¿Qué debe suceder con los turnos `confirmed` cuando el profesional bloquea un período (`#52`, `#58`)?
* **Bloqueante de entorno:** ¿Cuándo existirá un entorno aislado con seed y reset para probar turnos pasados, cancelaciones y RLS sin tocar Producción?
* ¿Debe la tarjeta `"Citas Hoy"` calcularse en la zona horaria del profesional y no en UTC?
* ¿Se validará en `SCRUM-10` que las opciones fijas `15–120` min son definitivas y qué pasa con citas confirmadas si cambia la disponibilidad o duración?
* ¿El profesional debe indicar un motivo al cancelar (`SCRUM-13`, `TBD`) y se incorporarán vista mensual (`#57`), estado *No se presentó* (`#71`) o carga manual de turnos (`SCRUM-12`)?
