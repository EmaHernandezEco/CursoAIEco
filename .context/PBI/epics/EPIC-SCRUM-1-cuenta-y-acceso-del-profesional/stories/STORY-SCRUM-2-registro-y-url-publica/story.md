# Story: Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas
**ID:** SCRUM-2
**Epic:** SCRUM-1
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 24/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Es la historia base del ciclo de vida del profesional; no depende de otras historias. |
| Negociable | Sí | La UI del formulario y textos exactos admiten ajuste siempre que se definan las reglas de validación, confirmación de correo y generación de `slug`. |
| Valiosa | Sí | Habilita el autoservicio y la promesa de puesta en marcha en menos de 5 minutos. |
| Estimable | Parcial | Se verificó en vivo el formulario de registro, validaciones de clave corta, email existente y rechazo de `@example.com` (`#15`); persisten contradicciones con v0.3 (confirmación de correo vs. auto-login, sufijo aleatorio vs. incremental, mensaje crudo en inglés para `#15` y falta de enlace a recuperación ante email existente). |
| Pequeña | Sí | Abarca el alta de cuenta, generación de `slug` y flujo de confirmación inicial. |
| Testeable | Sí | Cada escenario (campos vacíos, clave <8, email existente, dominio rechazado y alta exitosa) es verificable con casilla descartable. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Registro exitoso con generación automática de `slug` y confirmación (Happy Path)
**Given** que el usuario accede a `/login`, pulsa `"Regístrate gratis"` y no tiene sesión activa
**And** el correo `"laura.fernandez@dominio-valido.com"` no está registrado
**When** completa `"Nombre Completo"`, `"Correo Electrónico"` y `"Contraseña"` válida (al menos 8 caracteres; exigencia de mayúscula y número a confirmar frente a v0.3) y pulsa `"Registrarse"`
**Then** el sistema crea la cuenta en `auth.users` y el registro asociado en `professionals` con un `slug` único
**And** *[PENDIENTE DE CONFIRMAR]* muestra confirmación de registro y requiere verificación por correo electrónico (`Confirm Your Signup` de Supabase Auth) o inicia sesión automáticamente según decida Producto *(hoy en Producción exige confirmar el correo mediante alerta nativa y no hace auto-login)*

### Escenario 2: Generación de `slug` único y manejo de colisiones (Regla de Negocio)
**Given** que el profesional se registra con un nombre dado
**When** el sistema consulta disponibilidad del `slug` y genera la URL pública bajo `https://cita-ai.vercel.app/<slug>`
**Then** garantiza unicidad global del `slug` *(regla exacta pendiente de definir: sufijo incremental `-2`/`-3` solo ante colisión según v0.3 §3.4 vs. sufijo numérico aleatorio observado en `SCRUM-5`)*

### Escenario 3: Registro fallido por correo ya registrado (Caso Borde)
**Given** que ya existe una cuenta registrada con el correo `"qa-eco-20261223@mailinator.com"`
**When** un usuario intenta registrarse nuevamente con ese correo
**Then** el sistema impide crear una cuenta duplicada y muestra el mensaje `"Esta dirección de email ya está en uso."` *(en Producción hoy NO muestra enlace directo a `/forgot-password`, a diferencia de v0.3 §3.1)*

### Escenario 4: Validación de contraseña corta y campos obligatorios vacíos (Caso Borde)
**Given** que el usuario está en el formulario `"Crea tu cuenta profesional"`
**When** envía campos obligatorios vacíos o una contraseña de menos de 8 caracteres (p. ej., `"12345"`)
**Then** ante campos vacíos la validación nativa frena el envío sin llamar a Supabase
**And** ante contraseña de menos de 8 caracteres rechaza en cliente mostrando `"La contraseña debe tener al menos 8 caracteres."`

### Escenario 5: Rechazo de dominio de correo no permitido por Supabase Auth (Caso Borde — Ticket #15)
**Given** que el usuario ingresa un correo de un dominio rechazado (p. ej., `"qa-test-20261224@example.com"`)
**When** pulsa `"Registrarse"` y `POST .../auth/v1/signup` devuelve HTTP `400`
**Then** el sistema impide crear la cuenta y muestra un mensaje traducido y claro en español explicando que el correo/dominio no es admitido *(hoy Producción expone el error crudo de Supabase en inglés: `Email address "qa-test-20261224@example.com" is invalid`)*

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Al pulsar `"Regístrate gratis"` en `/login`, cambia al formulario `"Crea tu cuenta profesional"` con campos obligatorios `"Nombre Completo"` (`Ej: Dr. Juan Pérez`), `"Correo Electrónico"`, `"Contraseña"`, botón `"Registrarse"` y enlace `"¿Ya tienes una cuenta? Inicia Sesión"` | `evidence/2026-12-24-registro-pantalla-inicial.png` | Coincide con los 3 campos de `03-especificacion-funcional-v0.3.md` §3.1; **ningún documento especificaba** que registro y login conviven alternando en `/login` |
| Al enviar el formulario vacío, el navegador frena el envío en `"Nombre Completo"` sin realizar peticiones HTTP | `evidence/2026-12-24-registro-validacion-vacio.png` | **Nada: ningún documento mencionaba** el comportamiento de validación de campos vacíos |
| Al ingresar contraseña de 5 caracteres (`"12345"`), rechaza en cliente (`0` llamadas HTTP) mostrando el mensaje literal `"La contraseña debe tener al menos 8 caracteres."` | `evidence/2026-12-24-registro-contrasena-corta.png` | `03-especificacion-funcional-v0.3.md` §3.1 exigía `"La contraseña es muy corta"` además de mayúscula y número; en vivo valida longitud mínima de 8 caracteres en cliente con texto distinto |
| Al intentar registrar el correo existente `qa-eco-20261223@mailinator.com`, realiza `GET .../rest/v1/professionals?select=id&slug=eq.qa-existente` (`200`) y `POST .../auth/v1/signup` (`200`), y muestra `"Esta dirección de email ya está en uso."` **sin incluir enlace a recuperación de contraseña** | `evidence/2026-12-24-registro-email-existente.png` | **Difiere** de `03-especificacion-funcional-v0.3.md` §3.1 (`"El email ya está en uso"` + enlace a recuperación); además expone consulta directa de `slug` a `rest/v1/professionals` desde el cliente |
| Al intentar registrar `qa-test-20261224@example.com`, `POST .../auth/v1/signup` devuelve HTTP `400` y la UI muestra en rojo el texto crudo en inglés de Supabase: `Email address "qa-test-20261224@example.com" is invalid` | `evidence/2026-12-24-registro-dominio-example.png` | Confirma en vivo `06-tickets-soporte-resumen.md` · `#15` (error sin traducción ni explicación útil ante dominios rechazados por Supabase Auth) |

