# Story: Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas
**ID:** SCRUM-2
**Epic:** SCRUM-1
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Es la historia base del ciclo de vida del profesional; no depende de otras historias. |
| Negociable | Sí | La UI del formulario y el flujo exacto del asistente inicial admiten ajuste siempre que se cumplan las validaciones y la generación del `slug`. |
| Valiosa | Sí | Habilita el autoservicio y la promesa de puesta en marcha en menos de 5 minutos. |
| Estimable | Parcial | Faltan definiciones sobre dominios de correo rechazados (#15) y el destino exacto tras registrarse (asistente vs. panel). |
| Pequeña | Sí | Abarca un único flujo de alta con generación de `slug` y correo de bienvenida. |
| Testeable | Parcial | Los criterios de v0.3 son verificables, pero se desconoce el mensaje exacto ante correos rechazados y las reglas actuales de Supabase Auth. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Registro exitoso con generación automática de `slug` (Happy Path)
**Given** que el usuario accede a la pantalla de registro sin sesión activa
**And** el correo `"laura.fernandez@dominio-valido.com"` no está registrado y el `slug` `"laura-fernandez"` no existe en la plataforma
**When** completa nombre `"Laura Fernández"`, correo `"laura.fernandez@dominio-valido.com"` y contraseña válida de al menos 8 caracteres con mayúscula y número, y envía el formulario
**Then** el sistema crea la cuenta en `auth.users` y el registro asociado en `professionals` con `slug` `"laura-fernandez"`
**And** inicia sesión automáticamente y redirige a la configuración inicial o panel
**And** envía un correo de bienvenida al correo registrado

### Escenario 2: Colisión de `slug` global con sufijo numérico incremental (Regla de Negocio)
**Given** que ya existe un profesional en la plataforma con `slug` `"ana-perez"`
**When** una nueva profesional se registra con el nombre `"Ana Pérez"` y un correo no registrado
**Then** el sistema asigna automáticamente el `slug` `"ana-perez-2"` (incrementando `-3`, `-4`, etc. ante colisiones sucesivas)
**And** la URL pública resultante corresponde a `https://cita-ai.vercel.app/ana-perez-2`

### Escenario 3: Registro fallido por correo ya registrado (Caso Borde)
**Given** que ya existe una cuenta registrada con el correo `"carlos@dominio-valido.com"`
**When** un usuario intenta registrarse nuevamente con `"carlos@dominio-valido.com"`
**Then** el sistema rechaza el registro sin crear una cuenta duplicada
**And** muestra el mensaje `"El email ya está en uso"` junto con un enlace a la recuperación de contraseña

### Escenario 4: Validaciones de campos y rechazo de correo no permitido (Caso Borde)
**Given** que el usuario está en la pantalla de registro
**When** intenta enviar el formulario con nombre vacío o mayor a 100 caracteres, correo inválido o mayor a 254 caracteres, contraseña menor a 8 caracteres sin mayúscula o número, o un dominio rechazado por la plataforma (como `@example.com`)
**Then** el sistema impide crear la cuenta
**And** muestra un mensaje de error claro indicando el motivo de la validación fallida (p. ej., `"La contraseña es muy corta"` o el motivo del rechazo del correo)

## Notas de QA
* **Datos de prueba:** usar casillas descartables (p. ej. Mailinator) si se autoriza probar contra el ambiente real, sin tocar la cuenta de Fernando ni usar datos de personas reales.
* **Advertencia de entorno:** según `nota-ambientes-y-accesos.md`, Producción es el único ambiente confirmado en uso y los registros creados no se pueden revertir; confirmar entorno aislado antes de ejecutar pruebas.
* **Dependencias:** Supabase Auth, trigger que crea `professionals` y proveedor de correo para bienvenida.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Autoservicio del profesional y promesa de puesta en marcha en < 5 minutos | `.context/architecture/prd.md` · §3 Feature 1 |
| Campos, longitudes máximas (100 / 254), política de contraseña (≥ 8, 1 mayúscula, 1 número), login automático, redirección, correo de bienvenida y mensajes `"El email ya está en uso"` / `"La contraseña es muy corta"` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.1 (borrador histórico) |
| Normalización de `slug` (minúsculas, sin acentos, guiones) y sufijos incrementales globales (`-2`, `-3`) | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.4 |
| Trigger de creación en `professionals` extendiendo `auth.users` y correo de bienvenida | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `mails` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` y registro sin distinción de rol | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion`, `como entrar` |
| Rechazo de correos de prueba (`@example.com`) con error genérico sin detalle | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #15 |
| Texto exacto de error para dominios rechazados, nombre > 100 o correo > 254 caracteres, y destino exacto post-registro (wizard vs. panel) | **Hipótesis** — no hay documento reciente que los especifique |

## Contradicciones detectadas
* **Dominio de la URL pública:** `03-especificacion-funcional-v0.3.md` (§3.4) y `04-notas-tecnicas.md` usan `cita.ai/<slug>`; `nota-ambientes-y-accesos.md` (21/05/2026) aclara que `cita.ai` no está apuntado y que la dirección real es `https://cita-ai.vercel.app/<slug>`. Se tomó esta última.
* **Vigencia de las validaciones de v0.3:** `03-especificacion-funcional-v0.3.md` está marcada como desactualizada en `prd.md` y `transcripcion-reunion-2026-05-19.md`; sus reglas de longitud y contraseña deben verificarse contra la aplicación actual.

## Preguntas abiertas
* ¿Qué dominios de correo rechaza actualmente Supabase Auth o la aplicación (como `@example.com` en `#15`) y cuál es el texto de error esperado?
* ¿Sigue existiendo un asistente de configuración inicial tras el registro o el usuario aterriza directamente en el panel?
* ¿Qué reglas exactas de validación de nombre, correo y contraseña están vigentes hoy en la aplicación (frente al borrador v0.3)?
* ¿Se requiere confirmación de correo electrónico antes de poder operar o el inicio de sesión es inmediato al registrarse?
