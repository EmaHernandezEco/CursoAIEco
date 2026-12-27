# Plan de Pruebas: Disponibilidad, agenda y gestión de turnos

**Epic:** SCRUM-6 (`SCRUM-10`, `SCRUM-11`, `SCRUM-12`, `SCRUM-13` — **4/4 verificadas en vivo e inspeccionadas Shift-Left**)
**Fecha:** 24/12/2026 *(actualizado con verificaciones de `SCRUM-10`, `SCRUM-12` y `SCRUM-13`, sesión exploratoria UI de `SCRUM-11`, bugs `SCRUM-24`–`SCRUM-27` e inspecciones Shift-Left)*

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Bloqueos silenciosos sobre turnos ya confirmados (`#52`, `#58` — Bug `SCRUM-26`):** confirmado en Producción (23 y 24/12/2026) que bloquear `09:00–11:00` sobre un turno confirmado de las `10:00` no advierte ni actualiza el turno (`SCRUM-11`, `inspeccion-SCRUM-11.md`). | 5 | 5 | 25 (Crítico) | Bloquear liberación de `SCRUM-11` hasta que Producto defina la regla y se resuelva `SCRUM-26`; cubrir `POST /api/availability/blocks` con pruebas de integración y E2E sobre franjas ocupadas. |
| R2 | **Fallo de entrega del correo de aviso al cancelar desde el panel (`SCRUM-13`):** confirmado el 24/12/2026 que tras `POST /api/appointments/.../cancel` (`200`), el buzón Mailinator del cliente quedó vacío (`0` correos), dejando al cliente sin aviso (`inspeccion-SCRUM-13.md`). | 5 | 5 | 25 (Crítico) | Auditar proveedor de correo (Resend / dominio remitente) y validar entrega efectiva de aviso al cliente en pruebas de integración y E2E con sandbox/buzón de prueba. |
| R3 | **Desincronización de KPIs en `/dashboard` tras cancelar y desfasajes horarios (`SCRUM-12`, `SCRUM-13`):** confirmado el 24/12/2026 que tras cancelar el único turno, `"Próximas Citas"` mostró `"No tienes citas próximas"` pero `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` no se actualizaron; además el 23/12 a las 23:24 (UTC-3) ya contaba citas del 24/12 (`inspeccion-SCRUM-12.md`). | 5 | 4 | 20 (Crítico) | Reportar y corregir el filtrado de turnos `cancelled` y el cálculo horario en KPIs; agregar pruebas unitarias y E2E de cancelación verificando lista, calendario mensual y tarjetas KPI en simultáneo. |
| R4 | **Validaciones incompletas en bloqueos y disponibilidad (`SCRUM-24`, `SCRUM-25`, `SCRUM-10`):** en la sesión exploratoria UI de `SCRUM-11` se confirmaron bloqueos permitidos en fechas pasadas (`SCRUM-24`), desborde severo de layout por `Motivo` sin `maxLength` (`SCRUM-25`), `POST` respondiendo `200` en vez de `201` y `DELETE` repetido respondiendo `200` en vez de `404`; además en `SCRUM-10` el reemplazo de reglas ocurre sin aviso preventivo y faltan validaciones backend probadas. | 4 | 4 | 16 (Alto) | Ejecutar pruebas de integración en Capa API (`exploratory-api-test.md`, handoff `ui-to-api-db-2026-12-24-bloqueos-horarios.md`) verificando validación espejo en servidor, límites de longitud, fechas pasadas y códigos HTTP. |
| R5 | **Fuga de turnos entre profesionales (RLS), exclusión de `50` min y cruce de medianoche (`SCRUM-10`, `SCRUM-12`, `SCRUM-13`):** falta validar RLS multi-tenant con dos cuentas, `50` minutos no está en el desplegable (`15–120` min), el cruce de medianoche no está soportado y las tarjetas `"Clientes Totales"`/`"Ingresos Mes"` (`En desarrollo`) contradicen el PRD (`inspeccion-SCRUM-10.md`, `inspeccion-SCRUM-12.md`). | 3 | 4 | 12 (Alto) | Pruebas de integración multi-usuario (RLS) sobre `/api/appointments`, `/api/availability/*` y `/api/appointments/[id]/cancel`, más pruebas unitarias de duraciones y franjas borde (`23:00–01:00`). |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados** según `04-notas-tecnicas.md`; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Generación al vuelo de slots por `availability_rules` + `appointment_duration`, descontando `appointments` (`confirmed`) y `time_blocks`.
  * Mapeo `day_of_week` (`0 = domingo` .. `6 = sábado`; confirmado `4 = Jueves`, `5 = Viernes`), validación de no solapamiento, fin > inicio, rechazo de fechas pasadas en bloqueos y rechazo de cruce de medianoche.
  * Cálculo de `"Citas Hoy"` y `"Próxima Cita"` excluyendo `status = 'cancelled'` y respetando la zona horaria del profesional.
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest** contra Supabase aislado; entrada inmediata: `ui-to-api-db-2026-12-24-bloqueos-horarios.md` — hipótesis)*:
  * Contratos y validaciones backend de `PUT /api/professionals/settings` (campo `appointment_duration`), `POST /api/availability/rules` (solapamiento/invertido directo vía API), `GET/POST/DELETE /api/availability/blocks` (fechas pasadas `SCRUM-24`, longitud `reason` `SCRUM-25`, rango `fin <= inicio` directo, `201` vs `200`, `DELETE` inexistente `404` vs `200`), `GET /api/appointments` y `POST /api/appointments/[id]/cancel`.
  * Políticas RLS multi-tenant con dos profesionales distintos sobre `availability_rules`, `time_blocks` y `appointments`.
  * Rechazo de cancelación sobre turnos pasados, ya cancelados o ajenos sin disparar correos duplicados.
