# Story: Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos
**ID:** SCRUM-12
**Epic:** SCRUM-6
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero consultar mi agenda de turnos próximos desde el panel, para saber quién tiene turno y organizar mi jornada sin usar cuadernos.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere autenticación del profesional; puede probarse con o sin turnos creados. |
| Negociable | Sí | La disposición de vistas (`Lista`/`Calendario`) y tarjetas KPI es negociable con diseño. |
| Valiosa | Sí | Reemplaza el cuaderno/WhatsApp como fuente única de turnos del profesional. |
| Estimable | Parcial | Se verificaron las vistas `"Lista"`, `"Calendario"` mensual y estado vacío; persisten definiciones abiertas sobre los campos de cada tarjeta (correo, hora de fin, estado), sincronización de KPIs tras cancelar, tarjetas `"En desarrollo"`, estado *No se presentó* (`#71`) y carga manual de turnos. |
| Pequeña | Sí | Acotada a la consulta y presentación de turnos propios en `/dashboard` (`GET /api/appointments`). |
| Testeable | Sí | Verificable por consistencia entre lista/calendario/KPIs, aislamiento RLS entre dos cuentas, estado vacío y zonas horarias. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Visualización de turnos próximos en vista Lista y vista Calendario mensual (Happy Path)
**Given** que el profesional tiene sesión activa en `/dashboard` y posee turnos próximos en estado `confirmed`
**When** consulta `"Próximas Citas"` en vista `"Lista"` y alterna a vista `"Calendario"`
**Then** en `"Lista"` ve sus turnos próximos con nombre del cliente, fecha, hora de inicio y acciones (`"Contactar"`, `"Cancelar"`) *(mostrar también hora de fin, correo electrónico y etiqueta de estado queda sujeto a definición con Producto — Hipótesis)*
**And** en `"Calendario"` ve los mismos turnos ubicados en el día correspondiente del calendario mensual (`Dom` a `Sáb`)
**And** los indicadores superiores (`"Citas Hoy"` y `"Próxima Cita"`) reflejan exclusivamente turnos vigentes en estado `confirmed`

### Escenario 2: Consistencia del estado vacío y actualización de KPIs sin turnos activos (Caso Borde)
**Given** que el profesional autenticado no tiene turnos futuros en estado `confirmed` (ya sea por cuenta nueva o tras cancelar su único turno)
**When** visualiza `"Próximas Citas"` en `/dashboard`
**Then** el sistema muestra el estado vacío `"No tienes citas próximas"` / `"Comparte tu perfil público para empezar a recibir reservas."` sin errores de carga
**And** los indicadores `"Citas Hoy"` y `"Próxima Cita"` reflejan `0` y sin próximo turno respectivamente *(hoy observado defecto: mantuvieron `"1"` y `"10:00"` tras cancelar — no aceptar como comportamiento válido)*

### Escenario 3: Aislamiento de datos entre profesionales mediante RLS (Regla de Negocio)
**Given** que existen dos profesionales A y B con turnos confirmados en la plataforma
**When** el profesional A consulta `/dashboard` o llama a `GET /api/appointments`
**Then** el sistema devuelve exclusivamente los turnos donde `professional_id` coincide con el usuario autenticado A (`auth.uid() = professional_id`) y nunca expone turnos del profesional B

