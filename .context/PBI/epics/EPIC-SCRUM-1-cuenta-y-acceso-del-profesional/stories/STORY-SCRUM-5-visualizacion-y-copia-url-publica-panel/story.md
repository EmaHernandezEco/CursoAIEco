# Story: Como profesional independiente, quiero ver y copiar mi URL pública de reservas desde el panel, para compartirla con mis clientes en menos de 5 minutos sin pedir ayuda a soporte
**ID:** SCRUM-5
**Epic:** SCRUM-1
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero ver y copiar mi URL pública de reservas desde el panel, para compartirla con mis clientes en menos de 5 minutos sin pedir ayuda a soporte.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende únicamente de que el profesional tenga un `slug` asignado al registrarse (`SCRUM-2`). |
| Negociable | Sí | La ubicación exacta y diseño visual del bloque/botón en el panel son negociables con diseño. |
| Valiosa | Sí | Resuelve la consulta #1 de profesionales nuevos (6 tickets) y la brecha más urgente priorizada en la reunión del 19/05/2026. |
| Estimable | Parcial | Falta definir diseño/ubicación exacta en el panel y si el profesional puede o no editar su `slug`. |
| Pequeña | Sí | Es un componente puntual de visualización y copiado en el panel autenticado. |
| Testeable | Sí | Se verifica comprobando visibilidad de la URL, acción de copiado y apertura pública sin sesión. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Visualización de la URL pública completa en el panel (Happy Path)
**Given** que un profesional con `slug` `"carlos-rojas"` ha iniciado sesión en el panel
**When** accede a la vista principal del panel autenticado
**Then** el sistema muestra en un lugar visible su URL pública completa (`https://cita-ai.vercel.app/carlos-rojas`, o el dominio productivo vigente)

### Escenario 2: Copia rápida al portapapeles desde el panel (Happy Path)
**Given** que el profesional visualiza su URL pública en el panel
**When** presiona la acción de copiar enlace
**Then** el sistema copia exactamente la URL pública completa al portapapeles
**And** muestra una confirmación visual breve de que el enlace fue copiado

### Escenario 3: Coherencia del enlace mostrado con la página pública sin sesión (Regla de Negocio)
**Given** que el profesional copió la URL mostrada en su panel
**When** se abre esa URL en una ventana de incógnito (sin sesión activa)
**Then** la página carga directamente el portal público de reservas correspondiente a ese profesional sin solicitar contraseña

### Escenario 4: Profesional con `slug` con sufijo numérico por colisión (Caso Borde)
**Given** que una profesional fue registrada con sufijo numérico `"ana-perez-2"` por colisión de nombre
**When** visualiza y copia su URL pública desde el panel
**Then** el sistema muestra y copia `https://cita-ai.vercel.app/ana-perez-2` (y no `"ana-perez"`)

## Notas de QA
* **Estado histórico de brecha:** confirmada como pendiente de UI en `04-notas-tecnicas.md` (30/10/2025) y aún ausente según `06-tickets-soporte-resumen.md` (#38, #44) y `transcripcion-reunion-2026-05-19.md` (19/05/2026). Es candidata prioritaria para verificar con la skill `documentar-historia`.
* **Probar en móvil y escritorio:** verificar que la acción de copiado funcione en navegadores móviles donde el profesional suele pegar el enlace en WhatsApp o Instagram.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Promesa de puesta en marcha en < 5 minutos y distribución en bio de Instagram, WhatsApp o web | `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/architecture/prd.md` · §3 Feature 1 |
| Brecha prioritaria («ponelo arriba de todo») ante 6 consultas de soporte por enlace no visible | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:01:17`–`00:02:20`; `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #38, #44 |
| `slug` generado al registrarse pero no mostrado en el dashboard (pendiente de UI) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `la url publica` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` mientras `cita.ai` no esté apuntado | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion` |
| Ubicación exacta en la vista principal, botón de copiado al portapapeles y confirmación visual breve | **Hipótesis** — `prd.md` §3 menciona «mostrarlo y facilitar su copia», pero ningún documento especifica el diseño UI ni el feedback exacto |

## Contradicciones detectadas
* **Dominio mostrado en soporte vs. dominio real:** en `transcripcion-reunion-2026-05-19.md` (`00:01:26`), Sol menciona responder `"cita punto ai barra tu nombre"`, mientras que `nota-ambientes-y-accesos.md` (21/05/2026) aclara que `cita.ai` no está apuntado y los usuarios usan `https://cita-ai.vercel.app/<slug>`. Se toma la URL efectiva vigente hasta que se apunte `cita.ai`.

## Preguntas abiertas
* ¿Ya se implementó la visualización de la URL pública en el panel desde mayo de 2026 o sigue faltando?
* ¿En qué ubicación exacta del panel debe mostrarse la URL pública y cuál es el feedback esperado al copiarla (toast, cambio de texto en botón)?
* ¿Podrá el profesional editar o personalizar su `slug` desde configuración o será siempre inmutable tras el registro?
* ¿Cuándo se apuntará el dominio `cita.ai` para que el enlace mostrado en el panel use el dominio propio?
