# Story: Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles de la semana sin crear cuenta, para elegir un turno sin intercambiar mensajes
**ID:** SCRUM-14
**Epic:** SCRUM-7
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como cliente final, quiero acceder a la URL pública de un profesional y ver sus horarios disponibles de la semana sin crear cuenta, para elegir un turno sin intercambiar mensajes.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende únicamente de que el profesional tenga un `slug` y disponibilidad configurada (`SCRUM-2`, `SCRUM-10`). |
| Negociable | Sí | La presentación del calendario semanal y navegación entre semanas es negociable con diseño. |
| Valiosa | Sí | Elimina el intercambio manual de mensajes por WhatsApp/Instagram (propuesta de valor central). |
| Estimable | Parcial | Faltan definiciones de anticipación máxima para avanzar en el calendario (`#63`) y matriz formal de compatibilidad móvil. |
| Pequeña | Sí | Se enfoca exclusivamente en la consulta y visualización pública de disponibilidad (`GET /api/public/availability`). |
| Testeable | Sí | Verificable en incógnito comprobando acceso sin sesión, exclusión de turnos/bloqueos/pasado y manejo de `slug` inexistente. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Consulta pública de slots semanales sin autenticación (Happy Path)
**Given** que existe un profesional con `slug` `"carlos-rojas"`, disponibilidad lunes a viernes `09:00–13:00` y duración de `60` minutos
**And** el cliente final no tiene cuenta ni sesión iniciada
**When** abre `https://cita-ai.vercel.app/carlos-rojas`
**Then** el sistema consulta `GET /api/public/availability` sin exigir login y muestra los slots disponibles de la semana solicitada (`09:00`, `10:00`, `11:00`, `12:00` en días futuros)

### Escenario 2: Exclusión de horarios pasados, turnos confirmados y bloqueos (Regla de Negocio)
**Given** que el profesional tiene para mañana un turno `confirmed` a las `10:00` y un bloqueo en `time_blocks` de `12:00` a `13:00`
**And** para hoy ya pasaron las `11:30`
**When** el cliente consulta la disponibilidad pública de esa semana
**Then** el calendario no muestra horarios pasados de hoy (`RN-03`) ni los horarios de mañana a las `10:00` y `12:00`
**And** sí muestra un horario que hubiera tenido un turno previamente en estado `cancelled`

### Escenario 3: Acceso a un `slug` inexistente o profesional sin disponibilidad configurada (Caso Borde)
**Given** que un visitante abre `https://cita-ai.vercel.app/slug-que-no-existe`, o la URL de un profesional sin reglas en `availability_rules`
**When** la página intenta cargar la disponibilidad
**Then** ante `slug` inexistente muestra una pantalla de profesional no encontrado (sin error 500)
**And** ante un profesional sin horarios configurados muestra un estado claro indicando que no hay horarios disponibles

### Escenario 4: Visualización y selección en navegador móvil (Caso Borde)
**Given** que el cliente abre `https://cita-ai.vercel.app/<slug>` desde un teléfono móvil
**When** navega los días de la semana y revisa los horarios disponibles
**Then** la grilla se adapta al ancho móvil sin desbordes que impidan leer o tocar los horarios

## Notas de QA
* **Sin marketplace:** confirmar que no exista buscador público ni listado de otros profesionales.
* **Anticipación máxima (#63):** comprobar hasta qué fecha futura permite avanzar hoy el calendario y registrar la conducta con `documentar-historia`.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| URL pública propia, sin registro de cliente, sin marketplace y uso web en celular | `.context/architecture/prd.md` · §1, §3 Feature 3, §5 Compatibilidad; `.context/Confluence-corporativo/01-minuta-kickoff.md` |
| Ver disponibilidad completa de la semana y regla `RN-03` (sin horarios pasados) | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 4 (Sofía); `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §5.1, §5.2 |
| Cálculo semanal al vuelo descontando turnos `confirmed` y `time_blocks`; `GET /api/public/availability` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `slots`, `endpoints` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion` |
| Reporte de avance indefinido hacia el futuro (reserva accidental para el año siguiente) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #63 |
| Comportamiento visual exacto ante `slug` inexistente, profesional sin horarios y criterios de responsividad móvil | **Hipótesis** — ningún documento especifica los mensajes exactos ni la matriz de dispositivos/resoluciones |

## Contradicciones detectadas
* **URL pública:** `03-especificacion-funcional-v0.3.md` y `04-notas-tecnicas.md` usan `cita.ai/<slug>`, mientras que `nota-ambientes-y-accesos.md` indica `https://cita-ai.vercel.app/<slug>`. Se toma esta última.

## Preguntas abiertas
* ¿Cuál debe ser la anticipación máxima permitida para reservar a futuro (`TBD` en `03` §5.2 y ticket `#63`)?
* ¿Qué matriz de navegadores, sistemas operativos y resoluciones móviles debe garantizarse (`prd.md` §5)?
* ¿Qué pantalla y mensaje exactos deben mostrarse cuando el `slug` no existe o cuando el profesional aún no configuró disponibilidad?
* ¿Se debe mostrar explícitamente la zona horaria en la que se presentan los slots en la página pública?
