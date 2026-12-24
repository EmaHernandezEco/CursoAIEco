# Story: Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé
**ID:** SCRUM-4
**Epic:** SCRUM-1
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Solo requiere una cuenta registrada; es independiente de agenda, reservas y plan gratuito. |
| Negociable | Sí | El diseño de pantalla y plantilla de correo pueden ajustarse respetando la no enumeración y el vencimiento del token. |
| Valiosa | Sí | Es un tercio del total de consultas a soporte (`06-tickets-soporte-resumen.md`). |
| Estimable | Parcial | No están especificados los mensajes exactos para enlace vencido, reutilizado o error de formato de nueva clave. |
| Pequeña | Sí | Cubre solicitud de enlace, validación del token PKCE y cambio de contraseña. |
| Testeable | Sí | Verificable con casilla descartable (Mailinator) controlando correo existente, inexistente y reutilización de enlace. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Solicitud y restablecimiento exitoso de contraseña (Happy Path)
**Given** que existe una cuenta profesional registrada con correo `"profesional@dominio-valido.com"`
**When** el profesional solicita recuperar contraseña ingresando `"profesional@dominio-valido.com"`
**Then** el sistema muestra el mensaje `"Si el email existe en nuestro sistema, recibirás un enlace para recuperar tu contraseña"`
**And** envía un correo con un enlace de un solo uso (flujo PKCE) válido por 1 hora
**When** el profesional abre ese enlace antes de 1 hora e ingresa una nueva contraseña válida (mínimo 8 caracteres, al menos una mayúscula y un número)
**Then** el sistema actualiza la contraseña, invalida el token utilizado y permite iniciar sesión con la nueva clave

### Escenario 2: Solicitud con correo no registrado sin enumeración de cuentas (Regla de Negocio)
**Given** que no existe ninguna cuenta registrada con el correo `"noexiste@dominio-valido.com"`
**When** un usuario solicita recuperar contraseña ingresando `"noexiste@dominio-valido.com"`
**Then** el sistema muestra exactamente el mismo mensaje `"Si el email existe en nuestro sistema, recibirás un enlace para recuperar tu contraseña"`
**And** no envía ningún correo de recuperación ni revela que la cuenta no existe

### Escenario 3: Intento de usar un enlace vencido o ya utilizado (Caso Borde)
**Given** que el profesional recibió un enlace de recuperación de contraseña
**When** intenta abrirlo después de transcurrida 1 hora desde su emisión, o vuelve a abrirlo después de haber restablecido la contraseña exitosamente
**Then** el sistema rechaza el cambio de contraseña
**And** muestra un mensaje informando que el enlace venció o ya fue utilizado, ofreciendo solicitar uno nuevo

### Escenario 4: Nueva contraseña que no cumple los requisitos mínimos (Caso Borde)
**Given** que el profesional abrió un enlace de recuperación vigente
**When** intenta guardar una contraseña de menos de 8 caracteres, sin mayúscula o sin número
**Then** el sistema impide guardar el cambio y muestra el mensaje de validación correspondiente sin invalidar indebidamente el flujo

## Notas de QA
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
| Mensajes exactos ante enlace vencido/reutilizado y confirmación al cambiar la contraseña | **Hipótesis** — ningún documento los especifica |

## Contradicciones detectadas
* **Proveedor de envío de correo de recuperación:** `05-hilo-mail-cambio-de-alcance.md` (28/02/2026) indica que los correos de producto pasaron a Resend mientras Supabase Auth seguiría enviando los de autenticación (confirmar cuenta, resetear contraseña), pero no se verificó la configuración activa actual.

## Preguntas abiertas
* ¿Cuál es el mensaje exacto y la pantalla esperada cuando el enlace de recuperación venció (> 1 hora) o ya fue utilizado?
* Al usar flujo PKCE, ¿funciona el enlace de recuperación si el profesional lo solicita en la computadora y lo abre desde el celular (o viceversa)?
* ¿Por qué un tercio del soporte corresponde a «olvidé mi contraseña» (problemas de entregabilidad/spam, vencimiento o fricción en el flujo)?
* ¿Se invalidan automáticamente las sesiones activas previas al cambiar la contraseña?
