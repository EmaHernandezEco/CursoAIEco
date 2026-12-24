# Reporte de Inspección de Requisitos: Visualización y copia de URL pública en el panel

**Historia:** SCRUM-5 (Epic SCRUM-1)
**Fecha:** 23/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema / v0.3 (Análisis 5) | `03-especificacion-funcional-v0.3.md` §3.4 especifica sufijos incrementales (`-2`, `-3`) solo cuando hay colisión; en Producción (`23/12/2026`) un nombre único (`QA Curso Eco 2026`) recibió el sufijo `-147` (`qa-curso-eco-2026-147`). | Confirmar con Producto/Desarrollo si el sufijo aleatorio permanente es la regla vigente o un comportamiento a corregir antes de fijar el criterio de `slug`. |
| 2 | Observado sin documento (Análisis 5 — Riesgo de negocio) | Al abrir el enlace público, el perfil muestra la etiqueta `"Profesional verificado"` y `"Atención Online / Presencial"` para cualquier cuenta descartable recién creada, sin ningún respaldo documental ni proceso real de verificación. | No aceptar `"Profesional verificado"` como requisito tácito; consultar a Producto si debe eliminarse o condicionarse a una verificación real. |
| 3 | Ambigüedad (Análisis 1) | `"en un lugar visible"`, `"confirmación visual breve"` y `"en menos de 5 minutos"` carecen de criterio verificable (ubicación concreta en `/dashboard`, duración del estado `"Copiado"`). | Especificar que el bloque `"Tu enlace público de reservas"` aparece en la vista principal de `/dashboard` sobre el pliegue inicial y definir el feedback textual exacto (ej. `"Copiado"` + `"Enlace copiado al portapapeles."`). |
| 4 | Caso Borde faltante (Análisis 2) | No se cubren: (a) fallo/denegación del permiso de portapapeles (`navigator.clipboard`) en navegadores móviles o sin HTTPS, (b) cuenta sin `slug` asignado (la app ya muestra un fallback `"Perfil público no disponible / No pudimos encontrar tu slug..."` que no estaba especificado), y (c) compatibilidad móvil. | Agregar escenarios de fallback cuando falla el copiado automático (selección manual del input) y estado de error cuando el `slug` no existe. |
| 5 | Desactualización frente al PRD (Análisis 4) | `prd.md` §3 Feature 1 sigue registrando la visibilidad del enlace como brecha no confirmada; lo observado en Producción confirma que el componente ya fue construido (`Implementada`). | Actualizar la referencia de estado en la próxima revisión del PRD sin eliminar el registro histórico. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero ver, abrir y copiar mi URL pública de reservas desde el panel principal, para compartirla con mis clientes sin pedir ayuda a soporte

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Visualización de la URL pública en `/dashboard`
**Given** que el profesional tiene sesión activa y un `slug` asignado
**When** accede a `/dashboard`
**Then** el sistema muestra en la parte superior del panel el bloque `"Tu enlace público de reservas"` con la URL completa (`https://cita-ai.vercel.app/<slug>`, o dominio productivo vigente), el `slug` visible, un acceso `"Abrir perfil"` y el botón `"Copiar enlace"`

### Escenario 2: Copia al portapapeles y fallback ante permiso denegado
**Given** que el profesional visualiza su URL pública en `/dashboard`
**When** presiona `"Copiar enlace"`
**Then** copia exactamente la URL pública al portapapeles, cambia el botón a `"Copiado"` y muestra `"Enlace copiado al portapapeles."`
**And** si el navegador no permite acceso al portapapeles, el campo de texto permite seleccionar y copiar la URL manualmente mostrando un aviso al usuario

### Escenario 3: Apertura del enlace público sin sesión
**Given** que el profesional copió o abrió la URL mostrada en `/dashboard`
**When** un visitante sin sesión accede a esa URL
**Then** la página carga el portal público de reservas del profesional sin solicitar inicio de sesión

### Escenario 4: Cuenta sin `slug` asignado (Caso Borde)
**Given** que por una inconsistencia de datos el profesional autenticado no posee `slug`
**When** accede a `/dashboard`
**Then** el sistema muestra un aviso claro (`"Perfil público no disponible"`) indicando contactar a soporte y no ofrece un enlace roto
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — funcionalidad principal operativa en Producción, pero con divergencia en formato de `slug` (`-147`) y textos no acordados en el perfil público (`"Profesional verificado"`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados e historial INVEST | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-5-visualizacion-y-copia-url-publica-panel/story.md` |
| Visibilidad del enlace y promesa de puesta en marcha en < 5 min | `.context/architecture/prd.md` · §3 Feature 1, §4 Alta y publicación |
| Bloque `"Tu enlace público de reservas"`, `slug` `qa-curso-eco-2026-147`, `"Abrir perfil"` y `"Copiar enlace"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-5-visualizacion-y-copia-url-publica-panel/evidence/2026-12-23-dashboard-url-publica.png` |
| Feedback `"Copiado"` y `"Enlace copiado al portapapeles."` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-5-visualizacion-y-copia-url-publica-panel/evidence/2026-12-23-url-publica-copiada.png` |
| Perfil público sin sesión mostrando `"Profesional verificado"` y `"Atención Online / Presencial"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-5-visualizacion-y-copia-url-publica-panel/evidence/2026-12-23-perfil-publico-sin-sesion.png` |
| Fallback ante fallo de `navigator.clipboard` y duración exacta del estado `"Copiado"` | **Hipótesis** — propuesta de corrección QA sin documento que lo respalde |

## Contradicciones detectadas
* **Sufijo del `slug`:** `03-especificacion-funcional-v0.3.md` §3.4 define sufijos incrementales (`-2`, `-3`) solo en colisión; Producción generó `-147` para un nombre único.
* **Estado de implementación frente a documentos de mayo 2026:** `04-notas-tecnicas.md`, `#38/#44` y `transcripcion-reunion-2026-05-19.md` indicaban que el enlace no se mostraba; Producción el 23/12/2026 sí lo muestra y permite copiarlo.

## Preguntas abiertas
* ¿Debe mantenerse el sufijo numérico aleatorio en todos los `slug` (`-147`) o volver a `<nombre-apellido>` limpio con sufijo solo en colisiones?
* ¿Debe retirarse o condicionarse la leyenda `"Profesional verificado"` y `"Atención Online / Presencial"` en el perfil público?
* ¿Cuál es el comportamiento esperado si el navegador deniega el acceso al portapapeles al pulsar `"Copiar enlace"`?
