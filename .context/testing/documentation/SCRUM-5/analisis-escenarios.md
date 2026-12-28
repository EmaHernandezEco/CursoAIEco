# Análisis de Escenarios: Visualización y copia de URL pública en el panel (`SCRUM-5`)

**Historia:** `SCRUM-5` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | E2E | Visualización del bloque `"Tu enlace público de reservas"` en `/dashboard` con URL completa, `slug`, `"Abrir perfil"` y `"Copiar enlace"` | `story.md` · Escenario 1 *(verificado 23/12 en exploración; presente durante toda la sesión UI)* | Ejecutado, PASS |
| 2 | Funcional | Copia rápida al portapapeles con `"Copiar enlace"` mostrando estado `"Copiado"` y `"Enlace copiado al portapapeles."` | `story.md` · Escenario 2 *(verificado 23/12)* | No ejecutado *(en sesión 26/12)* |
| 3 | Resiliencia UI | Degradación controlada ante permiso de portapapeles denegado (`NotAllowedError`): sin excepción no capturada y mensaje `"No se pudo copiar. Selecciona el enlace manualmente."` | Sesión UI (`Esc. 5`) / `inspeccion-SCRUM-5.md` | Ejecutado, PASS |
| 4 | E2E | Apertura de la URL pública copiada en un contexto aislado sin sesión carga el portal del profesional sin pedir contraseña | `story.md` · Escenario 3 *(confirmado transversalmente en sesión UI 2)* | Ejecutado, PASS |
| 5 | Regla de negocio | Coherencia exacta entre el `slug` asignado en base de datos, el mostrado en `/dashboard` y la URL copiada | `story.md` · Escenario 4 | Ejecutado, PASS |
| 6 | Caso borde | Estado de fallback `"Perfil público no disponible"` cuando un profesional autenticado no tiene `slug` asignado | `inspeccion-SCRUM-5.md` · Escenario 4 | Nunca se probó *(con usuario autenticado real sin slug)* |

## Huecos de Cobertura

* **Copia real al portapapeles en dispositivos móviles (iOS Safari / Android Chrome):** no ejecutada (solo escritorio Chromium).
* **Cuenta autenticada sin `slug` asignado (`inspeccion-SCRUM-5.md` · Escenario 4):** el estado `"Perfil público no disponible"` solo se observó en un contexto sin sesión (`SCRUM-31`), no con una cuenta autenticada corrupta.
* **Definiciones de producto abiertas:** permanencia del sufijo aleatorio (`-147`) y de las etiquetas `"Profesional verificado"` / `"Atención Online / Presencial"` en el perfil público.

## Descartados

* Ninguno *(los casos de `SCRUM-5` son pocos y de alto valor de adopción).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | Escenarios 1, 3–5 (visibilidad del bloque, fallback `NotAllowedError`, apertura sin sesión y coherencia de `slug`) | — | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-5` | Escenario 2 (copia positiva al portapapeles) | — | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-5-visualizacion-y-copia-url-publica-panel/story.md` |
| `SCRUM-5` | Escenario 6 (profesional autenticado sin `slug`) | — | `.context/testing/inspections/inspeccion-SCRUM-5.md` |

## Sin cobertura

* **Dispositivos móviles reales (iOS/Android) y dominio propio `cita.ai`:** pendientes de matriz de compatibilidad y apuntamiento de DNS (`environments.md`).
