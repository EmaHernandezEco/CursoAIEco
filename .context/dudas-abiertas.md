# Dudas abiertas de las fases 1 a 5

Consolidado de las secciones **“Preguntas abiertas”** de los entregables principales disponibles en `.context`, incorporando las dudas detectadas durante el refinamiento INVEST + Gherkin (Fase 4) y la exploración en vivo + inspección estática Shift-Left (Fase 5). Se conserva el contenido previo y se referencia el archivo de origen, la fase, la Epic y la Story correspondientes.

## Fase 1 — Constitución

### Business Model Canvas
**Origen:** `.context/idea/business-model.md`

* Precio y contenido del Plan Pro.
* Coste real de Vercel, Supabase, Resend y de la adquisición de usuarios.
* Resultados del soft launch: ningún documento da métricas de activación, retención ni auto-reserva.
* Causa del primer caso de turnos duplicados (A4).
* Cuál de los proveedores de mails está en uso hoy (M1), y si hay dominio verificado.
* Nombre definitivo del botón del límite (M2) y estado del banner en el panel.
* Cuántas semanas duró realmente el soft launch (M3) y cuántas áreas de trabajo se adoptan (M5).
* Si y cuándo se contratará el plan de Vercel o un servicio externo para el recordatorio.
* Estrategia para redes de consultorios: la demanda existe, pero no hay soporte multi-profesional.
* Qué ocurre con los turnos ya reservados cuando el profesional bloquea un período, ventana mínima de cancelación y reserva para otra persona: todo sin decidir (10).
* Si se corrigió el acceso al panel sin sesión (ticket #69, abierto en mayo de 2026).
* Si el dominio `cita.ai` se apuntará al hosting.
* Limitaciones del análisis: la Home redirige a `/login`, sin landing pública, por lo que la propuesta de valor no se extrajo de la web. No se inició sesión, así que panel y banner quedan sin verificar. El MCP de Atlassian no se usó porque el Confluence corporativo no es accesible. Falta la lista de puntos sin definir de Sol, mencionada en `10`.

### Contexto de Mercado
**Origen:** `.context/idea/market-context.md`

* Si Acuity y SimplyBook.me incluyen recordatorios y en qué plan.
* Qué plan de Acuity corresponde a un profesional solo.
* Cuántos competidores ofrecen recordatorio por defecto: confirmado solo para Calendly (plan Standard, de pago).
* Tamaño de mercado: no hay fuente externa verificada.
* Cómo se posicionan Google Calendar y WhatsApp Business frente a Cita.ai: no se investigaron sus sitios.
* Si Cita.ai está desactualizado frente a las tendencias: no hay evidencia sobre IA para sugerir horarios, que `01` deja como idea a futuro.
* Datos de adquisición y conversión: ninguno disponible.
* Competidores no listados en `01`.

## Fase 2 — Arquitectura

### Product Requirement Document (PRD)
**Origen:** `.context/architecture/prd.md`

* ¿Cuál es el alcance y la prioridad del próximo release, incluido el recordatorio?
* ¿Cuál es el estado actual de implementación y verificación de cada flujo, especialmente la visibilidad del enlace, acceso al panel y cancelación?
* ¿Qué sucede con turnos ya reservados al bloquear fechas? ¿Hasta cuándo puede cancelar un cliente y con cuánta anticipación se puede reservar?
* ¿Cómo se gestionan reservas concurrentes, zonas horarias y el primer caso de turno duplicado?
* ¿Quién es la persona asistente y quién recibe el turno cuando alguien reserva para otra persona?
* ¿Se soportarán varias agendas/profesionales por cuenta? ¿Qué necesita la red de consultorios?
* ¿Qué proveedor de correo está activo y hay un dominio propio verificado?
* ¿Cuál es el texto y destino definitivos al alcanzar el límite? ¿Cuál será el precio y contenido del plan pago?
* ¿Cuáles son las métricas y resultados reales del soft launch? ¿Cuál fue su duración efectiva?
* ¿Cuáles son los objetivos acordados de seguridad, disponibilidad, rendimiento, compatibilidad y soporte?
* ¿Se restablecieron ambientes separados y respaldos desde la nota de mayo de 2026?
* ¿Se apuntará `cita.ai` al hosting? ¿Se incorporará una landing pública?
* ¿Qué limitaciones de las fuentes siguen vigentes? No se consultó Jira ni Playwright durante esta ejecución; el contexto indica que el Confluence corporativo no es accesible. También falta la lista de puntos pendientes de Sol mencionada en la transcripción.

### Diseño del Sistema y Arquitectura
**Origen:** `.context/architecture/system-design.md`

* ¿Se puede inspeccionar el repositorio y la configuración actuales para confirmar que el stack y las rutas documentadas siguen vigentes?
* ¿Qué proveedor de correo está conectado hoy y qué credencial/flujo autoriza de forma segura las cancelaciones públicas?
* ¿Existe actualmente un ambiente aislado, respaldo restaurable, seed y migraciones versionadas?
* ¿Qué políticas RLS concretas protegen cada operación y qué datos de clientes puede ver cada profesional?
* ¿Qué solución se adoptará para que las reservas concurrentes sean atómicas? ¿Qué índice requiere el conteo de clientes?
* ¿Cuáles son los objetivos aprobados de rendimiento, concurrencia, disponibilidad, recuperación y compatibilidad?
* ¿Qué prioridad tienen rate limiting, monitoreo, manejo de errores, correo asíncrono y soporte de medianoche?
* ¿Qué alcance de pruebas automatizadas se aprobará y dónde podrán ejecutarse sin afectar usuarios ni enviar correos reales?

## Fase 3 — Infraestructura

### Estrategia de Infraestructura y Entornos
**Origen:** `.context/infrastructure/environments.md`

* ¿Sigue Producción siendo el único ambiente? ¿UAT volvió con datos sintéticos y aislados?
* ¿Cuál es el procedimiento aprobado para probar, restaurar datos y evitar correos a usuarios reales?
* ¿Se corrigió el almacenamiento de credenciales y quién administra los accesos? No compartir credenciales en claro.
* ¿Siguen el deploy automático desde `main` y la ausencia de CI/tests? ¿Dónde está el repositorio de la aplicación para inspeccionar workflows/configuración?
* ¿Qué navegadores, sistemas operativos, dispositivos y resoluciones están soportados?
* ¿Hay restricciones actuales de red, VPN o acceso a Supabase?

### Estrategia de Datos de Prueba
**Origen:** `.context/infrastructure/test-data-strategy.md`

* ¿Se recuperó UAT u otro entorno aislado? ¿Se alimenta exclusivamente con datos sintéticos?
* ¿Quién puede otorgar a QA acceso autorizado y de mínimo privilegio a una base segura? La respuesta actual es que QA no tiene acceso directo.
* ¿Hay usuarios fijos de prueba? ¿Qué roles deben cubrir y dónde se administran sus credenciales sin exponerlas?
* ¿Cuál es el proceso aprobado para crear, limpiar y restablecer datos tras una prueba?
* ¿Se corrigió la anonimización de `professionals` y se regeneran slugs ficticios?
* ¿Qué controles evitan que las pruebas envíen correos o creen turnos reales?

## Fase 4 — Especificaciones (Refinamiento del Backlog)

**Origen:** `.context/PBI/epic-tree.md` y archivos `story.md` refinados el 23/12/2026 (`SCRUM-1` a `SCRUM-23`).

### Epic SCRUM-1 — Cuenta y acceso del profesional

* **[SCRUM-1 / SCRUM-2]** ¿Qué dominios de correo rechaza actualmente Supabase Auth o la aplicación (como `@example.com` en el ticket `#15`) y cuál es el texto de error esperado?
* **[SCRUM-1 / SCRUM-2]** ¿Sigue existiendo un asistente de configuración inicial tras el registro o el usuario aterriza directamente en el panel?
* **[SCRUM-1 / SCRUM-2]** ¿Qué reglas exactas de validación de nombre, correo y contraseña están vigentes hoy en la aplicación frente al borrador v0.3?
* **[SCRUM-1 / SCRUM-2]** ¿Se requiere confirmación de correo electrónico antes de poder operar o el inicio de sesión es inmediato al registrarse?
* **[SCRUM-1 / SCRUM-3]** ¿Sigue abierto y reproducible el ticket `#69` (acceso al panel sin contraseña después de cerrar sesión)?
* **[SCRUM-1 / SCRUM-3]** ¿Debe bloquearse temporalmente la cuenta o aplicarse rate limiting ante intentos fallidos repetidos de login (`TBD` en v0.3 §3.3)?
* **[SCRUM-1 / SCRUM-3]** ¿Cuál es la política formal de expiración de sesión por inactividad y revocación de tokens en el servidor al cerrar sesión?
* **[SCRUM-1 / SCRUM-4]** ¿Cuál es el mensaje exacto y la pantalla esperada cuando el enlace de recuperación venció (> 1 hora) o ya fue utilizado?
* **[SCRUM-1 / SCRUM-4]** Al usar flujo PKCE, ¿funciona el enlace de recuperación si el profesional lo solicita en la computadora y lo abre desde el celular (o viceversa)?
* **[SCRUM-1 / SCRUM-4]** ¿Por qué un tercio del soporte corresponde a «olvidé mi contraseña» (entregabilidad/spam, vencimiento o fricción en el flujo)?
* **[SCRUM-1 / SCRUM-4]** ¿Se invalidan automáticamente las sesiones activas previas al cambiar la contraseña?
* **[SCRUM-1 / SCRUM-5]** ¿Ya se implementó la visualización de la URL pública en el panel desde mayo de 2026 o sigue faltando (`#38`, `#44`)?
* **[SCRUM-1 / SCRUM-5]** ¿En qué ubicación exacta del panel debe mostrarse la URL pública y cuál es el feedback visual esperado al copiarla?
* **[SCRUM-1 / SCRUM-5]** ¿Podrá el profesional editar o personalizar su `slug` desde configuración o será siempre inmutable tras el registro?
* **[SCRUM-1 / SCRUM-5]** ¿Cuándo se apuntará el dominio `cita.ai` para que el enlace mostrado en el panel use el dominio propio?

### Epic SCRUM-6 — Disponibilidad, agenda y gestión de turnos

* **[SCRUM-6 / SCRUM-10]** ¿Debe restringirse `appointment_duration_minutes` a múltiplos de 5 o 15 minutos, o seguir aceptando cualquier entero positivo (`TBD` en v0.3 §4.2)?
* **[SCRUM-6 / SCRUM-10]** ¿Qué ocurre con turnos futuros ya confirmados si el profesional reduce su franja horaria o cambia la duración estándar?
* **[SCRUM-6 / SCRUM-10]** ¿Qué mensaje preventivo o de confirmación debe mostrar la UI para evitar que el profesional pierda días configurados al sobrescribir la disponibilidad?
* **[SCRUM-6 / SCRUM-10]** ¿Se requerirá soporte para horarios que cruzan la medianoche o queda descartado?
* **[SCRUM-6 / SCRUM-11]** *(Bloqueador de estimación)* ¿Qué debe ocurrir cuando un profesional bloquea fechas que ya tienen turnos confirmados (`#52`, `#58`): impedir el bloqueo, cancelarlos en lote notificando a los clientes, o permitirlo mostrando un listado de turnos afectados?
* **[SCRUM-6 / SCRUM-11]** ¿Se debe habilitar y mostrar el campo `time_blocks.reason` en el panel del profesional?
* **[SCRUM-6 / SCRUM-11]** ¿Se permite crear bloqueos en fechas pasadas o solapados entre sí, y cómo se validan rangos de días completos?
* **[SCRUM-6 / SCRUM-12]** ¿Qué vistas de agenda deben soportarse (solo diaria como reporta `#57`, semanal o mensual)?
* **[SCRUM-6 / SCRUM-12]** ¿Se incorporará un estado *No se presentó* (*no-show*, pedido en `#71` y `TBD` en v0.3 §9)?
* **[SCRUM-6 / SCRUM-12]** ¿Cómo deben filtrarse o mostrarse los turnos cancelados y pasados en el panel?
* **[SCRUM-6 / SCRUM-12]** ¿Existe o debe existir una funcionalidad de carga manual de turnos por parte del profesional (mencionada en la transcripción `00:03:16`, sin endpoint documentado)?
* **[SCRUM-6 / SCRUM-13]** ¿Debe el profesional indicar un motivo al cancelar un turno y mostrarse dicho motivo en el correo al cliente (`TBD` en v0.3 §6.3)?
* **[SCRUM-6 / SCRUM-13]** ¿Se requiere un diálogo de confirmación antes de ejecutar la cancelación desde el panel para evitar cancelaciones accidentales?
* **[SCRUM-6 / SCRUM-13]** ¿Existe alguna ventana mínima de aviso para que el profesional cancele un turno o puede hacerlo hasta el momento de inicio?

### Epic SCRUM-7 — Página pública y auto-reserva del cliente

* **[SCRUM-7 / SCRUM-14]** ¿Cuál debe ser la anticipación máxima permitida para reservar a futuro (`TBD` en v0.3 §5.2 y ticket `#63`)?
* **[SCRUM-7 / SCRUM-14]** ¿Qué matriz de navegadores, sistemas operativos y resoluciones móviles debe garantizarse?
* **[SCRUM-7 / SCRUM-14]** ¿Qué pantalla y mensaje exactos deben mostrarse cuando el `slug` no existe o cuando el profesional aún no configuró disponibilidad?
* **[SCRUM-7 / SCRUM-14]** ¿Se debe mostrar explícitamente la zona horaria en la que se presentan los slots en la página pública?
* **[SCRUM-7 / SCRUM-15]** ¿Cuáles son las reglas exactas de validación (longitudes, caracteres permitidos) y mensajes de error del formulario público de reserva?
* **[SCRUM-7 / SCRUM-15]** ¿Cómo debe manejarse cuando una persona reserva para otra (p. ej., madre/padre para un hijo, entrevista #6 y ticket `#40`), dado que solo se pide nombre y correo y `clients.email` es único global?
* **[SCRUM-7 / SCRUM-15]** ¿Qué ocurre si un correo ya registrado en `clients` vuelve a reservar ingresando un nombre diferente: se mantiene el nombre original o se sobrescribe globalmente?
* **[SCRUM-7 / SCRUM-15]** ¿Se agregará protección contra envíos duplicados (doble clic) y rate limiting en `POST /api/public/appointments`?
* **[SCRUM-7 / SCRUM-16]** ¿Cuál fue la causa real del primer caso de turno duplicado (`#33`, donde uno se cargó a mano y otro por enlace)?
* **[SCRUM-7 / SCRUM-16]** ¿Cuándo se implementará una transacción atómica o restricción de exclusión en PostgreSQL para cerrar completamente la ventana de carrera en `POST /api/public/appointments`?
* **[SCRUM-7 / SCRUM-16]** ¿Cómo se almacena y selecciona la zona horaria del profesional (campo de configuración, detección del navegador o fija)?
* **[SCRUM-7 / SCRUM-16]** ¿Qué código HTTP y formato de respuesta debe devolver `POST /api/public/appointments` ante colisión de concurrencia?

### Epic SCRUM-8 — Cancelación pública y notificaciones por correo

* **[SCRUM-8 / SCRUM-17]** ¿Se definirá una ventana mínima para cancelar (p. ej., 2 o 24 horas antes, o configurable por profesional), o seguirá abierto hasta el minuto previo?
* **[SCRUM-8 / SCRUM-17]** ¿Qué mecanismo de autorización seguro (token firmado/opaco, UUID con verificación adicional) protege hoy `POST /api/public/appointments/[id]/cancel` dado el uso de *service role*?
* **[SCRUM-8 / SCRUM-17]** ¿El enlace de cancelación requiere confirmación explícita en pantalla o cancela automáticamente al hacer `GET` (riesgo ante previsualizadores de correo)?
* **[SCRUM-8 / SCRUM-17]** ¿Cuál es el mensaje exacto que debe ver el cliente ante un turno pasado, ya cancelado o con enlace inválido?
* **[SCRUM-8 / SCRUM-18]** ¿Qué proveedor de correo está efectivamente activo hoy en producción (SendGrid, Supabase o Resend) y cuándo se verificará un dominio propio para resolver el spam (`#66`)?
* **[SCRUM-8 / SCRUM-18]** Si el servicio de correo falla durante el envío síncrono de `POST /api/public/appointments`, ¿el turno queda confirmado sin enlace de cancelación, se revierte la reserva o se reintenta en segundo plano?
* **[SCRUM-8 / SCRUM-18]** ¿Cuándo se migrará el envío de correos a un proceso asíncrono para no penalizar la latencia de la reserva?
* **[SCRUM-8 / SCRUM-18]** ¿Qué campos exactos (zona horaria, modalidad, nombre del profesional) deben incluirse obligatoriamente en el correo de confirmación?
* **[SCRUM-8 / SCRUM-19]** ¿Debe enviarse también un correo de confirmación de cancelación a la parte que canceló, o mantenerse únicamente para la contraparte?
* **[SCRUM-8 / SCRUM-19]** ¿Cuándo se verificará un dominio propio de correo para evitar que los avisos de cancelación caigan en spam (`#55`)?
* **[SCRUM-8 / SCRUM-19]** Si falla el envío del correo de cancelación, ¿la cancelación del turno se mantiene aplicada y existe algún reintento o alerta?
* **[SCRUM-8 / SCRUM-19]** ¿Se reconsiderará incorporar el recordatorio del día anterior en una iniciativa o release posterior?

### Epic SCRUM-9 — Gestión de clientes y límite del plan gratuito

* **[SCRUM-9 / SCRUM-20]** ¿Cómo se asocia en la base de datos un cliente cargado manualmente sin turnos en `appointments`, y cómo garantiza RLS que `GET /api/clients` no exponga clientes de otros profesionales?
* **[SCRUM-9 / SCRUM-20]** ¿Un cliente cargado manualmente sin reservas cuenta inmediatamente dentro de los 10 clientes únicos del plan gratuito?
* **[SCRUM-9 / SCRUM-20]** ¿Cuál es el endpoint exacto, los campos y las validaciones de la carga manual de clientes?
* **[SCRUM-9 / SCRUM-20]** ¿Puede el profesional editar o eliminar un cliente de su listado, y eso liberaría cupo del límite de 10 clientes?
* **[SCRUM-9 / SCRUM-21]** Si el único turno de un cliente nuevo se cancela (`cancelled`), ¿ese cliente sigue ocupando uno de los 10 cupos del plan gratuito o libera el cupo?
* **[SCRUM-9 / SCRUM-21]** ¿El conteo de correos electrónicos es insensible a mayúsculas/minúsculas y espacios laterales?
* **[SCRUM-9 / SCRUM-21]** ¿Qué ocurre si dos clientes nuevos (#10 y #11) reservan en el mismo instante sin transacción atómica: podrían quedar 11 clientes únicos?
* **[SCRUM-9 / SCRUM-21]** ¿Cuándo se agregará el índice en base de datos para la consulta de conteo de clientes únicos y el campo `plan_tier` activo?
* **[SCRUM-9 / SCRUM-22]** ¿Se actualizará el texto del mensaje mostrado al cliente `#11` para evitar la confusión reportada en `#61` (y se mostrará algún dato de contacto del profesional)?
* **[SCRUM-9 / SCRUM-22]** ¿Se notificará al profesional en tiempo real cuando un cliente `#11` es bloqueado para que no pierda la oportunidad de negocio (`#61`)?
* **[SCRUM-9 / SCRUM-22]** ¿Se reemplazará el `alert` nativo por un componente visual claro integrado en el formulario de reserva?
* **[SCRUM-9 / SCRUM-23]** ¿Cuál es la etiqueta definitiva del botón del banner en producción y coincide con «Más información sobre el Plan Pro» (`05-hilo-mail-cambio-de-alcance.md`)?
* **[SCRUM-9 / SCRUM-23]** ¿Qué mensaje o pantalla debe ver el profesional al hacer clic en el botón y dónde se registra ese clic para medir la hipótesis de conversión (> 15 %)?
* **[SCRUM-9 / SCRUM-23]** ¿El correo celebratorio se dispara al registrarse el cliente `#10` o recién cuando el cliente `#11` es bloqueado (`#61`)?
* **[SCRUM-9 / SCRUM-23]** ¿Cuál será el precio, contenido y modelo de cobro del futuro Plan Pro?

## Fase 5 — Shift-Left Testing (Exploración en vivo e Inspección Estática)

**Origen:** reportes `.context/testing/inspections/inspeccion-SCRUM-*.md` y exploración con Playwright sobre `https://cita-ai.vercel.app/` el 23/12/2026.

* **[SCRUM-1 / SCRUM-3]** Confirmado en Producción que al pulsar `"Salir"` no redirige a `/login` y mantiene citas visibles en pantalla, y navegar directo a `/dashboard` sin sesión tampoco redirige (`#69`). ¿Cuál es la prioridad de corrección y se aprueba exigir HTTP `401` en `/api/*` privados y atributos `HttpOnly` + `Secure` + `SameSite`?
* **[SCRUM-1 / SCRUM-3]** ¿Cuál es el texto oficial de error de login (`"Email o contraseña incorrectos"` de v0.3 vs. `"Email o contraseña inválidos."` observado) y qué debe informarse si la cuenta aún no confirmó su correo de Supabase Auth?
* **[SCRUM-1 / SCRUM-5]** ¿Es intencional asignar siempre un sufijo numérico aleatorio al `slug` (se observó `-147` para un nombre único) en lugar de sufijos incrementales `-2`, `-3` solo ante colisión (v0.3 §3.4)?
* **[SCRUM-1 / SCRUM-5]** ¿Debe retirarse o condicionarse la leyenda `"Profesional verificado"` y `"Atención Online / Presencial"` que hoy aparece de forma fija en el perfil público de cuentas descartables recién creadas?
* **[SCRUM-1 / SCRUM-5]** ¿Cuál es el fallback esperado si el navegador bloquea el acceso a `navigator.clipboard` al pulsar `"Copiar enlace"`?
* **[SCRUM-6 / SCRUM-11]** Confirmado en Producción que crear un bloqueo sobre un turno confirmado (`10:00`) se guarda en silencio y deja el turno confirmado en `"Próximas Citas"` (`#52`, `#58`). ¿Qué opción de negocio aprueba Producto para desbloquear esta historia?
* **[SCRUM-6 / SCRUM-11]** Dado que `Motivo (Opcional)` sí está activo en UI (contradiciendo `04-notas-tecnicas.md`), ¿cuál es su longitud máxima y se reemplazará el `window.confirm` nativo al eliminar por un modal integrado?
* **[SCRUM-8 / SCRUM-17]** **Crítico:** tras una reserva real (`201`), no llegó ningún correo de confirmación ni enlace de cancelación a Mailinator tras >18 minutos (ni aviso al profesional). ¿Cuál es la causa en Producción (restricción de dominio de prueba de Resend, credencial o error silencioso) y cuál es la ruta/token real de cancelación pública?
* **[SCRUM-8 / SCRUM-17]** ¿El enlace de cancelación pública exige confirmación en dos pasos (`GET` muestra detalle + botón `POST` cancela) para evitar cancelaciones accidentales por previsualizadores de correo?
* **[SCRUM-9 / SCRUM-23]** ¿Deben mantenerse o retirarse las tarjetas `"Clientes Totales"` e `"Ingresos Mes"` (`-- / En desarrollo`) observadas en `/dashboard`, dado que pagos y reportes están fuera de alcance en `prd.md` §1?
* **[SCRUM-9 / SCRUM-23]** ¿Se mostrará un indicador de cupo (`X/10`) antes de llegar al límite, y cuándo habrá un entorno aislado (UAT) para verificar el límite de 10 clientes sin carga masiva en Producción?

## Fase 6 — Documentación en vivo y Testing Exploratorio (24/12/2026)

**Origen:** exploración con `documentar-historia` sobre `SCRUM-4`, `SCRUM-10`, `SCRUM-12`, `SCRUM-13`, `SCRUM-14` y `SCRUM-20`, más sesión exploratoria UI de `SCRUM-11` (`session-2026-12-24-bloqueos-horarios.md`).

* **[SCRUM-1 / SCRUM-4]** ¿Debe conservarse el texto actual de confirmación en `/forgot-password` (`"Si <correo> está registrado..."`) y eliminarse el enlace redundante (`"Volver al Login"` + `"Volver al inicio de sesión"`)?
* **[SCRUM-6 / SCRUM-10]** ¿Es definitiva la lista cerrada de duraciones (`15, 30, 45, 60, 90, 120` min) o debe permitirse `50 minutos` (como pidieron los psicólogos en entrevistas)?
* **[SCRUM-6 / SCRUM-10]** ¿Debe precargarse un intervalo horario por defecto al activar un día inactivo en `"Horario Semanal Recurrente"` y mostrarse un aviso antes de sobrescribir toda la disponibilidad semanal?
* **[SCRUM-6 / SCRUM-11]** Confirmado que el sistema permite crear bloqueos en fechas pasadas (`SCRUM-24`) y sin límite de longitud en `Motivo (Opcional)` provocando desborde severo de layout (`SCRUM-25`). ¿Qué límite de caracteres y regla de fechas pasadas aprueba Producto?
* **[SCRUM-6 / SCRUM-12 y SCRUM-13]** Tras cancelar el único turno futuro (`POST /api/appointments/[id]/cancel` → `200`), `"Próximas Citas"` pasó a `"No tienes citas próximas"` pero los KPI `"Citas Hoy: 1"` y `"Próxima Cita: 10:00"` permanecieron sin actualizarse. ¿Se confirma como defecto de filtrado/refresco?
* **[SCRUM-6 / SCRUM-13]** Confirmado el 24/12/2026 que la cancelación desde el panel tampoco entrega correo de aviso al cliente en Mailinator (`qa-cliente-20261223@mailinator.com`). ¿Qué impide la entrega de correos transaccionales desde Producción?
* **[SCRUM-7 / SCRUM-14]** Confirmado en vivo que `/<slug>` usa un selector de fecha individual (no calendario semanal), no tiene límite máximo futuro (`#63`: ofrece slots en `2027-12-23`) y `GET /api/public/availability` devuelve 8 slots disponibles para una fecha pasada (`2025-12-18`, incumpliendo `RN-03`). ¿Cuándo se aplicará validación backend de fechas pasadas y horizonte máximo?
* **[SCRUM-7 / SCRUM-14]** ¿Se reemplazará la pantalla `404` genérica de Next.js en inglés (`"404 This page could not be found."`) por una pantalla en español para `slug` inexistente?
* **[SCRUM-9 / SCRUM-20]** Confirmado en `/dashboard/clients` que el botón `"+ Nuevo Cliente"` se muestra habilitado pero no ejecuta ninguna acción al hacer clic. ¿La carga manual de clientes quedó en desarrollo, fue deshabilitada o es una regresión respecto de `#50`?
* **[SCRUM-1 / SCRUM-2]** Confirmado en vivo el ticket `#15`: registrar `qa-test-20261224@example.com` devuelve `400` y expone el mensaje crudo en inglés `Email address "..." is invalid`. Además, `"Esta dirección de email ya está en uso."` no incluye enlace a `/forgot-password` y el cliente consulta `GET .../rest/v1/professionals?select=id&slug=eq.<slug>` sin sesión antes de registrar. ¿Se traducirá el error, se agregará el enlace y se revisará la consulta pública de slugs?
* **[SCRUM-7 / SCRUM-15]** Los campos `"Nombre Completo"` y `"Correo Electrónico"` en `/<slug>` no tienen límite `maxLength` (`-1`). ¿Qué límites de longitud y validación de fecha pasada en `POST /api/public/appointments` (`RN-03`) se implementarán?
* **[SCRUM-7 / SCRUM-16]** **Crítico:** al consultar `/qa-curso-eco-2026-147` desde `America/Mexico_City` (`UTC-6`) instantes después de reservar `14:00` (`17:00Z`), `GET /api/public/availability` mostró etiquetas fijas en `UTC-3` sin leyenda de huso horario **y volvió a listar `14:00` ya reservado como disponible** (posible caché Edge/Next.js). ¿Se deshabilitará caché (`no-store`) y se convertirá o explicitará la zona horaria?




