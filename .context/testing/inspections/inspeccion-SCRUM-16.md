# Reporte de Inspección de Requisitos: Prevención de superposición, concurrencia y zonas horarias

**Historia:** SCRUM-16 (Epic SCRUM-7)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema y al PRD — Bloqueante (Análisis 4 y 5 — `#35`, `RN-01`) | En Producción (24/12/2026), al abrir `/qa-curso-eco-2026-147` desde `America/Mexico_City` (`UTC-6`) instantes después de reservar `14:00` (`17:00Z`), `GET /api/public/availability` devolvió etiquetas fijas en `UTC-3` sin ninguna leyenda de huso horario **y volvió a mostrar el slot `14:00` ya ocupado como disponible** (posible caché Edge/Next.js). | Bloquear aprobación hasta investigar/deshabilitar caché en `GET /api/public/availability` (`Cache-Control: no-store`) y definir explícitamente la conversión o etiquetado de zona horaria. |
| 2 | Riesgo de concurrencia sin transacción atómica (Análisis 4 y 6) | `prd.md` §3 Feature 2 y `system-design.md` §5 confirman que `POST /api/public/appointments` usa doble verificación sin transacción atómica ni constraint de exclusión en PostgreSQL, y la causa del primer caso de turno duplicado (`#33`) sigue sin confirmarse. | Exigir restricción/función atómica en PostgreSQL y prueba de concurrencia real en un entorno aislado antes de aprobar Escenario 2. |
| 3 | Contradice al sistema — Copy y recarga (Análisis 5 — `#41`) | Al recibir `409 SLOT_OCCUPIED`, Producción muestra `"Lo sentimos, este horario acaba de ser reservado. Por favor, selecciona otro."` y conserva nombre/correo, pero no recarga automáticamente el calendario (requiere pulsar `"Cambiar horario"`), a diferencia de v0.3 §5.2. | Confirmar con Producto si el texto actual (`409 SLOT_OCCUPIED`) y el botón `"Cambiar horario"` son definitivos. |
| 4 | Granularidad / Historia compuesta (Análisis 6 — INVEST) | Mezcla integridad transaccional de concurrencia (`POST`) con caché y representación de zonas horarias (`GET` + UI). | Evaluar dividir en dos historias técnicas si se abordan en iteraciones distintas. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como cliente final, quiero que el sistema verifique la disponibilidad y respete la zona horaria al confirmar mi reserva, para evitar dobles turnos y conservar mis datos si alguien tomó el horario antes

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Colisión secuencial (`RN-02`, `#41`)
**Given** que otro cliente reservó el slot `14:00` segundos antes
**When** un segundo cliente intenta confirmar ese mismo slot
**Then** `POST /api/public/appointments` devuelve HTTP `409` (`code: "SLOT_OCCUPIED"`) sin crear un segundo turno, muestra el mensaje de colisión acordado, conserva nombre y correo en el formulario y permite elegir otro horario actualizado

### Escenario 2: Concurrencia estrictamente simultánea
**Given** que dos solicitudes `POST /api/public/appointments` para el mismo profesional y `start_time` llegan simultáneamente
**Then** la transacción/restricción atómica en PostgreSQL confirma exactamente 1 turno (`201`) y rechaza la segunda con HTTP `409` sin error `500` (hipótesis a verificar en entorno aislado)

### Escenario 3: Frescura de disponibilidad y zonas horarias (`#35`)
**Given** que un slot (`17:00Z`) fue reservado o bloqueado y un cliente consulta `/<slug>` desde otro huso horario (`America/Mexico_City`, `UTC-6`)
**When** se ejecuta `GET /api/public/availability`
**Then** la respuesta no entrega datos cacheados obsoletos (el slot `17:00Z` no aparece disponible en ningún navegador/contexto)
**And** la UI muestra explícitamente la zona horaria o convierte las etiquetas a la hora local del visitante según defina Producto
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — reaparición de un slot ya reservado en contexto nuevo (`America/Mexico_City`), etiquetas horarias sin indicación de huso (`UTC-3` vs. `UTC-6`) y ausencia de transacción atómica en BD.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-16-concurrencia-y-zonas-horarias/story.md` |
| Huecos de concurrencia, zonas horarias y causa sin confirmar del primer duplicado | `.context/architecture/prd.md` · §3 Feature 2, §6 Riesgos |
| Rechazo `409 SLOT_OCCUPIED` conservando nombre y correo (`#41`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-16-concurrencia-y-zonas-horarias/evidence/2026-12-24-colision-horario-tomado.png` |
| Etiquetas fijas `UTC-3` sin indicador y reaparición de `14:00` ocupado en `America/Mexico_City` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/stories/STORY-SCRUM-16-concurrencia-y-zonas-horarias/evidence/2026-12-24-zona-horaria-mexico.png` |
| Cabecera `Cache-Control: no-store` y restricción atómica en PostgreSQL | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Cierre de `#35` vs. Producción:** `#35` se dio por resuelto en abril 2026, pero en `America/Mexico_City` las etiquetas siguen en `UTC-3` sin aclaración y se sirvió un slot ya reservado como disponible.

## Preguntas abiertas
* ¿Por qué `GET /api/public/availability` volvió a ofrecer `14:00` (`17:00Z`) ya reservado al abrirse desde `America/Mexico_City` (caché HTTP/Vercel Edge)?
* ¿Se convertirán las etiquetas a la zona horaria del visitante o se mostrará una etiqueta explícita del huso del profesional?
* ¿Cuándo se implementará la transacción/constraint atómico en PostgreSQL y cuál fue la causa raíz de `#33`?
