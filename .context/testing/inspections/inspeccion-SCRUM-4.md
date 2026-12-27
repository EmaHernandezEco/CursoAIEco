# Reporte de Inspección de Requisitos: Recuperación de contraseña del profesional

**Historia:** SCRUM-4 (Epic SCRUM-1)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema (Análisis 5) | Escenario 2 cita `"Si el email existe en nuestro sistema..."` (v0.3 §3.3), mientras Producción muestra `"Si <correo> está registrado, recibirás un enlace para restablecer tu contraseña en unos minutos."` junto a dos enlaces redundantes (`"Volver al Login"` y `"Volver al inicio de sesión"`). | Alinear el texto oficial de confirmación con Producto y retirar el enlace duplicado de regreso al login. |
| 2 | Completitud / Ruta no verificada (Análisis 2 y 5) | La segunda mitad del flujo (`/api/auth/callback?next=/reset-password`, nueva contraseña, enlace vencido >1 h o reutilizado) no tiene textos especificados ni evidencia en vivo aún. | Verificar `/reset-password` con una cuenta descartable dedicada (sin alterar `.env`) y acordar los mensajes de enlace vencido/reutilizado. |
| 3 | Casos Borde — PKCE y sesiones (Análisis 2 y 6) | No se define el comportamiento si el enlace PKCE se abre en otro navegador/dispositivo (causa probable de que 1/3 del soporte sea contraseña olvidada) ni si cambiar la clave revoca sesiones activas previas. | Definir explícitamente soporte multi-dispositivo del enlace de recuperación y política de revocación de sesiones al cambiar contraseña. |
| 4 | Ambigüedad / Resiliencia (Análisis 1 y 2) | "En unos minutos" y "mensaje claro" no son medibles; además falta escenario ante rate limit (`429`) o fallo `500` de `supabase.co/auth/v1/recover`. | Añadir criterio para manejo de error `429`/timeout en solicitud de enlace (hipótesis a confirmar). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero recuperar mi contraseña mediante un enlace enviado a mi correo electrónico, para volver a acceder a mi cuenta si la olvidé

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Solicitud uniforme anti-enumeración en `/forgot-password`
**Given** que un usuario accede a `/forgot-password`
**When** ingresa cualquier correo de formato válido (registrado o no registrado) y pulsa `"Enviar enlace"`
**Then** el sistema invoca `POST .../auth/v1/recover` (`next=/reset-password`), muestra siempre la misma pantalla `"Email enviado"` con un único enlace de regreso al login sin revelar si la cuenta existe

### Escenario 2: Restablecimiento exitoso en `/reset-password`
**Given** que el profesional recibió un enlace vigente (< 1 hora)
**When** lo abre en `/reset-password` e ingresa una nueva contraseña que cumple la política vigente (mín. 8 caracteres; mayúscula/número a confirmar)
**Then** actualiza la contraseña, invalida el token de un solo uso y permite iniciar sesión con la nueva clave

### Escenario 3: Rechazo por correo vacío, enlace vencido/reutilizado o clave inválida
**Given** que el usuario envía correo vacío en `/forgot-password`, abre un enlace vencido/usado, o ingresa clave débil en `/reset-password`
**Then** el sistema bloquea la operación mostrando el mensaje correspondiente y ofrece solicitar un nuevo enlace en `/forgot-password`

### Escenario 4: Rate limit (`429`) o error de servicio (`500`) al solicitar recuperación
**Given** que Supabase Auth devuelve `429` o `500`
**When** el usuario solicita un enlace
**Then** el sistema informa el error temporal sin exponer detalles técnicos internos (hipótesis)
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — un tercio del soporte histórico corresponde a este flujo y `/reset-password` (PKCE + vencimiento) aún requiere verificación y definición de textos.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-4-recuperacion-de-contrasena/story.md` |
| Alcance cuenta del profesional y riesgo de correo | `.context/architecture/prd.md` · §3 Feature 1, §5 Correo |
| Pantalla `/forgot-password`, validación vacía, `POST .../auth/v1/recover` (`200`) y doble enlace de regreso | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-4-recuperacion-de-contrasena/evidence/2026-12-24-forgot-password-correo-inexistente.png` |
| Manejo de `429`/`500` y consolidación de enlace único de regreso | **Hipótesis** — propuesta QA |

## Contradicciones detectadas
* **Copy anti-enumeración:** v0.3 §3.3 vs. texto literal observado en Producción (`"Si <correo> está registrado..."` + dos enlaces redundantes).

## Preguntas abiertas
* ¿Funciona el enlace PKCE si se solicita en escritorio y se abre en móvil?
* ¿Se retirará el enlace duplicado (`"Volver al Login"` / `"Volver al inicio de sesión"`) y qué textos definitivos aplican en `/reset-password` ante token vencido o reutilizado?
* ¿Cambiar la contraseña revoca sesiones activas previas?
