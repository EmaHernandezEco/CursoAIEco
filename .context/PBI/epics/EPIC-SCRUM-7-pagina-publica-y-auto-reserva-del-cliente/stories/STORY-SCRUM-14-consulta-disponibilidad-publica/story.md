# Story: Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles sin crear cuenta, para elegir un turno sin intercambiar mensajes
**ID:** SCRUM-14
**Epic:** SCRUM-7
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles sin crear cuenta, para elegir un turno sin intercambiar mensajes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende únicamente de que el profesional tenga un `slug` y disponibilidad configurada (`SCRUM-2`, `SCRUM-10`). |
| Negociable | Sí | La presentación de calendario (selector diario actual vs. vista semanal deseada) es negociable con diseño. |
| Valiosa | Sí | Elimina el intercambio manual de mensajes por WhatsApp/Instagram (propuesta de valor central). |
| Estimable | Parcial | En vivo se confirmaron tres brechas clave que requieren definición/corrección: selector diario vs. semanal, ausencia de tope futuro (`#63`, ofrece `2027-12-23`) e incumplimiento de `RN-03` en backend (`2025-12-18` devuelve 8 slots). |
| Pequeña | Sí | Se enfoca exclusivamente en la consulta y visualización pública de disponibilidad (`GET /api/public/availability`). |
| Testeable | Sí | Verificable sin sesión comprobando exclusión de bloqueos/turnos/fechas pasadas, horizonte máximo, responsividad móvil y `slug` inexistente. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Consulta pública de horarios disponibles sin autenticación (Happy Path)
**Given** que existe un profesional con `slug` `"qa-curso-eco-2026-147"`, disponibilidad configurada (`09:00–17:00`, duración `60` min) y sin sesión iniciada
**When** un cliente final abre `https://cita-ai.vercel.app/qa-curso-eco-2026-147` y consulta una fecha futura con disponibilidad
**Then** el sistema invoca `GET /api/public/availability?professionalId=<id>&date=<YYYY-MM-DD>` sin exigir login y muestra los slots disponibles del día sin exponer ningún buscador ni listado de otros profesionales *(si se mantiene selector diario o se migra a vista semanal y si se muestra zona horaria queda pendiente de definir con Producto)*

### Escenario 2: Exclusión obligatoria de horarios pasados (`RN-03`), turnos confirmados y bloqueos (Regla de Negocio)
**Given** que el profesional tiene un bloqueo activo (`09:00–11:00`) o un turno `confirmed` en una fecha futura, y existen fechas anteriores a hoy (`2025-12-18`)
**When** el cliente consulta la fecha con bloqueo o ingresa una fecha/hora pasada en el selector o en `GET /api/public/availability`
**Then** los horarios cubiertos por bloqueos o turnos `confirmed` no se ofrecen (p. ej., solo muestra `11:00` a `16:00`)
**And** el backend y la interfaz **no devuelven ni ofrecen ningún horario en el pasado (`RN-03`)** *(hoy fallando en Producción: `GET /api/public/availability?...&date=2025-12-18` devolvió 8 slots `09:00`–`16:00`)*

### Escenario 3: Límite de anticipación máxima para reservas futuras (Regla de Negocio — Ticket #63)
**Given** que el cliente selecciona fechas futuras en `https://cita-ai.vercel.app/<slug>`
**When** intenta consultar una fecha más allá de la anticipación máxima definida por Producto *(valor `N` días pendiente de definición — Hipótesis; hoy en Producción `max=""` permite consultar `2027-12-23`)*
**Then** el selector y el endpoint `GET /api/public/availability` impiden avanzar u ofrecer horarios fuera de la ventana habilitada

### Escenario 4: Acceso a un `slug` inexistente o profesional sin disponibilidad configurada (Caso Borde)
**Given** que un visitante abre `https://cita-ai.vercel.app/slug-inexistente-qa-2026`, o la URL de un profesional sin reglas en `availability_rules`
**When** la página carga
**Then** ante `slug` inexistente devuelve HTTP `404` con una pantalla de profesional no encontrado *(hoy muestra `"404 This page could not be found."` de Next.js en inglés; personalización en español pendiente de confirmar — Hipótesis)*
**And** ante un profesional sin horarios configurados muestra un estado claro indicando que no hay horarios disponibles

