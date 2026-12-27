# Plan de Pruebas: Cancelación pública y notificaciones por correo

**Epic:** SCRUM-8 (`SCRUM-17`, `SCRUM-18`, `SCRUM-19` — **0/3 verificables E2E hoy por bloqueo total de correo transaccional en Producción**)
**Fecha:** 24/12/2026 *(actualizado con evidencia del 24/12/2026 confirmando fallo de entrega también en correos de cancelación desde el panel)*

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **No entrega de correos transaccionales en ambos sentidos (reserva y cancelación):** confirmado en Producción el 23/12/2026 (tras reserva `201`, `0` correos al cliente y profesional en Mailinator >18 min — `SCRUM-17`/`SCRUM-18`) **y reconfirmado el 24/12/2026** tras cancelar un turno desde el panel (`POST /api/appointments/.../cancel` → `200`, `0` correos de aviso en Mailinator del cliente — `SCRUM-13`/`SCRUM-19`). Bloquea por completo la cancelación pública. | 5 | 5 | 25 (Crítico) | Auditar configuración del proveedor de correo (Resend / dominio remitente verificado) y ejecutar pruebas de integración + E2E con captura de correo real/sandbox comprobando llegada en reserva y cancelación, encabezados SPF/DKIM y validez del enlace. |
| R2 | **Correos en carpeta de spam por falta de dominio verificado (`#55`, `#66`):** clientes no reciben confirmación y profesionales no se enteran de cancelaciones (`06-tickets-soporte-resumen.md`, `05-hilo-mail-cambio-de-alcance.md`). | 4 | 4 | 16 (Alto) | Verificar dominio propio autenticado (SPF/DKIM/DMARC) y validar entregabilidad en múltiples proveedores (Gmail, Outlook, Mailinator). |
| R3 | **Cancelación no autorizada por uso de *service role* en endpoint público (`SCRUM-17`):** `04-notas-tecnicas.md` advierte que `POST /api/public/appointments/[id]/cancel` saltea RLS con credenciales de admin y que adivinar un ID permitiría cancelar turnos ajenos. | 3 | 5 | 15 (Alto) | Pruebas de seguridad en Capa API (manipulación de IDs, prueba de tokens inválidos/secuenciales, verificación de confirmación en dos pasos `GET` → `POST` frente a previsualizadores de correo). |
| R4 | **Regresión de enlaces rotos 404/permisos (`#19`, `#24`, `#26`) y falta de soporte de guardia:** en marzo 2026 el enlace dio error 404 durante una semana y tardó 2 días en detectarse (`transcripcion-reunion-2026-05-19.md`); el 23/12/2026 las rutas directas `/cancel/<uuid>` y `/appointments/<uuid>/cancel` devolvieron `404`. | 3 | 5 | 15 (Alto) | Smoke test periódico automatizado E2E (Playwright) sobre entorno de prueba cubriendo reserva → lectura de enlace real → cancelación → liberación de slot. |
| R5 | **Fallo silencioso del envío síncrono dentro de reserva/cancelación y ausencia de ventana mínima (`SCRUM-17`, `SCRUM-18`, `SCRUM-19`):** tanto `POST /api/public/appointments` (`201`, `889 ms`) como `POST /api/appointments/[id]/cancel` (`200`) devolvieron éxito y `/booking/success` afirmó haber enviado el email pese a no entregarse; además se puede cancelar hasta 1 minuto antes. | 4 | 4 | 16 (Alto) | Pruebas de integración simulando fallo/timeout del proveedor de correo (verificando consistencia de BD y alertas/logs) y pruebas de borde temporal cuando Producto defina la ventana mínima. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados**; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Construcción de plantillas de correo (confirmación con enlace válido, aviso de reserva al profesional, aviso de cancelación indicando quién canceló).
  * Validación de reglas de cancelación: rechazo de turnos pasados, ventana mínima (cuando se defina), idempotencia sobre turnos ya `cancelled` y generación/validación de token de cancelación.
* **Integración** *(herramienta sugerida: **Postman / Newman** + servidor SMTP/sandbox tipo **Mailpit / Resend test mode** — hipótesis)*:
  * `POST /api/public/appointments/[id]/cancel`: cancelación exitosa (`confirmed` → `cancelled`), rechazo de turno pasado (`400`), turno ya cancelado (sin reenvío de correo), ID/token inválido (`404`) y verificación de que no exponga datos de otros turnos.
  * Disparo exacto de correos: 2 correos al reservar (cliente + profesional), 1 solo correo a la contraparte al cancelar (tanto desde `/dashboard` como desde enlace público, sin duplicar a quien canceló), y comportamiento controlado cuando el proveedor de correo devuelve error/timeout.
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Flujo completo sin sesión: reservar turno → recibir correo → abrir enlace de cancelación → confirmar cancelación → verificar que el slot reaparece en la página pública (salvo bloqueo activo) y el profesional recibe aviso (`SCRUM-17`, `SCRUM-18`, `SCRUM-19`).
  * Cancelación desde `/dashboard` (`SCRUM-13`) → recepción del correo de aviso en el buzón del cliente (`SCRUM-19`).
  * Reabrir el mismo enlace tras cancelar para confirmar mensaje idempotente sin correos duplicados.

