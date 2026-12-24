# Story: Como profesional independiente, quiero ver y copiar mi URL pública de reservas desde el panel, para compartirla con mis clientes en menos de 5 minutos sin pedir ayuda a soporte
**ID:** SCRUM-5
**Epic:** SCRUM-1
**Implementación:** Implementada
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 23/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero ver y copiar mi URL pública de reservas desde el panel, para compartirla con mis clientes en menos de 5 minutos sin pedir ayuda a soporte.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende únicamente de que el profesional tenga un `slug` asignado al registrarse (`SCRUM-2`). |
| Negociable | Sí | La ubicación exacta y diseño visual del bloque en `/dashboard` son negociables con diseño. |
| Valiosa | Sí | Resuelve la consulta #1 de profesionales nuevos (6 tickets) y la brecha priorizada «arriba de todo» el 19/05/2026. |
| Estimable | Sí | El componente ya se observó construido en `/dashboard`; solo restan definiciones de negocio sobre formato del `slug` y dominio `cita.ai`. |
| Pequeña | Sí | Componente puntual de visualización, apertura y copiado en `/dashboard`. |
| Testeable | Sí | Verificada en navegador automatizado (visibilidad, copia al portapapeles con confirmación visual y apertura sin sesión). |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Visualización de la URL pública completa en el panel (Happy Path)
**Given** que un profesional ha iniciado sesión en `/dashboard`
**When** accede a la vista principal del panel autenticado
**Then** el sistema muestra en un lugar visible el bloque `"Tu enlace público de reservas"` con su URL pública completa (`https://cita-ai.vercel.app/<slug>`, o el dominio productivo vigente) y su `slug` asignado

### Escenario 2: Copia rápida al portapapeles desde el panel (Happy Path)
**Given** que el profesional visualiza su URL pública en `/dashboard`
**When** presiona el botón `"Copiar enlace"`
**Then** el sistema copia la URL pública completa al portapapeles
**And** muestra confirmación visual clara (en la app actual cambia el botón a `"Copiado"` y muestra `"Enlace copiado al portapapeles."`)

### Escenario 3: Coherencia del enlace mostrado con la página pública sin sesión (Regla de Negocio)
**Given** que el profesional obtuvo la URL mostrada en `/dashboard`
**When** se abre esa URL en un navegador/contexto aislado sin sesión activa
**Then** la página carga directamente el portal público de reservas del profesional sin solicitar contraseña

