# Reporte de Inspección de Requisitos: Consulta pública de disponibilidad sin cuenta

**Historia:** SCRUM-14 (Epic SCRUM-7)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema / Regla crítica `RN-03` — Bloqueante (Análisis 5) | Al ingresar manualmente una fecha pasada (`2025-12-18`), `GET /api/public/availability?professionalId=...&date=2025-12-18` devuelve HTTP `200` ofreciendo los 8 slots `09:00`–`16:00` como disponibles, violando `RN-03` (el único freno es el atributo HTML `min` en cliente). | Validar fechas/horarios pasados en el backend `GET /api/public/availability` (devolver lista vacía o HTTP `400`) y bloquear la historia hasta corregirlo. |
| 2 | Contradice al sistema / Brecha `#63` (Análisis 4 y 5) | `prd.md` §3 Feature 2 deja sin definir la anticipación máxima y el ticket `#63` reporta reservas accidentales a un año vista; en Producción `input[type="date"]` tiene `max=""` y ofrece 8 slots en `2027-12-23`. | Definir con Producto un tope de anticipación máxima (`N` días, ej. 30/60/90 días — hipótesis) y aplicarlo en UI (`max`) y backend. |
| 3 | Contradice a documentos (Análisis 5) | Las entrevistas (Sofía) y v0.3 §5.1 hablaban de ver la disponibilidad de la semana completa, pero Producción presenta un selector de un solo día (`<input type="date">`, `?date=YYYY-MM-DD`). | Confirmar con Producto si el selector diario actual reemplaza definitivamente la vista semanal. |
| 4 | Observado sin documento / UX y localización (Análisis 5 y 6) | Un `slug` inexistente muestra la página genérica de Next.js en inglés (`"404 This page could not be found."`) y la página pública no muestra ninguna leyenda de zona horaria ni matriz de dispositivos móviles acordada (`prd.md` §5). | Personalizar pantalla `404` en español, mostrar la zona horaria visible y acordar matriz mínima de compatibilidad móvil (hipótesis). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles sin crear cuenta, para elegir un turno sin intercambiar mensajes

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Consulta pública de horarios disponibles sin sesión
**Given** que existe un profesional con `slug` válido y reglas en `availability_rules`
**When** un visitante sin cuenta abre `https://cita-ai.vercel.app/<slug>` y selecciona una fecha válida
**Then** `GET /api/public/availability` devuelve HTTP `200` listando los slots libres sin exigir login ni exponer marketplace, indicando explícitamente la zona horaria (hipótesis)

### Escenario 2: Exclusión obligatoria de horarios pasados (`RN-03`), bloqueos y turnos confirmados
**Given** que existen horarios pasados (`2025-12-18`), turnos `confirmed` y `time_blocks` activos
**When** se consulta desde UI o directamente vía `GET /api/public/availability`
**Then** el backend y la UI excluyen todo horario en el pasado (`RN-03`), turnos confirmados y bloques en `time_blocks`

### Escenario 3: Anticipación máxima para reservas futuras (`#63`)
**Given** que Producto define una ventana máxima de `N` días (pendiente de confirmar — hipótesis)
**When** el visitante intenta consultar una fecha posterior al límite
**Then** el selector (`max`) y el backend impiden consultar u ofrecer horarios fuera de la ventana habilitada

### Escenario 4: `slug` inexistente, profesional sin horarios y vista móvil
**Given** que el visitante abre un `slug` inexistente, un profesional sin reglas, o accede en móvil (`390x844`)
**Then** ante `slug` inexistente devuelve HTTP `404` con mensaje en español (hipótesis); sin reglas muestra estado vacío claro; y en móvil renderiza sin desborde horizontal (`scrollWidth <= clientWidth`)
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — incumplimiento directo de `RN-03` en el backend (`GET /api/public/availability` ofrece slots en `2025-12-18`) y ausencia de tope futuro (`#63`, `2027-12-23`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-14-consulta-disponibilidad-publica/story.md` |
| Alcance público sin marketplace, anticipación máxima pendiente y compatibilidad móvil | `.context/architecture/prd.md` · §3 Feature 2 y 3, §5 Compatibilidad |
| Selector diario, `max=""` ofreciendo `2027-12-23`, `200 OK` ofreciendo `2025-12-18`, móvil `390x844` sin desborde y `404` Next.js en inglés | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-14-consulta-disponibilidad-publica/evidence/2026-12-24-disponibilidad-publica-fecha-pasada.png` |
| Ventana máxima `N` días, leyenda de zona horaria y `404` personalizado en español | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Exclusión de horarios pasados (`RN-03`):** v0.3 §5.2 lo exige, pero Producción devuelve 8 slots en `2025-12-18`.
* **Vista semanal vs. selector diario:** entrevistas y v0.3 §5.1 planteaban vista semanal; Producción usa `<input type="date">` por día.

## Preguntas abiertas
* ¿Cuál es la anticipación máxima oficial (`#63`) y cuándo se corregirá el rechazo de fechas pasadas (`RN-03`) en `GET /api/public/availability`?
* ¿Se mantiene el selector diario o se construirá vista semanal?
* ¿Se personalizará la página `404` en español y se mostrará la zona horaria?
