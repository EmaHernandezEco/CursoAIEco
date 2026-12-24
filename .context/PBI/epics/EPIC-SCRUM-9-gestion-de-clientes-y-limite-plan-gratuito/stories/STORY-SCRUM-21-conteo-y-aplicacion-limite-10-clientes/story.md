# Story: Como plataforma, quiero contabilizar hasta 10 clientes únicos por correo electrónico por profesional en el plan gratuito, para permitir reservas ilimitadas a clientes existentes y bloquear al cliente número 11
**ID:** SCRUM-21
**Epic:** SCRUM-9
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como plataforma, quiero contabilizar hasta 10 clientes únicos por correo electrónico por profesional en el plan gratuito, para permitir reservas ilimitadas a clientes existentes y bloquear al cliente número 11.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Regla de dominio central evaluable sobre reservas (`SCRUM-15`) y carga manual (`SCRUM-20`). |
| Negociable | Sí | La implementación (índice en DB, valor configurable vs. constante `FREE_PLAN_CLIENT_LIMIT`) es negociable con desarrollo. |
| Valiosa | Sí | Es el núcleo del modelo de monetización freemium («lo único que después nos va a dar plata», transcripción `00:09:20`). |
| Estimable | Parcial | Faltan definiciones sobre si clientes cuyos únicos turnos fueron cancelados siguen contando, sensibilidad a mayúsculas/espacios en el correo y concurrencia al límite (dos clientes #10 simultáneos). |
| Pequeña | Sí | Enfocada en la regla de conteo y en el bloqueo `LIMIT_REACHED` (HTTP 403). |
| Testeable | Sí | Verificable con valores límite exactos: 9 → 10 clientes, cliente existente repitiendo turnos y cliente #11 bloqueado. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Conteo por clientes únicos (correo electrónico) y no por cantidad de turnos (Happy Path)
**Given** que un profesional en plan gratuito tiene 10 clientes únicos distintos registrados
**When** uno de esos 10 clientes realiza 5 o más reservas adicionales usando el mismo correo electrónico
**Then** el sistema permite todas las reservas sin bloquearlo y el conteo de clientes únicos del profesional permanece en 10

### Escenario 2: Bloqueo del cliente número 11 en reserva pública y carga manual (Regla de Negocio)
**Given** que un profesional en plan gratuito ya tiene 10 clientes únicos registrados
**When** un cliente nuevo (número 11) con un correo no asociado previamente a ese profesional intenta reservar vía `POST /api/public/appointments` o ser cargado manualmente desde el panel
**Then** el backend rechaza la solicitud con código `LIMIT_REACHED` y estado HTTP `403`
**And** no crea el turno en `appointments` ni suma un cliente #11 al profesional

### Escenario 3: Normalización del correo electrónico al evaluar unicidad (Caso Borde)
**Given** que el correo `"sofia.gomez@mailinator.com"` ya figura entre los 10 clientes únicos del profesional
**When** la misma persona vuelve a reservar ingresando `"Sofía.Gomez@MAILINATOR.com"` o con espacios al inicio/fin (ej. `" sofia.gomez@mailinator.com "`)
**Then** el sistema normaliza el correo (minúsculas y sin espacios laterales) y la reconoce como cliente existente en lugar de bloquearla como cliente #11

### Escenario 4: Aislamiento del conteo entre profesionales distintos (Caso Borde)
**Given** que el profesional A alcanzó su límite de 10 clientes únicos y el profesional B tiene 2 clientes únicos
**And** el cliente `"nuevo@mailinator.com"` ya reservó antes con el profesional A o con otro profesional
**When** `"nuevo@mailinator.com"` reserva con el profesional B
**Then** el límite de A no afecta a B y la reserva con B se permite normalmente (sumando al conteo propio de B)

## Notas de QA
* **Advertencia de entorno (`nota-ambientes-y-accesos.md`):** probar el tope de 10 clientes requiere 11 correos distintos; hacerlo solo en entorno aislado o con cuenta propia descartable autorizada, ya que una vez alcanzado el límite no se puede revertir y la cuenta queda bloqueada para nuevos clientes.
* **Rendimiento conocido:** `04-notas-tecnicas.md` advierte que el conteo por join contra `appointments` se ejecuta en cada reserva sin índice dedicado y que `FREE_PLAN_CLIENT_LIMIT = 10` está hardcodeado en `src/lib/business/freemium.ts`.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Plan gratuito de 1 calendario activo y hasta 10 clientes únicos; clientes existentes sin límite; cliente #11 bloqueado | `.context/architecture/prd.md` · §1, §3 Feature 5; `.context/Confluence-corporativo/01-minuta-kickoff.md` |
| Conteo por correo electrónico (no por cantidad de turnos) y aplicación a carga manual | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §8.1 (borrador histórico) |
| `FREE_PLAN_CLIENT_LIMIT = 10` en `src/lib/business/freemium.ts`, conteo por email vía join contra `appointments` (sin índice) y respuesta `LIMIT_REACHED` (HTTP 403) | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `limite del plan gratuito` |
| Normalización de correos (mayúsculas/espacios) y efecto de turnos cancelados sobre el conteo de 10 clientes | **Hipótesis** — ningún documento especifica normalización de case/trim ni si un cliente cuyo único turno fue cancelado sigue ocupando uno de los 10 cupos |

## Contradicciones detectadas
* **Conteo solo por `appointments` vs. carga manual:** misma brecha registrada en `SCRUM-20`.

## Preguntas abiertas
* Si el único turno de un cliente nuevo se cancela (`cancelled`), ¿ese cliente sigue ocupando uno de los 10 cupos del plan gratuito o libera el cupo?
* ¿El conteo de correos electrónicos es insensible a mayúsculas/minúsculas y espacios laterales?
* ¿Qué ocurre si dos clientes nuevos (#10 y #11) reservan en el mismo instante sin transacción atómica: podrían quedar 11 clientes únicos?
* ¿Cuándo se agregará el índice en base de datos para la consulta de conteo de clientes únicos y el campo `plan_tier` activo?
