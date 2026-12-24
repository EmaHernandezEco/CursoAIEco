# Reporte de Inspección de Requisitos: Correo celebratorio y banner de límite en el panel del profesional

**Historia:** SCRUM-23 (Epic SCRUM-9)
**Fecha:** 23/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al PRD (Análisis 4) | `prd.md` §3 Feature 5 declara explícitamente que el texto exacto del mensaje del banner y del botón **no está resuelto**; los Escenarios 2 y 3 fijan `"Más información sobre el Plan Pro"` (tomado de `05-hilo-mail-cambio-de-alcance.md`) como si fuera definitivo. | Marcar la etiqueta del botón y el texto del banner como pendientes de ratificación final de Producto antes de automatizar aserciones literales. |
| 2 | Contradicción interna (Análisis 3) | El Escenario 1 fija que el correo celebratorio se envía al registrarse el cliente `#10`, mientras las Preguntas abiertas recogen la evidencia del ticket `#61` donde el profesional «se enteró después, cuando le llegó el mail» tras bloquearse el `#11`. | Aclarar con Producto/Desarrollo el evento exacto de disparo (cliente `#10` creado vs. primer intento bloqueado del `#11`). |
| 3 | Ambigüedad (Análisis 1) | `"tono celebratorio"`, `"visible y no invasivo"` y `"registra el interés"` no son objetivamente testeables sin definir texto aprobado, ubicación del banner y evento/tabla donde se audita el clic (> 15 %). | Definir qué pantalla/mensaje ve el profesional al pulsar el botón y en qué tabla o evento analítico se verifica el registro del clic. |
| 4 | Casos Borde faltantes (Análisis 2) | Faltan definiciones para: clics repetidos del mismo profesional en el botón del banner (¿duplica métrica de conversión?), fallo de envío del correo celebratorio, y visualización de progreso (`X / 10 clientes`) antes de llegar al límite. | Agregar escenario de idempotencia del registro de interés por profesional y confirmar si se mostrará o no un contador de progreso previo a los 10 clientes. |
| 5 | Observado fuera de alcance del PRD (Análisis 5) | En `/dashboard` con `0` clientes (`2026-12-23-dashboard-sin-banner-limite.png`) aparecen tarjetas `"Clientes Totales"` e `"Ingresos Mes"` con `"-- / En desarrollo"`, cuando `prd.md` §1 excluye pagos y reportes. Además, el límite `>= 10` quedó `Sin verificar` por restricción de no carga masiva en Producción. | Consultar a Producto si esas tarjetas `"En desarrollo"` deben retirarse o documentarse, y habilitar un entorno aislado (UAT) para verificar el límite de 10 clientes sin contaminar Producción. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero recibir un correo celebratorio y ver un banner permanente en mi panel al alcanzar los 10 clientes, para entender que mis clientes actuales siguen reservando y poder expresar interés en un plan superior

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Envío único del correo celebratorio en el evento definido
**Given** que un profesional en plan gratuito alcanza el evento disparador acordado (registro del 10.º cliente único — pendiente confirmar frente a intento del 11.º en `#61`)
**When** se produce dicho evento por primera vez para ese profesional
**Then** el sistema envía un único correo al profesional que felicita su crecimiento, aclara explícitamente que sus 10 clientes actuales pueden seguir reservando y que no se pueden agregar nuevos (`#46`)
**And** reservas posteriores de clientes existentes o intentos bloqueados no reenvían el correo repetidamente

### Escenario 2: Banner permanente en el panel al alcanzar el límite
**Given** que el profesional alcanzó los 10 clientes únicos
**When** accede a `/dashboard` o `/dashboard/clients`
**Then** visualiza un banner permanente informando el límite de 10 clientes y un botón de interés en el Plan Pro (texto definitivo pendiente de confirmación; último acordado: `"Más información sobre el Plan Pro"`)

### Escenario 3: Registro idempotente de interés sin cobro
**Given** que el profesional visualiza el banner de límite en su panel
**When** presiona el botón de interés en el Plan Pro (una o varias veces)
**Then** el sistema registra el interés del profesional una única vez por cuenta en el almacenamiento/analítica acordado (hipótesis) sin exigir pago
**And** muestra un mensaje claro confirmando el registro de interés y que el Plan Pro estará disponible próximamente

### Escenario 4: Ausencia de banner por debajo de 10 clientes
**Given** que el profesional tiene menos de 10 clientes únicos
**When** navega por `/dashboard` y `/dashboard/clients`
**Then** no se muestra el banner de límite alcanzado
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — faltan definiciones de negocio (etiqueta definitiva, evento exacto de disparo `#10` vs. `#11`, auditoría del clic) y entorno aislado para verificar `>= 10` clientes.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados e historial INVEST | `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/stories/STORY-SCRUM-23-notificacion-y-banner-limite-profesional/story.md` |
| Límite de 10 clientes, texto de banner/botón sin resolver y exclusión de pagos/reportes | `.context/architecture/prd.md` · §1, §3 Feature 5, §4, Contradicciones detectadas |
| Ausencia de banner con `0` clientes y tarjetas `"Clientes Totales"` / `"Ingresos Mes"` (`En desarrollo`) en `/dashboard` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/stories/STORY-SCRUM-23-notificacion-y-banner-limite-profesional/evidence/2026-12-23-dashboard-sin-banner-limite.png` |
| Vista `/dashboard/clients` con `"0 clientes registrados"` sin indicador `0/10` ni banner | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/stories/STORY-SCRUM-23-notificacion-y-banner-limite-profesional/evidence/2026-12-23-clientes-plan-gratuito-0-de-10.png` |
| Registro idempotente por cuenta del clic en el botón y texto exacto de confirmación tras el clic | **Hipótesis** — propuesta de corrección QA sin documento que lo respalde |

## Contradicciones detectadas
* **Botón del banner:** «Solicitar Upgrade» (`01`) vs. «Ver Opciones» (`03`) vs. «Más información sobre el Plan Pro» (`05`); `prd.md` lo mantiene abierto.
* **Alcance del PRD vs. tarjetas en `/dashboard`:** `prd.md` §1 excluye pagos y reportes, pero `/dashboard` exhibe `"Clientes Totales"` e `"Ingresos Mes"` marcados `"En desarrollo"`.

## Preguntas abiertas
* ¿El correo celebratorio se dispara al crear el cliente `#10` o al bloquearse el cliente `#11` (`#61`)?
* ¿Cuál es la etiqueta definitiva del botón del banner, qué mensaje aparece tras hacer clic y dónde se registra ese clic para medir el > 15 %?
* ¿Se mostrará un indicador de cupo (`X/10`) antes de llegar al límite y deben mantenerse o retirarse las tarjetas `"En desarrollo"` en `/dashboard`?
* ¿Cuándo se dispondrá de un entorno aislado (UAT) para verificar `SCRUM-23` al llegar a 10 clientes sin crear registros masivos en Producción?