## 3. Pruebas No Funcionales
* **Seguridad** *(herramienta sugerida: **OWASP ZAP** + pruebas API dirigidas — hipótesis)*:
  * Evaluación del endpoint público `POST /api/public/appointments/[id]/cancel` con *service role*: comprobar que los identificadores/tokens no sean enumerables, que `GET` no ejecute efectos colaterales (protección contra *link prefetchers* de clientes de correo) y que no exista fuga de PII ante IDs inexistentes.
* **Performance y resiliencia**:
  * Medir el impacto del envío síncrono de correo en la latencia de reserva (`889 ms` observado el 24/12/2026) y cancelación; validar comportamiento ante latencia alta (> 5 s) o caída del proveedor de correo.

## 4. Necesidades de Entorno y Datos
> Según `environments.md`, **Producción** es el único entorno activo y los correos salen de verdad. Además, tanto el **23/12/2026** (reserva) como el **24/12/2026** (cancelación desde `/dashboard`) Producción **no entregó ningún correo transaccional a Mailinator**, lo que bloquea hoy cualquier validación E2E de `SCRUM-17`, `SCRUM-18` y `SCRUM-19` (solo la capa API de `POST /api/public/appointments/[id]/cancel` puede explorarse parcialmente).

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado con proveedor de correo en modo sandbox / buzón interceptado | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §5 |
| Entrega funcional de correos transaccionales (reserva y cancelación) hacia casillas de prueba | Producción / entorno aislado | **No (Bloqueante confirmado el 23 y 24/12/2026)** | `inspeccion-SCRUM-17.md`; `inspeccion-SCRUM-13.md`; `STORY-SCRUM-13/evidence/2026-12-24-mailinator-aviso-cancelacion.png` |
| Turnos de prueba en estado futuro `confirmed`, pasado `confirmed` y ya `cancelled` | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §3 (sin seed ni acceso directo de QA a DB) |
| Acceso a logs del proveedor de correo (Resend/Supabase) para diagnosticar rechazos o rebotes | Producción / entorno aislado | **No** | `system-design.md` · §6 (sin dashboard de errores ni monitoreo) |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-8` y criterios de `SCRUM-17`..`SCRUM-19` | `.context/PBI/epics/EPIC-SCRUM-8-cancelacion-publica-y-notificaciones-por-correo/epic.md` y sus `story.md` |
| Bloqueo real de entrega de correos en reserva (23/12/2026) y en cancelación desde el panel (24/12/2026) | `.context/testing/inspections/inspeccion-SCRUM-17.md`; `.context/testing/inspections/inspeccion-SCRUM-13.md`; `.context/testing/inspections/inspeccion-SCRUM-15.md` |
| Uso de *service role* en cancelación pública, envío síncrono y falta de dominio verificado | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md`; `nota-ambientes-y-accesos.md` |
| Tickets históricos `#19`, `#24`, `#26`, `#55`, `#66` y exclusión del recordatorio | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md`; `transcripcion-reunion-2026-05-19.md` (`00:14:24`) |
| Entornos reales y falta de controles para evitar correos reales en pruebas | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Herramientas (Vitest/Jest, Postman/Newman, Mailpit, OWASP ZAP) y prueba de latencia > 5 s | **Hipótesis** — propuesta de estrategia QA sin documento que lo respalde |

## Contradicciones detectadas
* **Proveedor de correo activo:** `01-minuta-kickoff.md` nombra SendGrid, `04-notas-tecnicas.md` Supabase y `05-hilo-mail-cambio-de-alcance.md` Resend. En Producción solo funcionó Supabase Auth (`Confirm Your Signup`), mientras fallaron tanto los correos de reserva (23/12/2026) como los de cancelación (24/12/2026) hacia Mailinator.
* **Mensaje en `/booking/success` vs. realidad:** `/booking/success` anuncia envío de confirmación y enlace de cancelación pese a que ningún correo llega a destino (`SCRUM-15`, `SCRUM-17`).
* **Recordatorio del día anterior:** excluido en `transcripcion-reunion-2026-05-19.md`; queda fuera de este plan.

## Preguntas abiertas
* **Bloqueante inmediato:** ¿Por qué Producción no entregó ni el correo de reserva (23/12) ni el correo de cancelación (24/12) a Mailinator, y cuándo habrá dominio verificado o sandbox de correo para QA?
* ¿Cuál es la ruta real del enlace de cancelación y qué mecanismo de seguridad protege hoy `POST /api/public/appointments/[id]/cancel` sobre *service role*?
* ¿Se definirá una ventana mínima de cancelación (`TBD`, hoy hasta 1 minuto antes) y un flujo de confirmación en dos pasos (`GET` + `POST`)?
* Si el envío síncrono de correo falla al reservar o cancelar, ¿la operación en base de datos se mantiene o se revierte, y cómo se alerta al usuario?
