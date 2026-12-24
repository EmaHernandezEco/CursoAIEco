# Story: Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas
**ID:** SCRUM-20
**Epic:** SCRUM-9
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero ver el listado de mis clientes y cargar un cliente manualmente desde el panel, para llevar el registro de mi cartera sin depender de herramientas externas.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere sesión profesional activa (`SCRUM-3`). |
| Negociable | Sí | Diseño de tabla/tarjetas y modal de alta manual son negociables. |
| Valiosa | Sí | Diferenciador clave frente a Calendly (entrevista 7, nutricionista). |
| Estimable | Parcial | No está documentado el endpoint `POST` de carga manual ni sus validaciones, y el modelo global `clients.email` genera riesgo de aislamiento en RLS. |
| Pequeña | Parcial | Combina consulta de listado (`GET /api/clients`) y alta manual; conviene dividirlas si el alta manual suma validaciones o historial de turnos. |
| Testeable | Sí | Verificable por aislamiento de clientes propios, alta manual con y sin límite alcanzado (`#50`) y validación de correo. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Consulta del listado de clientes propios desde el panel (Happy Path)
**Given** que el profesional tiene sesión activa y cuenta con clientes que reservaron o fueron cargados en su cuenta
**When** accede a la sección de clientes del panel (`GET /api/clients`)
**Then** el sistema muestra únicamente los clientes asociados a su cuenta (nombre y correo electrónico) y no expone clientes exclusivos de otros profesionales

### Escenario 2: Carga manual exitosa de un cliente dentro del límite del plan gratuito (Happy Path)
**Given** que el profesional tiene menos de 10 clientes únicos registrados
**When** completa el formulario de alta manual con nombre `"Martín López"` y correo `"martin.lopez@mailinator.com"` y guarda
**Then** el sistema registra el cliente y lo muestra en el listado del profesional

### Escenario 3: Bloqueo de carga manual al alcanzar el límite de 10 clientes únicos (Regla de Negocio — Ticket #50)
**Given** que el profesional ya alcanzó los 10 clientes únicos del plan gratuito
**When** intenta cargar manualmente un cliente nuevo cuyo correo no está entre sus 10 clientes actuales
**Then** el sistema bloquea la operación, no guarda el cliente y muestra el aviso correspondiente al límite del plan gratuito

### Escenario 4: Validación de datos faltantes o cliente ya existente al cargar manualmente (Caso Borde)
**Given** que el profesional abre el formulario de carga manual de cliente
**When** intenta guardar sin nombre o con un correo inválido, o intenta cargar un correo que ya pertenece a su propia cartera
**Then** ante campos inválidos impide guardar mostrando el error de validación
**And** ante un correo ya presente en su cartera evita duplicar el cliente y comunica claramente la situación

## Notas de QA
* **Riesgo de privacidad (RLS):** `04-notas-tecnicas.md` indica que `clients` tiene `select` «solo autenticados» y `clients.email` es único globalmente; verificar con dos profesionales de prueba que `GET /api/clients` no filtre clientes de otros profesionales.
* **Relación con conteo del límite:** si un cliente se carga manualmente sin tener aún turnos en `appointments`, confirmar cómo impacta en el conteo de clientes únicos (las notas técnicas decían que el conteo se hacía por join contra `appointments`, pero el ticket `#50` demuestra que la carga manual dispara el límite).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Necesidad de lista de clientes frente a Calendly | `.context/Confluence-corporativo/02-notas-entrevistas.md` · Entrevista 7 |
| Ver listado de clientes, cargar cliente manualmente y bloqueo de carga manual al alcanzar 10 clientes | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §2.1, §8.1, §8.2 (borrador histórico) |
| Tabla `clients` (`id`, `name`, `email`, `created_at`), `email` único global, RLS y `GET /api/clients` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `row level security`, `endpoints` |
| Caso real de soporte sobre carga manual bloqueada por cartel de plan gratuito | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #50 |
| Endpoint de carga manual, validaciones del formulario y comportamiento al ingresar un correo duplicado en la misma cartera | **Hipótesis** — `04-notas-tecnicas.md` no lista endpoint de creación manual de clientes ni reglas de duplicado |

## Contradicciones detectadas
* **Conteo contra `appointments` vs. clientes cargados manualmente sin turno:** `04-notas-tecnicas.md` afirma que «clientes únicos de este profesional» se resuelve por join contra `appointments`, mientras `03-especificacion-funcional-v0.3.md` (§8.1) y el ticket `#50` indican que cargar un cliente manualmente también cuenta/bloquea por el límite. Queda pendiente verificar en la aplicación cómo se asocia un cliente cargado manualmente sin turno.

## Preguntas abiertas
* ¿Cómo se asocia en la base de datos un cliente cargado manualmente sin turnos en `appointments`, y cómo garantiza RLS que `GET /api/clients` no exponga clientes de otros profesionales?
* ¿Un cliente cargado manualmente sin reservas cuenta inmediatamente dentro de los 10 clientes únicos del plan gratuito?
* ¿Cuál es el endpoint exacto, los campos y las validaciones de la carga manual de clientes?
* ¿Puede el profesional editar o eliminar un cliente de su listado, y eso liberaría cupo del límite de 10 clientes?
