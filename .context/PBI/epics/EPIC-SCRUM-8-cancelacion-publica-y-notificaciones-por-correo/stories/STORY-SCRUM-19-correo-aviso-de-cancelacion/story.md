# Story: Como profesional o cliente final, quiero recibir un correo cuando la otra parte cancela un turno, para enterarme de inmediato y no perder tiempo ni el horario
**ID:** SCRUM-19
**Epic:** SCRUM-8
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional o cliente final, quiero recibir un correo cuando la otra parte cancela un turno, para enterarme de inmediato y no perder tiempo ni el horario.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Se dispara tras `SCRUM-13` (cancelación por profesional) o `SCRUM-17` (cancelación por cliente). |
| Negociable | Sí | Redacción y plantilla del correo son negociables manteniendo el detalle del turno y quién canceló. |
| Valiosa | Sí | Evita citas perdidas y ausencias inesperadas como la reportada en soporte `#55`. |
| Estimable | Parcial | Faltan definiciones sobre plantilla exacta, inclusión de motivo del profesional (`TBD`) y solución de entregabilidad/spam (`#55`). |
| Pequeña | Sí | Cubre exclusivamente el disparo y destinatario del aviso de cancelación. |
| Testeable | Sí | Verificable en ambos sentidos con dos casillas descartables (profesional y cliente). |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Aviso al profesional cuando el cliente cancela por enlace público (Happy Path)
**Given** que existe un turno futuro confirmado entre un profesional y un cliente final
**When** el cliente cancela el turno mediante el enlace público (`SCRUM-17`)
**Then** el sistema envía un correo de aviso únicamente al profesional indicando el detalle del turno cancelado y que la cancelación fue realizada por el cliente

### Escenario 2: Aviso al cliente cuando el profesional cancela desde su panel (Happy Path)
**Given** que existe un turno futuro confirmado entre un profesional y un cliente final
**When** el profesional cancela el turno desde su panel (`SCRUM-13`)
**Then** el sistema envía un correo de aviso únicamente al cliente indicando el detalle del turno cancelado y que la cancelación fue realizada por el profesional

### Escenario 3: No duplicación de correos ni envío ante cancelación repetida (Regla de Negocio / Caso Borde)
**Given** que un turno ya fue cancelado previamente y la contraparte ya recibió el aviso
**When** alguien intenta repetir la solicitud de cancelación por enlace público o desde el panel
**Then** el sistema no vuelve a enviar correos de cancelación

### Escenario 4: Destinatario exclusivo de la contraparte (Regla de Negocio)
**Given** que cualquiera de las dos partes ejecuta una cancelación válida
**When** el sistema despacha la notificación de cancelación
**Then** solo recibe el correo la parte que no ejecutó la cancelación (salvo que Producto defina un acuse adicional para quien canceló)

## Notas de QA
* **Riesgo de spam (#55):** en el ticket `#55`, una profesional no se enteró de la cancelación porque el correo cayó en spam; verificar bandeja de entrada y spam al probar ambos sentidos.
* **Recordatorio fuera de alcance:** no incluir pruebas de recordatorio del día anterior en esta historia, ya que quedó excluido por tercera vez en `transcripcion-reunion-2026-05-19.md` (`00:14:24`).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Aviso de cancelación a la parte que no canceló, indicando quién canceló | `.context/architecture/prd.md` · §3 Feature 4, §4 Cancelación; `.context/Confluence-corporativo/01-minuta-kickoff.md`; `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §6.3, §7 |
| Implementación del correo de aviso de cancelación | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `mails`; `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` · 28/02/2026 |
| Aviso de cancelación caído en carpeta de spam | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #55 |
| Exclusión del recordatorio del día anterior en la iteración actual | `.context/Confluence-corporativo/documentacion para QA/transcripcion-reunion-2026-05-19.md` · `00:14:24` |
| No envío de correo duplicado ante reintentos y ausencia de acuse a quien canceló | **Hipótesis** — comportamiento esperado derivado de «a la parte que no canceló», no detallado para reintentos |

## Contradicciones detectadas
* **Proveedor de correo activo:** misma contradicción que en `SCRUM-18` (SendGrid en `01`, Supabase en `04`, Resend en `05`). Se toma `05` como más reciente sin verificación en ejecución.
* **Recordatorio del día anterior:** incluido en `01`, `03` y `resumen-automatico-reunion-2026-05-19.md`, pero excluido en `04`, `05` y `transcripcion-reunion-2026-05-19.md`. Se respeta la transcripción.

## Preguntas abiertas
* ¿Debe enviarse también un correo de confirmación de cancelación a la parte que canceló, o mantenerse únicamente para la contraparte?
* ¿Cuándo se verificará un dominio propio de correo para evitar que los avisos de cancelación caigan en spam (`#55`)?
* Si falla el envío del correo de cancelación, ¿la cancelación del turno se mantiene aplicada y existe algún reintento o alerta?
* ¿Se reconsiderará incorporar el recordatorio del día anterior en una iniciativa o release posterior?