## Notas de QA
* **Sin creación de cuentas adicionales:** esta exploración validó exclusivamente reglas de rechazo sin crear nuevas cuentas en Producción (el alta real con confirmación de correo y sufijo `-147` ya había sido observada el 23/12/2026 al crear la cuenta descartable `qa-eco-20261223@mailinator.com`).
* **Pendiente por verificar:** exigencia real de mayúscula/número en contraseñas de ≥8 caracteres (p. ej. `"abcdefgh"`), límites máximos de nombre (>100) y correo (>254), y recepción de correo de bienvenida aparte del `Confirm Your Signup` de Supabase.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Autoservicio del profesional y promesa de puesta en marcha en < 5 minutos | `.context/architecture/prd.md` · §3 Feature 1 |
| Campos, longitudes máximas (100 / 254), política de contraseña (≥ 8, 1 mayúscula, 1 número), login automático, redirección, correo de bienvenida y mensajes `"El email ya está en uso"` / `"La contraseña es muy corta"` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.1 (borrador histórico) |
| Normalización de `slug` (minúsculas, sin acentos, guiones) y sufijos incrementales globales (`-2`, `-3`) | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.4 |
| Trigger de creación en `professionals` extendiendo `auth.users` y correo de bienvenida | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `tablas`, `mails` |
| URL efectiva `https://cita-ai.vercel.app/<slug>` y registro sin distinción de rol | `.context/Confluence-corporativo/documentacion para QA/nota-ambientes-y-accesos.md` · `la direccion`, `como entrar` |
| Rechazo de correos de prueba (`@example.com`) con error genérico sin detalle | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #15 |
| Formulario `"Crea tu cuenta profesional"` dentro de `/login` con 3 campos obligatorios | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-registro-pantalla-inicial.png` |
| Freno de envío vacío en `"Nombre Completo"` sin peticiones HTTP | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-registro-validacion-vacio.png` |
| Validación en cliente `"La contraseña debe tener al menos 8 caracteres."` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-registro-contrasena-corta.png` |
| Mensaje `"Esta dirección de email ya está en uso."` sin enlace a recuperación y consulta previa de `slug` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-registro-email-existente.png` |
| Error HTTP `400` crudo en inglés `Email address "qa-test-20261224@example.com" is invalid` (`#15`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `evidence/2026-12-24-registro-dominio-example.png` |
| Mensaje traducido esperado para `#15`, reglas de complejidad de contraseña más allá de 8 caracteres y destino post-confirmación | **Hipótesis** — no hay documento reciente que los especifique |

## Contradicciones detectadas
* **Dominio de la URL pública:** `03-especificacion-funcional-v0.3.md` (§3.4) y `04-notas-tecnicas.md` usan `cita.ai/<slug>`; `nota-ambientes-y-accesos.md` y Producción usan `https://cita-ai.vercel.app/<slug>`.
* **Correo ya registrado y enlace de recuperación:** v0.3 §3.1 pedía `"El email ya está en uso"` junto a un enlace a recuperación de contraseña; Producción muestra `"Esta dirección de email ya está en uso."` sin enlace a `/forgot-password`.
* **Error ante dominios rechazados (`#15`):** Producción muestra el error en inglés de Supabase (`Email address "..." is invalid`) sin traducir ni orientar al usuario.
* **Confirmación de correo vs. auto-login y `slug`:** v0.3 §3.1/§3.4 especificaba auto-login inmediato y sufijos incrementales `-2`/`-3` solo ante colisión; en Producción se exige confirmar el correo y se observó sufijo aleatorio `-147` (`SCRUM-5`).

## Preguntas abiertas
* ¿Se traducirá y mejorará el mensaje de error ante dominios rechazados por Supabase Auth (`#15`)?
* ¿Debe añadirse un enlace directo a `/forgot-password` cuando el correo ya está registrado?
* ¿Se mantiene la confirmación obligatoria por correo de Supabase Auth (sin auto-login) o se volverá al ingreso inmediato?
* ¿La política de contraseña vigente exige solo ≥8 caracteres o también mayúscula y número como v0.3 §3.1?
* ¿Por qué el cliente realiza `GET .../rest/v1/professionals?select=id&slug=eq.<slug>` sin sesión antes de registrar (posible enumeración de slugs) y qué regla de sufijos es definitiva?
