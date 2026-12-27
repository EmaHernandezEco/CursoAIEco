# Story: Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas
**ID:** SCRUM-20
**Epic:** SCRUM-9
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere sesión profesional activa (`SCRUM-3`). |
| Negociable | Sí | Diseño de tarjetas/tabla y modal de alta manual son negociables. |
| Valiosa | Sí | Diferenciador clave frente a Calendly (entrevista 7, nutricionista). |
| Estimable | No | **Bloqueador de alcance/implementación:** en Producción el botón `"+ Nuevo Cliente"` no ejecuta ninguna acción y `04-notas-tecnicas.md` no documenta endpoint `POST` de alta manual; falta definir si la carga manual se implementará, se reactivará o se retirará del alcance. |
| Pequeña | Parcial | **Sugerencia de división:** separar en dos historias — (A) Consulta y aislamiento RLS del listado de clientes (`GET /api/clients`, hoy implementada en UI) y (B) Carga manual de clientes con validaciones y límite de 10 (`#50`, hoy inoperativa). |
| Testeable | Parcial | El listado y su aislamiento RLS son verificables; los escenarios de alta manual quedan bloqueados hasta que `"+ Nuevo Cliente"` abra un formulario y tenga endpoint operativo. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Consulta del listado de clientes propios y aislamiento RLS (Happy Path / Regla de Negocio)
**Given** que el profesional tiene sesión activa y posee clientes asociados a su cuenta (p. ej., `QA Cliente Eco`, `qa-cliente-20261223@mailinator.com`)
**When** accede a `/dashboard/clients` o consulta `GET /api/clients`
**Then** el sistema muestra únicamente los clientes asociados a su cuenta con nombre, correo electrónico, contador total y acción `"Contactar"`
**And** nunca expone clientes exclusivos de otros profesionales pese a la unicidad global de `clients.email`

### Escenario 2: Carga manual exitosa de un cliente dentro del límite del plan gratuito (Happy Path — BLOQUEADO EN UI ACTUAL)
**Given** que el profesional tiene menos de 10 clientes únicos registrados en `/dashboard/clients`
**When** pulsa `"+ Nuevo Cliente"`, completa nombre `"Martín López"` y correo `"martin.lopez@mailinator.com"`, y guarda
**Then** el sistema abre el formulario de carga manual *(hoy inoperativo en Producción: el botón no responde al clic)*, persiste el cliente asociado al profesional y lo muestra inmediatamente en `"Lista de Clientes"`

### Escenario 3: Bloqueo de carga manual al alcanzar el límite de 10 clientes únicos (Regla de Negocio — Ticket #50)
**Given** que el profesional ya alcanzó los 10 clientes únicos del plan gratuito
**When** intenta cargar manualmente un cliente nuevo cuyo correo no pertenece a sus 10 clientes actuales
**Then** el sistema bloquea el alta, no persiste el cliente y muestra el aviso del límite del plan gratuito

### Escenario 4: Validación de campos inválidos o correo duplicado en la misma cartera (Caso Borde)
**Given** que el profesional tiene abierto el formulario de alta manual de cliente
**When** intenta guardar sin nombre o con correo inválido, o ingresa un correo que ya figura en su cartera
**Then** ante campos inválidos impide el guardado mostrando el mensaje de validación *(textos exactos pendientes de definir — Hipótesis)*
**And** ante un correo ya presente en su cartera evita duplicar el registro e informa claramente la situación

### Escenario 5: Estado vacío de cartera de clientes (Caso Borde)
**Given** que un profesional recién registrado no tiene clientes asociados
**When** abre `/dashboard/clients`
**Then** el sistema muestra `0 clientes registrados` y un estado vacío comprensible sin errores de carga *(mensaje exacto pendiente de verificar en vivo — Hipótesis)*

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| En `/dashboard/clients`, la página muestra `"Mis Clientes"` (`"Gestiona tu base de datos de clientes"`), el botón `"+ Nuevo Cliente"`, la sección `"Lista de Clientes"` con contador `"1 clientes registrados"` y una tarjeta con iniciales `"QCE"`, nombre `"QA Cliente Eco"`, correo `"qa-cliente-20261223@mailinator.com"` y botón `"Contactar"`. No existen buscador, filtros ni acciones de edición o eliminación | `evidence/2026-12-24-clientes-listado-inicial.png` | Coincide con la consulta de nombre y correo de clientes (`03-especificacion-funcional-v0.3.md` §2.1); **ningún documento especificaba** el botón `"Contactar"` ni el formato exacto de tarjeta (`"1 clientes registrados"`) |
| Al hacer clic en el botón `"+ Nuevo Cliente"` (habilitado visualmente), **no ocurre ninguna acción**: no se abre modal ni formulario, no cambia la URL, no aparece ningún diálogo y no se dispara ninguna petición HTTP | `evidence/2026-12-24-clientes-clic-nuevo-cliente.png` | **Contradice** `03-especificacion-funcional-v0.3.md` §2.1/§8.1 y `06-tickets-soporte-resumen.md` · `#50`, que asumían carga manual operativa (en `04-notas-tecnicas.md` tampoco figuraba un endpoint `POST` de creación manual de clientes) |

