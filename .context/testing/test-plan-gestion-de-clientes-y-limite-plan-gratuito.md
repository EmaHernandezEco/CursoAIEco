# Plan de Pruebas: Gestión de clientes y límite del plan gratuito

**Epic:** SCRUM-9 (`SCRUM-20` verificada e inspeccionada Shift-Left; `SCRUM-21`, `SCRUM-22`, `SCRUM-23` bloqueadas en Producción para `>= 10` clientes)
**Fecha:** 24/12/2026 *(actualizado con verificación en vivo e inspección Shift-Left de `SCRUM-20` y estado operativo de `.env`)*

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Funcionalidad de carga manual rota/inerte en Producción (`SCRUM-20` — `#50`):** confirmado el 24/12/2026 en `/dashboard/clients` que el botón `"+ Nuevo Cliente"` se muestra habilitado pero **no ejecuta ninguna acción al hacer clic** (ni modal, ni ruta, ni llamada HTTP), y `04-notas-tecnicas.md` no lista endpoint `POST` de clientes (`inspeccion-SCRUM-20.md`). | 5 | 4 | 20 (Crítico) | Bloquear aprobación de `SCRUM-20` hasta confirmar si el alta manual se implementará, se reparará o se retirará del alcance; se recomienda dividir `SCRUM-20` en listado/RLS vs. carga manual. |
| R2 | **Conteo incorrecto del límite de 10 clientes únicos (`SCRUM-20`, `SCRUM-21`):** existen vacíos sobre clientes cargados manualmente sin turno (`#50`), clientes cuyo único turno fue cancelado, mayúsculas/espacios en el correo y condición de carrera entre los clientes `#10` y `#11`. | 4 | 4 | 16 (Alto) | Pruebas unitarias y de integración de valores límite (9 → 10 → 11), normalización de correos, turnos cancelados, carga manual y concurrencia en el cliente `#10` en entorno aislado. |
| R3 | **Pérdida de reservas y confusión por UX/mensajes no resueltos (`#46`, `#61` — `SCRUM-22`, `SCRUM-23`):** el cliente `#11` no entiende por qué fue bloqueado, el profesional duda si sus clientes actuales pueden seguir reservando y el botón del banner tiene 3 nombres en conflicto (`inspeccion-SCRUM-23.md`). | 4 | 4 | 16 (Alto) | Pruebas E2E de experiencia del cliente `#11` y del profesional en el tope (escritorio y móvil), previa ratificación de textos con Producto. |
| R4 | **Fuga de datos personales (PII) entre profesionales en `clients` (`SCRUM-20`):** `04-notas-tecnicas.md` advierte que `clients.email` es único global y la política RLS de `clients` permite `select` a «solo autenticados» sin aclarar el filtro por profesional (`system-design.md` §6). | 3 | 5 | 15 (Alto) | Pruebas de integración de seguridad multi-tenant con dos profesionales distintos contra `GET /api/clients` y auditoría de políticas RLS en Supabase aislado. |
| R5 | **Inconsistencia en correo celebratorio, tarjetas `"En desarrollo"` y rendimiento sin índice (`SCRUM-23`):** contradicción entre disparo en cliente `#10` vs. `#11` (`#61`), fallo confirmado de correos transaccionales (23 y 24/12/2026), tarjetas `"Clientes Totales"`/`"Ingresos Mes"` fuera de alcance del PRD y `COUNT` sin índice en BD. | 4 | 3 | 12 (Alto) | Pruebas de integración verificando evento exacto de disparo e idempotencia del clic de interés (> 15 %), más verificación de plan de consulta en PostgreSQL aislado. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados**; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Lógica de `src/lib/business/freemium.ts` (`FREE_PLAN_CLIENT_LIMIT = 10`): conteo de clientes únicos por correo, normalización de mayúsculas/espacios, continuidad de clientes existentes y bloqueo exacto del cliente `#11` (`LIMIT_REACHED`).
  * Regla acordada sobre si clientes con solo turnos `cancelled` o cargados manualmente sin turno ocupan cupo, y concordancia singular/plural (`"1 cliente registrado"` vs. `"1 clientes registrados"` observado).
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest** contra Supabase aislado — hipótesis)*:
  * `GET /api/clients` (y endpoint `POST` si se implementa carga manual): aislamiento RLS entre profesionales A y B, rechazo de duplicados y bloqueo `403 LIMIT_REACHED` al superar 10 clientes (`SCRUM-20`, `SCRUM-21`).
  * `POST /api/public/appointments` con profesional en 9, 10 (cliente existente vs. cliente `#11` nuevo) y verificación de que un intento bloqueado no inserte turno ni ocupe el horario (`SCRUM-21`, `SCRUM-22`).
  * Disparo único del correo celebratorio y persistencia idempotente del clic en el botón de interés en el Plan Pro (`SCRUM-23`).
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Profesional con `< 10` clientes: listado en `/dashboard/clients` (`"Mis Clientes"`, `"Lista de Clientes"`, acción `"Contactar"`), verificación de `"+ Nuevo Cliente"` cuando esté operativo y ausencia de banner (`SCRUM-20`, `SCRUM-23`).
  * Profesional en 10 clientes (entorno aislado): cliente existente reserva sin problemas; cliente `#11` ve mensaje claro sin códigos `403`/`LIMIT_REACHED` y el slot sigue libre; cliente existente que corrige un typo de correo logra reservar (`SCRUM-22`).
  * Profesional en 10 clientes ve el banner permanente en `/dashboard`, presiona el botón de interés y recibe confirmación clara (`SCRUM-23`).

