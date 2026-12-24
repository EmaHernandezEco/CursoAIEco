# Story: Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos
**ID:** SCRUM-12
**Epic:** SCRUM-6
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere autenticación del profesional; puede probarse con o sin turnos creados. |
| Negociable | Sí | El formato visual de la agenda (lista, día, semana) es negociable con diseño. |
| Valiosa | Sí | Reemplaza el cuaderno/WhatsApp como fuente única de turnos del profesional. |
| Estimable | Parcial | Faltan definiciones sobre vistas soportadas (diaria vs. semanal/mensual `#57`), filtros de estado y si existe estado *No se presentó* (`#71`) o carga manual de turnos. |
| Pequeña | Sí | Se centra en la consulta y visualización de turnos propios (`GET /api/appointments`). |
| Testeable | Sí | Verificable por aislamiento de datos (RLS), estados (`confirmed`/`cancelled`) y consistencia horaria. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Visualización de turnos próximos propios con estado y datos del cliente (Happy Path)
**Given** que el profesional tiene sesión activa y posee turnos próximos registrados en `appointments`
**When** accede a la sección de agenda del panel (`GET /api/appointments`)
**Then** el sistema muestra únicamente sus propios turnos con fecha, hora de inicio/fin, datos del cliente (nombre y correo) y estado (`confirmed` o `cancelled`)

### Escenario 2: Aislamiento de datos entre profesionales mediante RLS (Regla de Negocio)
**Given** que existen dos profesionales A y B con turnos confirmados en la plataforma
**When** el profesional A consulta su agenda o llama a `GET /api/appointments`
**Then** el sistema devuelve exclusivamente los turnos donde `professional_id` coincide con el usuario autenticado A (`auth.uid() = professional_id`) y nunca expone turnos del profesional B

### Escenario 3: Agenda vacía para profesional recién registrado o sin turnos próximos (Caso Borde)
**Given** que el profesional autenticado no tiene turnos registrados para el período consultado
**When** abre su agenda en el panel
**Then** el sistema muestra un estado vacío comprensible sin errores de carga

### Escenario 4: Visualización consistente de horarios ante clientes de otro huso horario (Caso Borde)
**Given** que un cliente ubicado en otro huso horario (p. ej., México) reservó un turno con un profesional en Argentina
**When** el profesional consulta ese turno en su agenda
**Then** el turno aparece en el horario correspondiente a la zona horaria del profesional sin desplazarse a otro horario ni duplicarse

## Notas de QA
* **Verificar aislamiento:** probar acceso autenticado con dos cuentas de prueba distintas en entorno autorizado para confirmar la política RLS de `appointments`.
* **Comportamientos no especificados a relevar:** comprobar en la app si hoy existe solo vista diaria (`#57`), si se muestran turnos pasados/cancelados y si existe carga manual de turnos (mencionada por Sol en `transcripcion-reunion-2026-05-19.md` `00:03:16`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Consulta de agenda de turnos próximos del profesional | `.context/architecture/prd.md` · §3 Feature 2; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.1 |
| Estados del turno (`confirmed` y `cancelled`), sin aprobación previa | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §9; `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas` |
| Endpoint `GET /api/appointments` y política RLS `auth.uid() = professional_id` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `row level security`, `endpoints` |
| Consistencia horaria entre países (Argentina, México, Chile) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #35; `transcripcion-reunion-2026-05-19.md` · `00:03:28` |
| Campos exactos visibles por turno, vista por defecto y estado vacío | **Hipótesis** — ningún documento detalla las columnas/campos de la vista de agenda ni el mensaje de estado vacío |

## Contradicciones detectadas
* **Agrupación de gestión de turnos:** en `transcripcion-reunion-2026-05-19.md` (`00:09:33`–`00:09:54`), Diego opinó que ver/cancelar turnos debía separarse de la configuración de disponibilidad, mientras Sol y Mariana decidieron agruparlos bajo agenda por ahora. Se mantiene agrupado bajo `SCRUM-6`.

## Preguntas abiertas
* ¿Qué vistas de agenda deben soportarse (solo diaria como reporta `#57`, semanal o mensual)?
* ¿Se incorporará un estado *No se presentó* (*no-show*, pedido en `#71` y `TBD` en `03` §9)?
* ¿Cómo deben filtrarse o mostrarse los turnos cancelados y pasados en el panel?
* ¿Existe o debe existir una funcionalidad de carga manual de turnos por parte del profesional (mencionada en `transcripcion-reunion-2026-05-19.md` `00:03:16`, pero sin endpoint documentado en `04-notas-tecnicas.md`)?
