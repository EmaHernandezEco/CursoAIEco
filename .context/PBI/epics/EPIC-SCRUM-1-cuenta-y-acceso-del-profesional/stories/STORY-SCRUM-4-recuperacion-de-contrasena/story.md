# Story: Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé
**ID:** SCRUM-4
**Epic:** SCRUM-1
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere una cuenta registrada; es independiente de agenda, reservas y plan gratuito. |
| Negociable | Sí | El texto de confirmación, la eliminación del enlace duplicado y el diseño de `/reset-password` son negociables siempre que se conserve la no enumeración y la vigencia de 1 hora. |
| Valiosa | Sí | Un tercio del volumen de soporte corresponde a contraseña olvidada (`06-tickets-soporte-resumen.md`). |
| Estimable | Parcial | Se verificó `/forgot-password` y la llamada a `supabase.co/auth/v1/recover`; faltan acordar el texto definitivo del mensaje de confirmación, retirar el enlace redundante y verificar `/reset-password` (enlace vencido/reutilizado). |
| Pequeña | Sí | Acotada al flujo completo de solicitud (`/forgot-password`), callback PKCE y restablecimiento (`/reset-password`). |
| Testeable | Sí | Cada escenario (envío vacío, correo inexistente, correo válido, enlace vencido/reutilizado y clave débil) es verificable con buzón descartable (Mailinator). |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Solicitud y restablecimiento exitoso de contraseña (Happy Path)
**Given** que existe una cuenta profesional registrada con correo `"profesional@dominio-valido.com"`
**When** el profesional navega a `/forgot-password`, ingresa `"profesional@dominio-valido.com"` en `"Tu Correo Electrónico"` y pulsa `"Enviar enlace"`
**Then** el sistema invoca `POST .../auth/v1/recover` con redirección a `/api/auth/callback?next=/reset-password` y muestra la pantalla de confirmación `"Email enviado"` sin revelar si el correo existe
**And** envía un correo con un enlace de un solo uso (flujo PKCE) válido por 1 hora
**When** el profesional abre ese enlace antes de 1 hora en `/reset-password` e ingresa una nueva contraseña válida (mínimo 8 caracteres, al menos una mayúscula y un número)
**Then** el sistema actualiza la contraseña, invalida el token utilizado y permite iniciar sesión con la nueva clave

### Escenario 2: Solicitud con correo no registrado sin enumeración de cuentas (Regla de Negocio)
**Given** que no existe ninguna cuenta registrada con el correo `"qa-noexiste-20261224@mailinator.com"`
**When** un usuario solicita recuperar contraseña en `/forgot-password` ingresando ese correo y pulsa `"Enviar enlace"`
**Then** el sistema devuelve una respuesta exitosa equivalente y muestra exactamente el mismo mensaje uniforme de confirmación *(hoy observado: `"Si <correo> está registrado, recibirás un enlace para restablecer tu contraseña en unos minutos."`; copy final y limpieza de enlaces duplicados pendientes de confirmar con Producto)*
**And** no envía ningún correo ni revela que la cuenta no existe

### Escenario 3: Rechazo de formulario con correo vacío o formato inválido (Caso Borde)
**Given** que el usuario se encuentra en `/forgot-password`
**When** pulsa `"Enviar enlace"` dejando el campo `"Tu Correo Electrónico"` vacío o con formato inválido
**Then** el formulario impide el envío sin disparar `POST .../auth/v1/recover` y muestra la validación de campo requerido/inválido (`"Completa este campo"` observado en cliente)

### Escenario 4: Intento de usar un enlace vencido o ya utilizado (Caso Borde)
**Given** que el profesional recibió un enlace de recuperación de contraseña
**When** intenta abrirlo después de transcurrida 1 hora desde su emisión, o vuelve a abrirlo tras haber completado el restablecimiento
**Then** el sistema rechaza el cambio de contraseña
**And** muestra un mensaje claro informando que el enlace venció o ya fue utilizado *(texto exacto pendiente de definir — Hipótesis)* y ofrece volver a solicitar uno nuevo en `/forgot-password`

