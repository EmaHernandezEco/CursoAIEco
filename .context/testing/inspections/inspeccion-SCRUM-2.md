# Reporte de Inspección de Requisitos: Registro de profesional y generación automática de URL pública

**Historia:** SCRUM-2 (Epic SCRUM-1)
**Fecha:** 24/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema (Análisis 5) | Escenario 1 y v0.3 §3.1 indican inicio de sesión automático tras registrarse, mientras Producción (23/12/2026) exige confirmación previa por correo (`Confirm Your Signup`) sin auto-login. | Confirmar con Producto si la verificación por correo es el comportamiento deseado y actualizar Escenario 1 de forma unívoca. |
| 2 | Contradice al sistema (Análisis 5) | Escenario 2 y v0.3 §3.4 definen sufijos incrementales (`-2`, `-3`) solo ante colisión de `slug`, mientras en Producción (23/12/2026) un nombre único recibió sufijo aleatorio `-147`. | Confirmar con Producto/Desarrollo la regla definitiva de generación de `slug` antes de probar colisiones. |
| 3 | Contradice al sistema / UX (Análisis 5 — `#15`) | Al registrar `qa-test-20261224@example.com`, Producción devuelve `400` mostrando el mensaje crudo en inglés de Supabase (`Email address "qa-test-20261224@example.com" is invalid`) y al registrar un correo existente omite el enlace a `/forgot-password`. | Definir copy traducido en español para rechazos de dominio (`#15`) y confirmar si debe agregarse enlace a recuperación ante correo duplicado. |
| 4 | Seguridad / Observado sin documento (Análisis 5 y 6) | El frontend consulta `GET .../rest/v1/professionals?select=id&slug=eq.<slug>` sin autenticación antes del signup, permitiendo enumerar `slugs` existentes; ningún documento respalda esa exposición. | Evaluar mover la verificación/generación de `slug` al servidor o trigger de BD para evitar enumeración pública. |
| 5 | Casos Borde y Ambigüedad (Análisis 1 y 2) | No se verifican ni especifican límites máximos (`Nombre Completo` >100, correo >254), si la clave exige mayúscula/número (en cliente solo validó `< 8` caracteres) ni el manejo de timeout/error `500` de Supabase Auth. | Aclarar la política exacta de contraseña y límites de longitud y añadir escenario de fallo de servicio de autenticación (hipótesis a confirmar). |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero registrarme con mi nombre, correo electrónico y contraseña, para crear mi cuenta y obtener automáticamente mi URL pública de reservas

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Registro exitoso, confirmación de cuenta y URL pública
**Given** que el usuario abre `"Regístrate gratis"` en `/login` sin sesión activa
**When** ingresa `"Nombre Completo"` (máx. 100 caracteres — hipótesis), `"Correo Electrónico"` válido no registrado (máx. 254 — hipótesis) y `"Contraseña"` conforme a la política acordada (mín. 8 caracteres; exigencia de mayúscula/número pendiente de confirmar) y pulsa `"Registrarse"`
**Then** el sistema crea la cuenta en `auth.users` y `professionals` con `slug` único bajo `https://cita-ai.vercel.app/<slug>` (regla de sufijo incremental vs. aleatorio pendiente de confirmar)
**And** aplica el flujo de activación definido por Producto (confirmación por correo de Supabase Auth vs. inicio de sesión inmediato)

### Escenario 2: Rechazo por correo ya registrado
**Given** que el correo ya existe en `auth.users`
**When** intenta registrarse con ese correo
**Then** impide duplicar la cuenta y muestra `"Esta dirección de email ya está en uso."` (inclusión de enlace a `/forgot-password` pendiente de confirmar)

### Escenario 3: Validación de campos vacíos y contraseña corta
**Given** que el usuario está en `"Crea tu cuenta profesional"`
**When** envía campos vacíos o contraseña menor a 8 caracteres
**Then** rechaza en cliente sin invocar Supabase Auth y muestra `"La contraseña debe tener al menos 8 caracteres."` (o validación de campo obligatorio)

### Escenario 4: Rechazo de dominio no admitido (#15) o fallo de servicio
**Given** que Supabase Auth rechaza el correo (p. ej. `@example.com`, HTTP `400`) o no responde (`500`/timeout)
**When** pulsa `"Registrarse"`
**Then** impide el alta y muestra un mensaje claro en español (sin exponer textos crudos en inglés de Supabase) permitiendo corregir o reintentar
```

## 3. Valoración de Calidad
* **Estado:** Requiere Cambios
* **Riesgo:** Medio — contradicciones activas entre v0.3 y Producción (`#15`, sufijo de `slug`, verificación de email) y consulta pública de `professionals` previa al alta.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-2-registro-y-url-publica/story.md` |
| Promesa de autoservicio en < 5 min y alcance | `.context/architecture/prd.md` · §3 Feature 1 |
| Validación `< 8` caracteres (`"La contraseña debe tener al menos 8 caracteres."`), email existente sin enlace a recuperación y error crudo `#15` en inglés | **Observado** — Producción (`https://cita-ai.vercel.app/`), 24/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-2-registro-y-url-publica/evidence/2026-12-24-registro-dominio-example.png` |
| Límites 100/254 caracteres y escenario de fallo `500`/timeout | **Hipótesis** — propuesta QA pendiente de confirmación por Producto |

## Contradicciones detectadas
* **Auto-login vs. confirmación por correo y sufijo de `slug`:** v0.3 §3.1/§3.4 difiere de lo observado en Producción (verificación obligatoria de email y sufijo `-147`).
* **Copy de errores (`#15` y email duplicado):** Producción expone error crudo en inglés de Supabase y omite el enlace a recuperación de contraseña.

## Preguntas abiertas
* ¿Se mantiene la confirmación obligatoria por correo o se habilitará auto-login inmediato?
* ¿Cuál es la regla definitiva de generación de `slug` y de complejidad de contraseña?
* ¿Se traducirá el error `#15` al español y se eliminará la consulta pública `rest/v1/professionals` desde el cliente?
