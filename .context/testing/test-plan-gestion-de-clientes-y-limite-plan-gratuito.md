# Plan de Pruebas: Gestión de clientes y límite del plan gratuito

**Epic:** SCRUM-9 (`SCRUM-20`, `SCRUM-21`, `SCRUM-22`, `SCRUM-23`)
**Fecha:** 24/12/2026

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Fuga de datos personales (PII) entre profesionales en `clients`:** `04-notas-tecnicas.md` advierte que `clients.email` es único global y la política RLS de `clients` permite `select` a «solo autenticados» sin aclarar el filtro por profesional (`SCRUM-20`, `system-design.md` §6). | 3 | 5 | 15 (Alto) | Pruebas de integración de seguridad multi-tenant con dos profesionales distintos contra `GET /api/clients` y auditoría de políticas RLS en Supabase aislado. |
| R2 | **Conteo incorrecto del límite de 10 clientes únicos (pérdida de monetización o bloqueos falsos):** existen vacíos sobre clientes cargados manualmente sin turno (`#50`), clientes cuyo único turno fue cancelado, mayúsculas/espacios en el correo y condición de carrera entre los clientes `#10` y `#11` (`SCRUM-20`, `SCRUM-21`). | 4 | 4 | 16 (Alto) | Pruebas unitarias y de integración de valores límite (9 → 10 → 11), normalización de correos, turnos cancelados, carga manual y concurrencia en el cliente `#10`. |
| R3 | **Pérdida de reservas y confusión por UX/mensajes no resueltos (`#46`, `#61`):** el cliente `#11` no entiende por qué fue bloqueado, el profesional duda si sus clientes actuales pueden seguir reservando y el botón del banner tiene 3 nombres en conflicto (`SCRUM-22`, `SCRUM-23`). | 4 | 4 | 16 (Alto) | Pruebas E2E de experiencia del cliente `#11` y del profesional en el tope (escritorio y móvil), previa ratificación de textos con Producto (`inspeccion-SCRUM-23.md`). |
| R4 | **Imposibilidad de verificar el límite en Producción sin contaminar datos reales y degradación sin índice:** probar el límite requiere 10–11 clientes por escenario (irreversible en Producción), y `04-notas-tecnicas.md` advierte que el `COUNT` con join contra `appointments` carece de índice. | 4 | 3 | 12 (Alto) | Exigir entorno aislado con seed de 9 y 10 clientes antes de ejecutar pruebas de límite y validar plan de consulta/rendimiento en PostgreSQL. |
| R5 | **Inconsistencia en el disparo del correo celebratorio y la medición de interés (> 15 %):** contradicción entre disparo en el cliente `#10` vs. `#11` (`#61`), fallo de entrega de correos observado el 23/12/2026 y ausencia de especificación sobre dónde se audita el clic del botón (`SCRUM-23`). | 4 | 3 | 12 (Alto) | Pruebas de integración verificando evento exacto de disparo, no reenvío repetido e idempotencia del registro de interés por cuenta. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados**; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Lógica de `src/lib/business/freemium.ts` (`FREE_PLAN_CLIENT_LIMIT = 10`): conteo de clientes únicos por correo, normalización de mayúsculas/espacios, continuidad de clientes existentes y bloqueo exacto del cliente `#11` (`LIMIT_REACHED`).
  * Regla acordada sobre si clientes con solo turnos `cancelled` o cargados manualmente sin turno ocupan cupo.
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest** contra Supabase aislado — hipótesis)*:
  * `GET /api/clients` y alta manual de clientes: aislamiento RLS entre profesionales A y B, rechazo duplicado y bloqueo `403 LIMIT_REACHED` al superar 10 clientes (`SCRUM-20`, `SCRUM-21`).
  * `POST /api/public/appointments` con profesional en 9, 10 (cliente existente vs. cliente `#11` nuevo) y verificación de que un intento bloqueado no inserte turno ni ocupe el horario (`SCRUM-21`, `SCRUM-22`).
  * Disparo único del correo celebratorio y persistencia idempotente del clic en el botón de interés en el Plan Pro (`SCRUM-23`).
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Profesional con `< 10` clientes: listado en `/dashboard/clients`, carga manual exitosa y ausencia de banner (`SCRUM-20`, `SCRUM-23`).
  * Profesional en 10 clientes: cliente existente reserva sin problemas; cliente `#11` ve mensaje claro sin códigos `403`/`LIMIT_REACHED` (comprobando si usa `alert` nativo o componente visual) y el slot sigue libre; cliente existente que corrige un typo de correo logra reservar (`SCRUM-22`).
  * Profesional en 10 clientes ve el banner permanente en `/dashboard`, presiona el botón de interés y recibe confirmación clara (`SCRUM-23`).