### Escenario 5: Nueva contraseña en `/reset-password` que no cumple requisitos mínimos (Caso Borde)
**Given** que el profesional abrió un enlace de recuperación vigente en `/reset-password`
**When** intenta guardar una contraseña de menos de 8 caracteres, sin mayúscula o sin número
**Then** el sistema impide guardar el cambio y muestra el error de validación correspondiente sin invalidar el enlace vigente

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Desde `/login`, el enlace `"¿Olvidaste tu contraseña?"` navega a `/forgot-password`, donde se muestra `"CITA AI"`, `"Recuperación de contraseña"`, campo `"Tu Correo Electrónico"`, texto `"Te enviaremos un link seguro para cambiar tu clave."`, botón `"Enviar enlace"` y enlace `"Volver al inicio de sesión"` | `evidence/2026-12-24-forgot-password-pantalla-inicial.png` | `03-especificacion-funcional-v0.3.md` §3.3 describe el flujo de solicitud por correo; **ningún documento especificaba** la ruta `/forgot-password` ni estos textos exactos |
| Al pulsar `"Enviar enlace"` con el correo vacío, el navegador frena el envío con la validación nativa `"Completa este campo"` sin realizar llamadas HTTP | `evidence/2026-12-24-forgot-password-validacion-vacio.png` | **Nada: ningún documento mencionaba** la validación de campo vacío en recuperación |
| Al enviar el correo inexistente `qa-noexiste-20261224@mailinator.com`, dispara `POST .../auth/v1/recover?redirect_to=https://cita-ai.vercel.app/api/auth/callback?next=/reset-password` (HTTP `200`, `{}`) y muestra `"Email enviado"`, `"Si qa-noexiste-20261224@mailinator.com está registrado, recibirás un enlace para restablecer tu contraseña en unos minutos."` junto a dos enlaces apilados (`"Volver al Login"` y `"Volver al inicio de sesión"`) | `evidence/2026-12-24-forgot-password-correo-inexistente.png` | Coincide en el comportamiento anti-enumeración con `03-especificacion-funcional-v0.3.md` §3.3 y Supabase Auth (`04-notas-tecnicas.md` · `auth`), pero **difiere en el texto literal** (incluye el correo ingresado y muestra dos enlaces redundantes de regreso) |

## Notas de QA
* **Pendiente de verificar en vivo:** recepción real del correo de recuperación para una cuenta registrada, pantalla `/reset-password`, cambio efectivo de contraseña y comportamiento ante enlace vencido (>1 h) o reutilizado (no se ejecutó sobre `qa-eco-20261223@mailinator.com` para no alterar las credenciales activas de `.env`).
* **Entregabilidad de correos:** según `nota-ambientes-y-accesos.md` y `05-hilo-mail-cambio-de-alcance.md`, los correos salen desde un dominio de prueba y pueden llegar a spam; revisar correo no deseado durante la verificación.
* **Flujo PKCE:** validar que el enlace funcione en el mismo navegador y revisar qué ocurre si se abre desde otro dispositivo/navegador (limitación frecuente de PKCE).
* **Ambiente real:** evitar disparar solicitudes contra correos de usuarios reales.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Mensaje uniforme anti-enumeración y token de un solo uso con vencimiento a la hora | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.3 (borrador histórico) |
| Reglas de contraseña (mínimo 8 caracteres, al menos una mayúscula y un número) | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.1 |
| Implementación con Supabase Auth, vencimiento a la hora y flujo PKCE | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `auth` |
| Volumen real: consultas de contraseña olvidada son un tercio del soporte | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · encabezado; `transcripcion-reunion-2026-05-19.md` · `00:00:38` |
| Pantalla `/forgot-password` con campo `"Tu Correo Electrónico"` y botón `"Enviar enlace"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-forgot-password-pantalla-inicial.png` |
| Validación nativa `"Completa este campo"` al enviar correo vacío | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-forgot-password-validacion-vacio.png` |
| Llamada `POST .../auth/v1/recover` (`200`), mensaje anti-enumeración literal y enlaces redundantes `"Volver al Login"` / `"Volver al inicio de sesión"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-forgot-password-correo-inexistente.png` |
| Mensajes exactos ante enlace vencido/reutilizado, validación en `/reset-password` y limpieza del enlace duplicado | **Hipótesis** — ningún documento los especifica ni se observó `/reset-password` aún |

## Contradicciones detectadas
* **Texto del mensaje anti-enumeración:** `03-especificacion-funcional-v0.3.md` §3.3 indica `"Si el email existe en nuestro sistema, recibirás un enlace para recuperar tu contraseña"`, mientras Producción muestra `"Si <correo> está registrado, recibirás un enlace para restablecer tu contraseña en unos minutos."` junto a dos enlaces redundantes de regreso al login.
* **Proveedor de envío de correo de recuperación:** `05-hilo-mail-cambio-de-alcance.md` (28/02/2026) indica que los correos de producto pasaron a Resend mientras Supabase Auth seguiría enviando los de autenticación; en vivo se confirmó que el formulario invoca directamente `supabase.co/auth/v1/recover`, quedando pendiente validar la entrega real del correo de reset.

## Preguntas abiertas
* ¿Cuál es el mensaje exacto y la pantalla esperada cuando el enlace de recuperación venció (> 1 hora) o ya fue utilizado?
* ¿Debe conservarse el texto actual de confirmación en `/forgot-password` y eliminarse el enlace duplicado (`"Volver al Login"` vs. `"Volver al inicio de sesión"`)?
* Al usar flujo PKCE, ¿funciona el enlace de recuperación si el profesional lo solicita en la computadora y lo abre desde el celular (o viceversa)?
* ¿Por qué un tercio del soporte corresponde a «olvidé mi contraseña» (problemas de entregabilidad/spam, vencimiento o fricción en el flujo)?
* ¿Se invalidan automáticamente las sesiones activas previas al cambiar la contraseña?
