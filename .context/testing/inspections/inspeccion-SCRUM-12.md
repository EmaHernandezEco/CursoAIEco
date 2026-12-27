# Reporte de Inspección de Requisitos: Consulta de la agenda de turnos del profesional

**Historia:** SCRUM-12 (Epic SCRUM-6)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema / Posible defecto (Análisis 5) | Tras cancelar el único turno futuro, `"Próximas Citas"` pasó a `"No tienes citas próximas"`, pero los KPI superiores mantuvieron `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"`. | Reportar y corregir la consulta/refresco de KPIs para excluir turnos `cancelled` y revalidar estado tras cancelación. |
| 2 | Contradice al PRD (Análisis 4 y 5) | `/dashboard` muestra las tarjetas `"Clientes Totales (-- En desarrollo)"` e `"Ingresos Mes (-- En desarrollo)"`, mientras `prd.md` §1 declara pagos y reportes explícitamente fuera de alcance. | Confirmar con Producto si se retiran esas tarjetas placeholder del panel productivo. |
| 3 | Contradice a soporte histórico (Análisis 5 — `#57`) | Ticket `#57` reportaba ausencia de vista mensual, pero Producción (24/12/2026) ya incluye selector `"Lista"` / `"Calendario"` mensual (`"Diciembre De 2026"`). | Incorporar formalmente la vista `"Calendario"` mensual en el alcance aprobado y cerrar la ambigüedad de `#57`. |
| 4 | Contradice al sistema / Incompletitud (Análisis 2 y 5) | Escenario 1 esperaba hora de fin, correo electrónico y estado por turno; en `"Lista"` solo se muestran nombre, fecha, hora de inicio y botones `"Contactar"` / `"Cancelar"`. Además no hay definición para filtros de turnos pasados/cancelados ni para `#71` (*no-show*) o carga manual. | Acordar con Producto los campos mínimos de la tarjeta y confirmar si turnos pasados/cancelados y *no-show* quedan fuera de esta historia. |
| 5 | Seguridad / Casos Borde (Análisis 2 y 6) | El aislamiento RLS entre dos profesionales (`GET /api/appointments`) y el comportamiento multi-huso horario (`#35`) aún no cuentan con evidencia de ejecución, y falta escenario de error de carga `500`. | Exigir prueba multi-cuenta (RLS) y multi-`timezoneId` en Fase 6 y añadir escenario de fallo de carga (hipótesis). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Consulta consistente en vista Lista, Calendario mensual y KPIs
**Given** que el profesional autenticado posee turnos futuros en estado `confirmed`
**When** accede a `/dashboard` y alterna entre `"Lista"` y `"Calendario"` mensual
**Then** visualiza únicamente sus turnos confirmados vigentes en ambas vistas con los campos acordados por Producto (hoy: nombre, fecha, hora inicio, `"Contactar"`, `"Cancelar"`; hora de fin/correo/estado pendientes de confirmar)
**And** `"Citas Hoy"` y `"Próxima Cita"` reflejan exclusivamente turnos `confirmed` (excluyendo `cancelled`)

### Escenario 2: Estado vacío consistente tras no tener turnos confirmados
**Given** que el profesional no tiene turnos futuros en estado `confirmed`
**When** visualiza `/dashboard`
**Then** muestra `"No tienes citas próximas"` / `"Comparte tu perfil público para empezar a recibir reservas."`, `"Citas Hoy: 0"` y `"Próxima Cita: --"`

### Escenario 3: Aislamiento de datos mediante RLS y consistencia horaria
**Given** que existen otros profesionales con turnos y clientes en otros husos horarios (`#35`)
**When** el profesional consulta `/dashboard` o `GET /api/appointments`
**Then** recibe solo turnos propios (`auth.uid() = professional_id`) mostrados en su zona horaria sin desplazamientos ni duplicados

### Escenario 4: Error de servidor al cargar la agenda
**Given** que `GET /api/appointments` falla con HTTP `500`
**Then** el panel muestra un estado de error claro con opción de reintento sin quedarse en blanco (hipótesis)
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — defecto visible de KPIs desincronizados tras cancelar y presencia de tarjetas `"Ingresos Mes"` fuera de alcance del PRD.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-12-consulta-agenda-de-turnos/story.md` |
| Exclusión de pagos y reportes | `.context/architecture/prd.md` · §1 Fuera de alcance acordado |
| Vista `"Lista"`, vista `"Calendario"` mensual (`"Diciembre De 2026"`), tarjetas `"En desarrollo"` y KPIs sin actualizar tras cancelación | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-6-disponibilidad-agenda-y-gestion-de-turnos/stories/STORY-SCRUM-12-consulta-agenda-de-turnos/evidence/2026-12-24-agenda-estado-vacio.png` |
| Valores exactos de KPI en estado vacío y manejo de error `500` | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Vista mensual (`#57`):** ya implementada en Producción frente al reporte histórico de mayo 2026.
* **Tarjetas `"Ingresos Mes"` / `"Clientes Totales"`:** presentes en `/dashboard` aunque reportes y pagos están fuera de alcance en `prd.md` §1.

## Preguntas abiertas
* ¿Se corrige el cómputo/refresco de `"Citas Hoy"` y `"Próxima Cita"` para excluir turnos `cancelled`?
* ¿Se retiran las tarjetas `"En desarrollo"` y qué campos exactos deben figurar en cada tarjeta de turno?
* ¿Quedan fuera de esta historia los turnos pasados/cancelados, *no-show* (`#71`) y carga manual de turnos?