### Escenario 4: Visualización consistente de horarios ante clientes de otro huso horario (Caso Borde)
**Given** que un cliente ubicado en otro huso horario (p. ej., México) reservó un turno con un profesional en Argentina
**When** el profesional consulta ese turno en `/dashboard` (vista `"Lista"` y `"Calendario"`)
**Then** el turno aparece en la fecha y horario correspondientes a la zona horaria del profesional sin desplazarse ni duplicarse

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| En `/dashboard`, la sección `"Próximas Citas"` (`"Gestiona tus turnos confirmados."`) abre en vista `"Lista"` mostrando nombre del cliente (`"QA Cliente Eco"`), fecha (`"24 de diciembre"`), hora de inicio (`"10:00"`) y botones `"Contactar"` y `"Cancelar"`. No muestra hora de fin, correo electrónico ni etiqueta de estado; tampoco existe botón de carga manual de turnos ni estado *No se presentó*. Arriba muestra 4 tarjetas KPI: `"Citas Hoy"`, `"Próxima Cita"`, `"Clientes Totales (-- En desarrollo)"` e `"Ingresos Mes (-- En desarrollo)"` | `evidence/2026-12-24-agenda-vista-lista.png` | `03-especificacion-funcional-v0.3.md` §2.1 y §9 describen ver turnos y sus estados; **ningún documento mencionaba** las tarjetas `"Clientes Totales"` / `"Ingresos Mes"` (`En desarrollo`) ni la ausencia de correo/hora de fin en la tarjeta |
| Al pulsar el botón `"Calendario"`, cambia a una **vista mensual completa** (`"Diciembre De 2026"`, columnas `Dom` a `Sáb`, flechas de mes anterior/siguiente) mostrando `"10:00 QA Cliente Eco"` dentro de la celda del día `24` | `evidence/2026-12-24-agenda-vista-calendario.png` | **Contradice** `06-tickets-soporte-resumen.md` · `#57` (mayo 2026), donde se reportaba que solo existía vista diaria y se pedía vista mensual |
| Cuando no hay turnos confirmados próximos (tras cancelar el único turno), `"Próximas Citas"` muestra el estado vacío `"No tienes citas próximas"` / `"Comparte tu perfil público para empezar a recibir reservas."`; sin embargo, los KPI superiores **siguen mostrando `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"`** | `evidence/2026-12-24-agenda-estado-vacio.png` | **Ningún documento especificaba** el texto del estado vacío ni el comportamiento de los KPI; mantener `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` sin citas activas apunta a un posible defecto de actualización o filtrado de turnos `cancelled` |

## Notas de QA
* **Pendiente por verificar:** aislamiento de datos entre dos cuentas (RLS), consistencia con turnos reservados desde otro huso horario (`#35`) y si la agenda muestra turnos pasados o cancelados en algún filtro.
* **Hallazgo crítico para reportar como bug:** inconsistencia entre `"No tienes citas próximas"` y las tarjetas `"Citas Hoy: 1"` / `"Próxima Cita: 10:00"` tras cancelar el turno.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Consulta de agenda de turnos próximos del profesional | `.context/architecture/prd.md` · §3 Feature 2; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.1 |
| Estados del turno (`confirmed` y `cancelled`), sin aprobación previa | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §9; `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas` |
| Endpoint `GET /api/appointments` y política RLS `auth.uid() = professional_id` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `row level security`, `endpoints` |
| Consistencia horaria entre países (Argentina, México, Chile) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #35; `transcripcion-reunion-2026-05-19.md` · `00:03:28` |
| Vista `"Lista"` en `/dashboard`, campos mostrados por tarjeta, botones `"Contactar"`/`"Cancelar"` y tarjetas KPI `"En desarrollo"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-agenda-vista-lista.png` |
| Vista `"Calendario"` mensual (`"Diciembre De 2026"`) con cita renderizada en el día `24` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-agenda-vista-calendario.png` |
| Estado vacío `"No tienes citas próximas"` coexistiendo con `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` tras cancelación | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-agenda-estado-vacio.png` |
| Exclusión de turnos `cancelled` en KPIs, visualización de hora de fin/correo/estado, aislamiento RLS y prueba multi-huso horario | **Hipótesis** — aún no verificado en vivo ni definido formalmente en documentos |

## Contradicciones detectadas
* **Vista mensual (`#57`):** `06-tickets-soporte-resumen.md` (`#57`, mayo 2026) señalaba que la agenda solo tenía vista diaria y carecía de vista mensual; Producción (24/12/2026) ya incluye un selector `"Lista"` / `"Calendario"` con calendario mensual completo.
* **Agrupación de gestión de turnos:** en `transcripcion-reunion-2026-05-19.md` (`00:09:33`–`00:09:54`), Diego opinó que ver/cancelar turnos debía separarse de la configuración de disponibilidad, mientras Sol y Mariana decidieron agruparlos bajo agenda por ahora. Se mantiene agrupado bajo `SCRUM-6`.

## Preguntas abiertas
* ¿Es un defecto que las tarjetas `"Citas Hoy"` y `"Próxima Cita"` mantengan `1` y `10:00` después de cancelar la única cita próxima (o cuentan turnos `cancelled`)?
* ¿Deben mostrarse la hora de fin, el correo del cliente y el estado en cada tarjeta de `"Próximas Citas"`?
* ¿Se incorporará un estado *No se presentó* (*no-show*, pedido en `#71` y `TBD` en `03` §9)?
* ¿Cómo deben filtrarse o mostrarse los turnos cancelados y pasados en el panel?
* ¿Existe o debe existir una funcionalidad de carga manual de turnos por parte del profesional (hoy no existe botón en `/dashboard`)?