* **E2E (UI)** *(herramienta sugerida: **Playwright**; `SCRUM-11` ya cuenta con sesión exploratoria UI ejecutada)*:
  * Configurar días (`+ Añadir intervalo` al activar un día inactivo) y duración (`15–120` min → `"Duración actualizada"`) en `/dashboard/availability` y comprobar reflejo en `/<slug>` (`SCRUM-10`).
  * Regresión de `SCRUM-24` (fecha pasada), `SCRUM-25` (desborde `Motivo` 260 chars), `SCRUM-26` (`#52/#58`) y `SCRUM-27` (accesibilidad `aria-label`, `href=""`, recorte `input[type="date"]`) (`SCRUM-11`).
  * Consultar `/dashboard` en vista `"Lista"` y vista `"Calendario"` mensual (`"Diciembre De 2026"`), cancelar turno futuro verificando actualización inmediata de lista + KPIs, respeto de `time_blocks` y llegada del correo al cliente (`SCRUM-12`, `SCRUM-13`).

## 3. Pruebas No Funcionales
* **Seguridad y accesibilidad**:
  * Aislamiento estricto por RLS entre profesionales (intentos cruzados por ID de turno o bloqueo de otro profesional) y ausencia de XSS en `Motivo (Opcional)` *(ya verificado escapado en `session-2026-12-24-bloqueos-horarios.md`)*.
  * Corrección de accesibilidad UI (`SCRUM-27`: `aria-label` en botones solo-ícono y `href` válido en navegación activa).
* **Performance**:
  * No hay SLA acordados (`prd.md` §5); `04-notas-tecnicas.md` advierte que el cálculo al vuelo de slots puede degradarse en agendas cargadas. Medir línea base con **k6** en entorno aislado (50–200 turnos — hipótesis).