## Notas de QA
* **Hallazgo crítico:** el botón `"+ Nuevo Cliente"` se muestra habilitado pero inerte (sin acción observable), por lo que los Escenarios 2, 3 y 4 de carga manual no pudieron ejecutarse en UI.
* **Riesgo de privacidad (RLS) pendiente:** `04-notas-tecnicas.md` indica que `clients` tiene `select` «solo autenticados» y `clients.email` es único globalmente; pendiente verificar con dos cuentas en un entorno aislado que no se filtren clientes ajenos.
* **Detalle menor de copy:** el contador muestra `"1 clientes registrados"` (plural con cantidad `1`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Necesidad de lista de clientes frente a Calendly | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 7 |
| Ver listado de clientes, cargar cliente manualmente y bloqueo de carga manual al alcanzar 10 clientes | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.1, §8.1, §8.2 (borrador histórico) |
| Tabla `clients` (`id`, `name`, `email`, `created_at`), `email` único global, RLS y `GET /api/clients` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `row level security`, `endpoints` |
| Caso real de soporte sobre carga manual bloqueada por cartel de plan gratuito | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #50 |
| Pantalla `/dashboard/clients` listando nombre, correo, iniciales, contador `"1 clientes registrados"` y botón `"Contactar"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-clientes-listado-inicial.png` |
| Botón `"+ Nuevo Cliente"` sin respuesta al clic (sin modal, navegación ni petición de red) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-clientes-clic-nuevo-cliente.png` |
| Endpoint de carga manual, validaciones del formulario, manejo de duplicados en la misma cartera y texto de estado vacío | **Hipótesis** — `04-notas-tecnicas.md` no lista endpoint de creación manual y el botón UI está inactivo |

## Contradicciones detectadas
* **Carga manual de clientes (`#50` vs. Producción actual):** `03-especificacion-funcional-v0.3.md` (§2.1, §8.1) y `06-tickets-soporte-resumen.md` (`#50`) describen carga manual de clientes; en Producción (24/12/2026) el botón `"+ Nuevo Cliente"` existe visualmente pero no ejecuta ninguna acción al presionarlo (y `04-notas-tecnicas.md` tampoco listaba un endpoint `POST` de clientes).
* **Conteo contra `appointments` vs. clientes cargados manualmente sin turno:** `04-notas-tecnicas.md` afirma que «clientes únicos de este profesional» se resuelve por join contra `appointments`, mientras `03-especificacion-funcional-v0.3.md` (§8.1) y el ticket `#50` indican que cargar un cliente manualmente también cuenta/bloquea por el límite.

## Preguntas abiertas
* ¿Por qué el botón `"+ Nuevo Cliente"` en `/dashboard/clients` no realiza ninguna acción: quedó en desarrollo (`stub`), se deshabilitó o es una regresión?
* ¿Conviene dividir `SCRUM-20` en dos historias separadas (listado + RLS por un lado, y carga manual por el otro)?
* ¿Cómo se asocia en la base de datos un cliente cargado manualmente sin turnos en `appointments`, y cómo garantiza RLS que `GET /api/clients` no exponga clientes de otros profesionales?
* ¿Un cliente cargado manualmente sin reservas cuenta inmediatamente dentro de los 10 clientes únicos del plan gratuito?
* ¿Cuál es el endpoint exacto, los campos y las validaciones esperadas de la carga manual de clientes?
* ¿Puede el profesional editar o eliminar un cliente de su listado, y eso liberaría cupo del límite de 10 clientes?
