# Reporte de Inspección de Requisitos: Listado y carga manual de clientes

**Historia:** SCRUM-20 (Epic SCRUM-9)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema — Bloqueante (Análisis 5 — `#50`) | Escenarios 2, 3 y 4 especifican carga manual de clientes (y el ticket `#50` la presupone), pero en Producción (`/dashboard/clients`, 24/12/2026) el botón `"+ Nuevo Cliente"` no ejecuta ninguna acción al hacer clic (ni modal, ni ruta, ni llamada HTTP), y `04-notas-tecnicas.md` tampoco lista ningún endpoint `POST` de clientes. | Bloquear aprobación y definir con Producto/Desarrollo si la carga manual se implementará, se reactivará o se retirará del alcance (quitando el botón inerte). |
| 2 | Granularidad / Historia compuesta (Análisis 6 — INVEST) | Combina una función operativa (consulta de listado `GET /api/clients`) con una inoperativa/indefinida (carga manual con validaciones y límite de 10). | Dividir en dos historias: `SCRUM-20A` (Listado de clientes y aislamiento RLS) y `SCRUM-20B` (Carga manual de clientes y tope del plan gratuito). |
| 3 | Seguridad / Privacidad RLS sin verificar (Análisis 4 y 6) | `system-design.md` §3 y §6 advierten que `clients.email` es único globalmente y que `clients` tiene `select` «solo autenticados»; aún no está verificado en vivo que `GET /api/clients` no filtre clientes de otros profesionales. | Exigir verificación multi-cuenta (RLS) en Fase 6 API/DB antes de aprobar la historia. |
| 4 | Contradicción interna de modelo de datos y casos borde (Análisis 2 y 3) | `04-notas-tecnicas.md` calcula clientes únicos por join contra `appointments`, pero si un cliente se carga manualmente sin turno no está definido cómo se asocia al profesional ni cómo impacta en el tope de 10 (`#50`). Tampoco se definen edición/eliminación ni manejo de error `500`, y el contador muestra `"1 clientes registrados"` (concordancia singular/plural). | Definir relación `professional ↔ client` para altas manuales, corregir singular/plural (`"1 cliente registrado"`) y añadir escenario de estado vacío y error `500` (hipótesis). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas

## Criterios de Aceptación (Gherkin corregido — se recomienda dividir en 2 historias)

### Escenario 1: Consulta del listado de clientes propios con aislamiento RLS
**Given** que el profesional autenticado posee clientes asociados a su cuenta
**When** accede a `/dashboard/clients` o llama a `GET /api/clients`
**Then** visualiza únicamente sus clientes propios (nombre, correo, acción `"Contactar"` y contador con concordancia singular/plural) sin exponer clientes de otros profesionales

### Escenario 2: Estado vacío y error de carga
**Given** que el profesional no tiene clientes asociados o `GET /api/clients` falla con HTTP `500`
**Then** muestra un estado vacío comprensible (`0 clientes registrados`) o un mensaje de error con reintento (hipótesis)

### Escenario 3: Carga manual de cliente y límite de 10 (BLOQUEADO POR DEFINICIÓN/IMPLEMENTACIÓN — `#50`)
**Given** que Producto confirma mantener el alta manual y se habilita el formulario/endpoint detrás de `"+ Nuevo Cliente"`
**When** el profesional intenta dar de alta un cliente nuevo con menos de 10 clientes (o al alcanzar 10)
**Then** valida nombre/correo, evita duplicados en la misma cartera, persiste el cliente si tiene cupo y bloquea mostrando el aviso del plan gratuito si alcanzó los 10 clientes únicos
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — botón `"+ Nuevo Cliente"` completamente inerte en Producción, contradicción sobre cómo se asocian altas manuales sin turno y riesgo de aislamiento RLS por `clients.email` global.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/stories/STORY-SCRUM-20-listado-y-carga-manual-de-clientes/story.md` |
| Alcance del límite de 10 clientes únicos y riesgos de privacidad | `.context/architecture/prd.md` · §3 Feature 5; `.context/architecture/system-design.md` · §3, §6 |
| Listado en `/dashboard/clients` (`"1 clientes registrados"`, `"Contactar"`) y botón `"+ Nuevo Cliente"` sin acción al clic | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/stories/STORY-SCRUM-20-listado-y-carga-manual-de-clientes/evidence/2026-12-24-clientes-clic-nuevo-cliente.png` |
| División en dos historias, concordancia singular/plural y manejo de error `500` | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Alta manual (`#50` vs. Producción):** la historia y `#50` asumen carga manual activa, pero `"+ Nuevo Cliente"` no responde en Producción y `04-notas-tecnicas.md` no lista endpoint `POST` de clientes.
* **Asociación de clientes sin turno:** join contra `appointments` (`04-notas-tecnicas.md`) vs. conteo inmediato de clientes cargados manualmente (`#50`, v0.3 §8.1).

## Preguntas abiertas
* ¿Se implementará/reparará el botón `"+ Nuevo Cliente"` o se retirará la carga manual de clientes del alcance?
* ¿Se aprueba dividir `SCRUM-20` en listado/RLS por un lado y alta manual por el otro?
* ¿Cómo garantiza RLS que `GET /api/clients` no filtre clientes de otros profesionales dado `clients.email` global?