## 4. Necesidades de Entorno y Datos
> En `environments.md` solo consta **Producción** (`https://cita-ai.vercel.app/`), sin restauración ni seed. Ya se cuenta con `.env` configurado con la cuenta descartable `qa-eco-20261223@mailinator.com` (reutilizada en el Smoke Test `PASSED` y la sesión exploratoria UI de `SCRUM-11`, con limpieza de datos temporales al cierre), pero **persiste el bloqueo estructural** para pruebas multi-tenant (RLS), concurrencia, errores `500` y turnos pasados.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado (UAT o equivalente) con base Supabase separada y reset | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Cuenta descartable en `.env` para pruebas UI/API acotadas | Producción *(acotado con teardown)* | **Sí (acotado)** | `.env`, `session-2026-12-24-bloqueos-horarios.md`, `ui-to-api-db-2026-12-24-bloqueos-horarios.md` |
| Segunda cuenta profesional sintética para pruebas RLS multi-tenant | Entorno aislado | **No** | `test-data-strategy.md` · §2 (prohibido usar la cuenta de Fernando) |
| Seed con turnos pasados, futuros `confirmed`, `cancelled` y bloqueos solapados | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §3 (sin seed ni acceso directo de QA a DB) |
| Buzón mock/sandbox funcional para verificar correo al cancelar (`SCRUM-13`) | Entorno aislado / Producción | **No (Bloqueado por fallo de correo)** | `inspeccion-SCRUM-13.md` (`0` correos recibidos en Mailinator el 24/12/2026) |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-6` y estado verificado de `SCRUM-10`..`SCRUM-13` | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/epic.md` y sus `story.md` |
| Inspecciones Shift-Left completas de las 4 historias | `.context/testing/inspections/inspeccion-SCRUM-10.md`, `inspeccion-SCRUM-11.md`, `inspeccion-SCRUM-12.md` e `inspeccion-SCRUM-13.md` |
| Sesión exploratoria UI de `SCRUM-11`, handoff UI→API/DB y 4 bugs creados en Jira (`SCRUM-24`–`SCRUM-27`) | `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`; `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-24-bloqueos-horarios.md`; `.context/testing/exploratory/bugs/bug-2026-12-24-*.md` |
| Errores históricos de `day_of_week`, limitación de medianoche, RLS y ausencia de tests | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Entornos y falta de seed/acceso DB/reset | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Herramientas (Vitest/Jest, Postman/Newman, k6) y prueba de carga con 50–200 turnos | **Hipótesis** — propuesta de estrategia QA sin umbral ni herramienta aprobados en documentos |

## Contradicciones detectadas
* **Uso de `time_blocks.reason`:** `04-notas-tecnicas.md` afirma que no se usa; Producción lo expone en UI sin límite de longitud (`SCRUM-25`).
* **Duración de turno (`50` min):** v0.3 §4.2 y entrevistas contemplaban `50` minutos; Producción impone desplegable cerrado (`15, 30, 45, 60, 90, 120` min) usando campo JSON `appointment_duration`.
* **Vista mensual (`#57`):** el ticket histórico reportaba ausencia de vista mensual; Producción ya dispone de selector `"Lista"` / `"Calendario"` mensual (`SCRUM-12`).
* **Correo de cancelación (`SCRUM-13`):** exigido por `prd.md` §3 Feature 4 y v0.3 §6.3, pero no llegó ningún correo a Mailinator el 24/12/2026.

## Preguntas abiertas
* **Bloqueante de negocio (`SCRUM-11` / `SCRUM-26`):** ¿Qué regla elige Producto cuando un bloqueo coincide con turnos `confirmed` (`#52`, `#58`)?
* **Bloqueante de correo (`SCRUM-13`):** ¿Por qué los correos de cancelación tampoco llegan a Mailinator desde Producción?
* ¿Cuándo se corregirán `SCRUM-24` (fechas pasadas), `SCRUM-25` (límite y wrapping de `Motivo`) y la desincronización de `"Citas Hoy"`/`"Próxima Cita"` tras cancelar (`SCRUM-12`/`SCRUM-13`)?
* ¿Se agregará `50` minutos al desplegable (`SCRUM-10`), aviso de reemplazo total y precarga de horario al activar un día?
* ¿Se retirarán las tarjetas `"Clientes Totales"`/`"Ingresos Mes"` (`En desarrollo`) y se definirá el alcance de `#71` (*no-show*), motivo de cancelación (`TBD`) y carga manual de turnos?