## 3. Pruebas No Funcionales
* **Seguridad y privacidad (PII)**:
  * Auditoría crítica de RLS en `clients` para asegurar que ningún profesional autenticado pueda listar o sobrescribir clientes exclusivos de otro profesional.
  * Confirmar que `POST /api/public/appointments` no filtre en su respuesta `403 LIMIT_REACHED` la lista ni el conteo interno de correos de otros clientes.
* **Performance**:
  * Evaluar el tiempo de consulta del conteo de clientes únicos en cada reserva (sin índice documentado en `04-notas-tecnicas.md`) en entorno aislado con volumen sintético (hipótesis).

## 4. Necesidades de Entorno y Datos
> **Bloqueante estructural:** según `environments.md` y `test-data-strategy.md`, hoy solo existe **Producción** sin restauración ni seed. Aunque `.env` ya cuenta con una cuenta descartable (`qa-eco-20261223@mailinator.com`, hoy con `1` cliente registrado `QA Cliente Eco`), probar `SCRUM-21`..`SCRUM-23` y RLS exige **10–11 clientes por cuenta** y múltiples cuentas aisladas, lo cual sigue bloqueado por la política de no carga masiva en Producción.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado (UAT / Supabase separado) con reset tras pruebas de límite | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Cuenta descartable en `.env` con `1` cliente para pruebas acotadas de `/dashboard/clients` | Producción *(acotado, sin alta masiva)* | **Sí (acotado)** | `.env`, `STORY-SCRUM-20/story.md` |
| Seed sintético con 3 cuentas profesionales: 0 clientes, 9 clientes (borde) y 10 clientes (límite alcanzado) | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §2 y §3 (sin seed ni usuarios fijos) |
| Dos cuentas profesionales aisladas para probar privacidad/RLS de `GET /api/clients` | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §2 y §4 |
| Buzón interceptado/sandbox para validar envío único del correo celebratorio | Entorno aislado | **No (Bloqueante)** | Fallo de correos transaccionales confirmado el 23 y 24/12/2026 |
| Acceso de solo lectura a base de prueba para verificar `clients` y registro de clics de interés | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 (QA sin acceso directo a DB) |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-9` y estado de `SCRUM-20`..`SCRUM-23` | `.context/PBI/epics/EPIC-SCRUM-9-gestion-de-clientes-y-limite-plan-gratuito/epic.md` y sus `story.md` |
| Inspecciones Shift-Left (`"+ Nuevo Cliente"` inerte en `/dashboard/clients`, división sugerida de `SCRUM-20`, tarjetas `"En desarrollo"` y ausencia de banner con 0 clientes) | `.context/testing/inspections/inspeccion-SCRUM-20.md` e `inspeccion-SCRUM-23.md` |
| `FREE_PLAN_CLIENT_LIMIT = 10`, falta de índice, `clients.email` único global, RLS de `clients` y `alert` nativos | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` · §3 y §6 |
| Tickets `#46`, `#50`, `#61` y conflicto de nombre de botón (`01` vs. `03` vs. `05`) | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md`; `.context/architecture/prd.md` · §3 Feature 5 |
| Entornos reales, `.env` local y falta de seed/reset/acceso DB | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md`; `.env.example` |
| Herramientas (Vitest/Jest, Postman/Newman), seed de 0/9/10 clientes y prueba de rendimiento del `COUNT` | **Hipótesis** — propuesta de estrategia QA sin documento que lo respalde |

## Contradicciones detectadas
* **Carga manual de clientes (`#50` vs. Producción actual):** `03` §8.1 y `#50` presuponen carga manual activa, pero el 24/12/2026 se confirmó que el botón `"+ Nuevo Cliente"` en `/dashboard/clients` no ejecuta ninguna acción (`SCRUM-20`), y `04-notas-tecnicas.md` tampoco lista un endpoint `POST` de clientes.
* **Etiqueta del botón del banner:** «Solicitar Upgrade» (`01`) vs. «Ver Opciones» (`03`) vs. «Más información sobre el Plan Pro» (`05`).
* **Conteo contra `appointments` vs. carga manual sin turnos:** join contra `appointments` (`04-notas-tecnicas.md`) vs. bloqueo en carga manual (`#50`).
* **Evento disparador del correo celebratorio (`#10` vs. `#11` en `#61`) y tarjetas `"En desarrollo"` en `/dashboard`** fuera de alcance del PRD.

## Preguntas abiertas
* **Bloqueante inmediato (`SCRUM-20`):** ¿Se implementará/reparará el botón `"+ Nuevo Cliente"` o se retirará del alcance la carga manual de clientes, y se aprueba dividir `SCRUM-20` en listado/RLS vs. carga manual?
* **Bloqueante de entorno:** ¿Cuándo se habilitará un entorno aislado con seed (0, 9 y 10 clientes) y reset para probar `SCRUM-21`..`SCRUM-23` y RLS sin carga masiva en Producción?
* ¿Cómo aísla exactamente RLS la tabla `clients` dado que `clients.email` es único globalmente?
* ¿Un cliente cargado manualmente sin turnos o cuyo único turno fue cancelado ocupa cupo en los 10 clientes únicos?
* ¿Cuál es el evento disparador definitivo del correo celebratorio (`#10` vs. `#11`), la etiqueta final del botón y el lugar donde se verifica el registro del clic (> 15 %)?