### Escenario 5: Visualización y selección en navegador móvil (Caso Borde)
**Given** que el cliente abre `https://cita-ai.vercel.app/<slug>` desde un viewport móvil (`390x844`)
**When** consulta los horarios disponibles del día
**Then** la tarjeta del profesional y la grilla de turnos se apilan sin desborde horizontal (`scrollWidth <= clientWidth`) permitiendo tocar cada horario con facilidad

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Sin sesión, `https://cita-ai.vercel.app/qa-curso-eco-2026-147` carga sin exigir login, consulta `GET /api/public/availability?professionalId=...&date=2026-12-24` (HTTP `200`) y muestra un selector de **un solo día** (`"Selecciona una fecha"`, `<input type="date">`), no un calendario semanal; para `24/12/2026` lista `11:00` a `16:00` (excluyendo `09:00` y `10:00` bloqueados) y no indica la zona horaria | `evidence/2026-12-24-disponibilidad-publica-desktop.png` | Coincide en acceso sin cuenta, sin marketplace y resta de bloqueos (`prd.md` §3, `04-notas-tecnicas.md`); **contradice** `02-notas-entrevistas.md` (Sofía) y `03-especificacion-funcional-v0.3.md` §5.1, que hablaban de ver la disponibilidad de la semana completa |
| El input `type="date"` define `min="2026-12-24"` pero **`max=""`** (sin límite superior): al ingresar `2027-12-23` (un año en el futuro), `GET /api/public/availability?...&date=2027-12-23` devuelve HTTP `200` y ofrece los 8 horarios `09:00` a `16:00` como reservables | `evidence/2026-12-24-disponibilidad-publica-futuro-2027.png` | Confirma en vivo el incidente `06-tickets-soporte-resumen.md` · `#63` (reservas accidentales a un año vista sin anticipación máxima) |
| Al escribir directamente una fecha pasada (`2025-12-18`) en el input de fecha (omitiendo el `min` del datepicker), `GET /api/public/availability?...&date=2025-12-18` devuelve HTTP `200` y **ofrece los 8 horarios `09:00` a `16:00` como disponibles** | `evidence/2026-12-24-disponibilidad-publica-fecha-pasada.png` | **Contradice directamente `RN-03`** (`03-especificacion-funcional-v0.3.md` §5.2: no ofrecer horarios en el pasado) |
| En viewport móvil (`390x844`), la tarjeta de perfil y la grilla de horarios se apilan verticalmente sin desborde horizontal (`scrollWidth: 375 === clientWidth: 375`) | `evidence/2026-12-24-disponibilidad-publica-movil.png` | Consistente con la expectativa de uso móvil de `prd.md` §5 |
| Al visitar un `slug` inexistente (`/slug-inexistente-qa-2026`), devuelve HTTP `404` con la pantalla estándar de Next.js en inglés: `"404 This page could not be found."` | `evidence/2026-12-24-slug-inexistente.png` | Evita error `500`, pero **ningún documento especificaba** esta pantalla genérica en inglés en lugar de un mensaje personalizado en español |

## Notas de QA
* **Sin marketplace confirmado:** la página pública solo muestra el perfil del profesional del `slug` consultado, sin buscador ni enlaces a otros profesionales.
* **Pendiente por verificar:** estado visual de un profesional sin reglas configuradas en `availability_rules` y verificación en Capa API de si `POST /api/public/appointments` rechaza reservar un slot del pasado (`2025-12-18`) aunque `GET /api/public/availability` lo muestre.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| URL pública propia, sin registro de cliente, sin marketplace y uso web en celular | `.context/architecture/prd.md` · §1, §3 Feature 3, §5 Compatibilidad; `.context/Confluence-corporativo/01-minuta-kickoff.md` |
| Ver disponibilidad completa de la semana y regla `RN-03` (sin horarios pasados) | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 4 (Sofía); `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.1, §5.2 |
| Cálculo al vuelo descontando turnos `confirmed` y `time_blocks`; `GET /api/public/availability` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `slots`, `endpoints` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion` |
| Reporte de avance indefinido hacia el futuro (reserva accidental para el año siguiente) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #63 |
| Acceso público sin login, selector de fecha única (`?date=YYYY-MM-DD`) y exclusión de bloqueos `09:00–11:00` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-publica-desktop.png` |
| Ausencia de `max` en `input[type="date"]` y oferta de 8 slots en `2027-12-23` (`#63`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-publica-futuro-2027.png` |
| Respuesta `200 OK` ofreciendo 8 slots disponibles para fecha pasada `2025-12-18` (incumple `RN-03`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-publica-fecha-pasada.png` |
| Renderizado móvil (`390x844`) sin desborde horizontal | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-disponibilidad-publica-movil.png` |
| Pantalla genérica Next.js `"404 This page could not be found."` ante `slug` inexistente | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-slug-inexistente.png` |
| Ventana exacta de anticipación máxima (`N` días), personalización de pantalla 404 en español y estado sin reglas configuradas | **Hipótesis** — aún no verificado en vivo ni definido en documentos |

## Contradicciones detectadas
* **Vista semanal vs. selector diario:** `02-notas-entrevistas.md` (Entrevista 4) y `03-especificacion-funcional-v0.3.md` §5.1 describen ver la disponibilidad de la semana completa, mientras Producción muestra un selector de fecha individual (`<input type="date">`) consultando un día por vez (`?date=YYYY-MM-DD`).
* **Exclusión de horarios pasados (`RN-03`):** `03-especificacion-funcional-v0.3.md` §5.2 prohíbe mostrar horarios en el pasado; en Producción, el backend `GET /api/public/availability` devuelve slots `09:00`–`16:00` para `2025-12-18` (solo existe atributo HTML `min` en cliente).
* **URL pública:** `03-especificacion-funcional-v0.3.md` y `04-notas-tecnicas.md` usan `cita.ai/<slug>`, mientras que `nota-ambientes-y-accesos.md` y Producción usan `https://cita-ai.vercel.app/<slug>`.

## Preguntas abiertas
* ¿Cuál debe ser la anticipación máxima permitida para reservar a futuro (`TBD` en `03` §5.2 y ticket `#63`, confirmado activo en 2027)?
* ¿Se validará `RN-03` (rechazo de fechas/horarios pasados) en el backend `GET /api/public/availability` y `POST /api/public/appointments`?
* ¿El selector diario actual reemplaza definitivamente la vista semanal deseada en las entrevistas y la especificación v0.3?
* ¿Se personalizará la pantalla `404` de `slug` inexistente en español en lugar de `"404 This page could not be found."`?
* ¿Qué matriz de navegadores, sistemas operativos y resoluciones móviles debe garantizarse (`prd.md` §5)?
* ¿Se debe mostrar explícitamente la zona horaria en la que se presentan los slots en la página pública?