### Escenario 4: Coherencia del `slug` mostrado frente a colisiones o sufijos automáticos (Caso Borde)
**Given** que el profesional tiene un `slug` con sufijo numérico asignado por la plataforma
**When** visualiza y copia su URL pública desde el panel
**Then** la URL mostrada y copiada coincide exactamente con el `slug` activo del profesional en la plataforma

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| En `/dashboard` se muestra de forma destacada el bloque `"Tu enlace público de reservas"` con texto `"Compártelo con tus clientes para que puedan consultar horarios y reservar."`, campo `URL pública de reservas` (`https://cita-ai.vercel.app/qa-curso-eco-2026-147`), etiqueta `"Slug: qa-curso-eco-2026-147"`, enlace `"Abrir perfil"` y botón `"Copiar enlace"` | `evidence/2026-12-23-dashboard-url-publica.png` | `04-notas-tecnicas.md`, `06-tickets-soporte-resumen.md` (#38, #44) y `transcripcion-reunion-2026-05-19.md` decían que el enlace **no se mostraba** en el panel (brecha construida con posterioridad a mayo de 2026); el sufijo numérico `-147` en un nombre único difiere de `03-especificacion-funcional-v0.3.md` §3.4 (sufijos `-2`, `-3` solo ante colisión); **nada en la documentación menciona** el botón `"Abrir perfil"` ni la visualización explícita de `"Slug: ..."` |
| Al hacer clic en `"Copiar enlace"`, el botón cambia su texto a `"Copiado"` y aparece el mensaje `"Enlace copiado al portapapeles."` | `evidence/2026-12-23-url-publica-copiada.png` | `prd.md` §3 Feature 1 mencionaba facilitar la copia como brecha prioritaria sin especificar feedback literal; **ningún documento especificaba** estos textos exactos |
| Al abrir `https://cita-ai.vercel.app/qa-curso-eco-2026-147` en un contexto aislado sin sesión, carga directamente el perfil público `"QA Curso Eco 2026"` con sus horarios disponibles sin pedir contraseña; muestra además `"Profesional verificado"`, `"Atención Online / Presencial"` y un botón `"Compartir perfil"` | `evidence/2026-12-23-perfil-publico-sin-sesion.png` | `01-minuta-kickoff.md` y `nota-ambientes-y-accesos.md` respaldan el acceso público sin sesión en `cita-ai.vercel.app/<slug>`; **nada en la documentación menciona** las etiquetas `"Profesional verificado"`, `"Atención Online / Presencial"` ni el botón `"Compartir perfil"` |

## Notas de QA
* **Brecha histórica resuelta en la app:** a diferencia de lo registrado en mayo de 2026 (`#38`, `#44`), hoy `/dashboard` sí muestra y permite copiar el enlace público; queda pendiente validar la copia en dispositivos móviles reales (iOS/Android) y acordar si el sufijo aleatorio (`-147`) es el comportamiento deseado.
* **Hallazgo de UI en perfil público:** la página pública muestra `"Profesional verificado"` incluso para una cuenta descartable recién creada sin validación de identidad; confirmar con Producto si ese texto es intencional.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Promesa de puesta en marcha en < 5 minutos y distribución en bio de Instagram, WhatsApp o web | `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/architecture/prd.md` · §3 Feature 1 |
| Brecha histórica prioritaria (6 consultas de soporte por enlace no visible en el panel) | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:01:17`–`00:02:20`; `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #38, #44 |
| Deuda previa de UI en dashboard (octubre 2025) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `la url publica` |
| Regla histórica de generación de `slug` con sufijo incremental `-2`, `-3` solo por colisión | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.4 |
| Bloque `"Tu enlace público de reservas"` con URL completa, `slug` con sufijo `-147`, `"Abrir perfil"` y `"Copiar enlace"` en `/dashboard` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-dashboard-url-publica.png` |
| Feedback `"Copiado"` y `"Enlace copiado al portapapeles."` al presionar `"Copiar enlace"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-url-publica-copiada.png` |
| Carga pública sin sesión en `https://cita-ai.vercel.app/qa-curso-eco-2026-147` con `"Profesional verificado"` y `"Compartir perfil"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-perfil-publico-sin-sesion.png` |
| Posibilidad de editar el `slug` manualmente | **Hipótesis** — ningún documento ni pantalla observada lo habilita |

## Contradicciones detectadas
* **Presencia de la URL pública en el panel:** `04-notas-tecnicas.md` (30/10/2025), `06-tickets-soporte-resumen.md` (#38, #44) y `transcripcion-reunion-2026-05-19.md` (19/05/2026) afirmaban que la URL pública no se mostraba en el panel; en Producción el 23/12/2026 el bloque ya está implementado y funcional.
* **Formato del `slug` autogenerado:** `03-especificacion-funcional-v0.3.md` §3.4 indica que el sufijo numérico (`-2`, `-3`) solo se agrega ante colisiones; en Producción un nombre único (`QA Curso Eco 2026`) recibió el sufijo `-147` (`qa-curso-eco-2026-147`). No se decide cuál regla es la acordada; queda en Preguntas abiertas.
* **Dominio mostrado en soporte vs. dominio real:** en la transcripción Sol hablaba de `cita.ai/<nombre>`, mientras Producción y `nota-ambientes-y-accesos.md` usan `https://cita-ai.vercel.app/<slug>`.

## Preguntas abiertas
* ¿Es intencional agregar siempre un sufijo numérico aleatorio al `slug` (p. ej. `-147`) en lugar de generar `<nombre-apellido>` limpio y agregar `-2`, `-3` solo en colisiones?
* ¿Debe mostrarse la etiqueta `"Profesional verificado"` y `"Atención Online / Presencial"` de forma fija en el perfil público de cualquier cuenta recién registrada?
* ¿Podrá el profesional editar o personalizar su `slug` desde configuración o seguirá siendo inmutable tras el registro?
* ¿Cuándo se apuntará el dominio `cita.ai` para que el enlace mostrado en `/dashboard` use el dominio propio?