## 3. Pruebas No Funcionales
* **Seguridad y privacidad (PII)**:
  * Auditoría crítica de RLS en `clients` para asegurar que ningún profesional autenticado pueda listar o sobrescribir clientes que solo pertenecen a otro profesional.
  * Confirmar que `POST /api/public/appointments` no filtre en su respuesta `403 LIMIT_REACHED` la lista ni el conteo interno de correos de otros clientes.
* **Performance**:
  * Evaluar el tiempo de consulta del conteo de clientes únicos en cada reserva (sin índice documentado en `04-notas-tecnicas.md`) en entorno aislado con volumen sintético (hipótesis).

## 4. Necesidades de Entorno y Datos
> **Bloqueante estructural:** según `environments.md` y `test-data-strategy.md`, hoy solo existe **Producción** sin restauración ni seed. Probar `SCRUM-20`..`SCRUM-23` exige crear **10–11 clientes por cada cuenta de prueba** y verificar tablas/RLS, lo cual está explícitamente desaconsejado en Producción (y excluido por la política de no carga masiva).

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado (UAT / Supabase separado) con reset tras pruebas de límite | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Seed sintético con 3 cuentas profesionales: 0 clientes, 9 clientes (borde) y 10 clientes (límite alcanzado) | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §2 y §3 (sin seed ni usuarios fijos) |
| Dos cuentas profesionales aisladas para probar privacidad/RLS de `GET /api/clients` | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §2 y §4 |
| Buzón interceptado/sandbox para validar envío único del correo celebratorio sin afectar entregas reales | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §5; fallo de entrega observado en Producción (`SCRUM-17`) |
| Acceso de solo lectura a base de prueba para verificar tabla de clientes y registro de clics de interés | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 y Preguntas abiertas |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-9` y criterios de `SCRUM-20`..`SCRUM-23` | `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/epic.md` y sus `story.md` |
| Hallazgos Shift-Left, tarjetas `"Clientes Totales"`/`"Ingresos Mes"` (`En desarrollo`) y ausencia de banner con 0 clientes | `.context/testing/inspections/inspeccion-SCRUM-23.md`; `STORY-SCRUM-23/story.md` |
| `FREE_PLAN_CLIENT_LIMIT = 10`, falta de índice, `clients.email` único global, RLS de `clients` y `alert` nativos | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` · §3 y §6 |
| Tickets `#46`, `#50`, `#61` y conflicto de nombre de botón (`01` vs. `03` vs. `05`) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md`; `.context/architecture/prd.md` · §3 Feature 5 |
| Entornos reales, falta de seed/reset/acceso DB y riesgo de PII | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Herramientas (Vitest/Jest, Postman/Newman), seed de 0/9/10 clientes y prueba de rendimiento del `COUNT` | **Hipótesis** — propuesta de estrategia QA sin documento que lo respalde |

## Contradicciones detectadas
* **Etiqueta del botón del banner:** «Solicitar Upgrade» (`01-minuta-kickoff.md`) vs. «Ver Opciones» (`03-especificacion-funcional-v0.3.md`) vs. «Más información sobre el Plan Pro» (`05-hilo-mail-cambio-de-alcance.md`); `prd.md` lo declara sin resolver.
* **Conteo contra `appointments` vs. carga manual sin turnos:** `04-notas-tecnicas.md` afirma que el conteo es un join contra `appointments`, pero `03` §8.1 y el ticket `#50` indican que la carga manual en el panel también está sujeta al límite.
* **Evento disparador del correo celebratorio:** `03` §8.2 sugiere al llegar a 10 clientes; el ticket `#61` sugiere que el profesional se enteró recién cuando se bloqueó el cliente `#11`.
* **Tarjetas `"Clientes Totales"` e `"Ingresos Mes"` (`En desarrollo`) en `/dashboard`:** observadas el 23/12/2026 pese a que `prd.md` §1 excluye pagos y reportes del alcance.

## Preguntas abiertas
* **Bloqueante de entorno:** ¿Cuándo se habilitará un entorno aislado con seed (0, 9 y 10 clientes) y reset para probar `SCRUM-20`..`SCRUM-23` sin crear cargas masivas en Producción?
* ¿Cómo aísla exactamente RLS la tabla `clients` entre profesionales dado que `clients.email` es único globalmente (`SCRUM-20`)?
* ¿Un cliente cargado manualmente sin turnos o un cliente cuyo único turno fue cancelado ocupa cupo en los 10 clientes únicos (`SCRUM-20`, `SCRUM-21`)?
* ¿Cuál es el evento disparador definitivo del correo celebratorio (`#10` vs. `#11`), la etiqueta final del botón y el lugar donde se verifica el registro del clic (> 15 %)?
* ¿Se mejorará la redacción del aviso al cliente `#11` (`#61`) y se retirarán las tarjetas `"En desarrollo"` de `/dashboard`?
