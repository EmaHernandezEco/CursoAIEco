# Reporte de Inspección de Requisitos: Inicio y cierre de sesión y protección de acceso al panel

**Historia:** SCRUM-3 (Epic SCRUM-1)
**Fecha:** 23/12/2026
**Estado de sincronización:** Sincronizado con Jira

## 1. Defectos Encontrados
| ID | Tipo | Descripción del Defecto | Sugerencia de Corrección |
| :--- | :--- | :--- | :--- |
| 1 | Contradice al sistema (Análisis 5 — Bloqueante) | El Escenario 3 exige redirección a `/login` y limpieza de datos tras `Salir` y bloqueo al navegar a `/dashboard` sin sesión; en Producción (`23/12/2026`) pulsar `Salir` deja los datos de la cita visibles en pantalla y navegar directo a `/dashboard` renderiza el panel sin redirigir a `/login` (confirma ticket `#69` activo). | Confirmar con equipo que es un defecto de seguridad de alta prioridad (no reescribir el criterio para aceptar el fallo) y exigir redirección HTTP/cliente a `/login` + limpieza de estado en cliente al cerrar sesión. |
| 2 | Contradice al sistema (Análisis 5) | `03-especificacion-funcional-v0.3.md` §3.2 exige el texto `"Email o contraseña incorrectos"`; Producción muestra `"Email o contraseña inválidos."` (y usa el mismo mensaje cuando la cuenta aún no confirmó su email). | Acordar el texto literal definitivo con Producto y definir si una cuenta sin confirmar correo debe informar un mensaje específico o mantenerse genérico por privacidad. |
| 3 | Ambigüedad (Análisis 1) | `"de forma segura"` en la descripción y `"cookies seguras"` en el Escenario 1 no establecen atributos medibles (`httpOnly`, `Secure`, `SameSite`) ni timeout de inactividad. | Reemplazar por atributos verificables de cookie (`HttpOnly`, `Secure`, `SameSite=Lax` o `Strict` — hipótesis a confirmar) y especificar política de expiración. |
| 4 | Caso Borde faltante (Análisis 2) | No se definen: bloqueo/rate limiting ante intentos fallidos repetidos (`TBD`), respuesta HTTP esperada (`401`) de los endpoints autenticados (`/api/appointments`, `/api/clients`, `/api/availability/*`) sin sesión o tras logout, ni comportamiento del botón «Atrás» tras cerrar sesión. | Agregar escenario de protección de endpoints API autenticados (HTTP `401`) y dejar el umbral de intentos fallidos como decisión abierta formal de seguridad. |
| 5 | Alcance respecto al PRD (Análisis 4) | La historia introduce detalles técnicos de sesión (token 15 min, refresh token 7 días) provenientes de `04-notas-tecnicas.md`, pero `prd.md` §5 declara que no existe una política formal de autenticación ni autorización acordada. | Marcar los tiempos de token como referencia técnica actual sujeta a aprobación como política formal de seguridad. |

## 2. Versión Corregida de la Historia
```markdown
# Story: Como profesional independiente, quiero iniciar y cerrar sesión con protección efectiva de rutas y APIs, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión

## Criterios de Aceptación (Gherkin corregido)

### Escenario 1: Inicio de sesión exitoso con cookie protegida
**Given** que existe un profesional con cuenta confirmada y sin sesión activa
**When** ingresa sus credenciales válidas en `/login` y presiona `"Iniciar Sesión"`
**Then** el sistema autentica vía Supabase Auth emitiendo sesión en cookie `HttpOnly` y `Secure` (política formal de expiración pendiente de confirmación)
**And** redirige al profesional a `/dashboard`

### Escenario 2: Inicio de sesión fallido con mensaje genérico uniforme
**Given** que el usuario está en `/login`
**When** envía un correo inexistente o una contraseña incorrecta
**Then** el sistema deniega el acceso y muestra un único mensaje genérico sin revelar qué campo falló (texto definitivo a confirmar entre `"Email o contraseña incorrectos"` y `"Email o contraseña inválidos."`)

### Escenario 3: Cierre de sesión, limpieza inmediata y bloqueo de rutas protegidas (#69)
**Given** que el profesional tiene sesión activa en `/dashboard`
**When** presiona `"Salir"`
**Then** el sistema invalida la sesión, limpia los datos en memoria de la vista y redirige de inmediato a `/login`
**When** a continuación intenta navegar directamente a `/dashboard`, `/dashboard/availability` o `/dashboard/clients`, o usa el botón «Atrás»
**Then** el sistema redirige a `/login` sin mostrar datos del profesional ni de sus clientes

### Escenario 4: Rechazo de endpoints autenticados sin sesión válida
**Given** que no existe sesión autenticada o la sesión fue cerrada/expirada
**When** se invoca cualquier endpoint del profesional (`GET /api/appointments`, `GET /api/clients`, `/api/availability/*`)
**Then** el backend rechaza la solicitud con HTTP `401` sin devolver registros
```

## 3. Valoración de Calidad
* **Estado:** Bloqueante
* **Riesgo:** Alto — defecto de seguridad (`#69`) confirmado en vivo en Producción; falta política formal de seguridad (`prd.md` §5).

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Criterios evaluados e historial INVEST | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-3-inicio-cierre-sesion-y-proteccion-panel/story.md` |
| Requisito de panel inaccesible sin sesión y ausencia de política formal de autenticación | `.context/architecture/prd.md` · §3 Feature 1, §5 Seguridad y acceso |
| Texto `"Email o contraseña inválidos."` observado ante credenciales inválidas | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-3-inicio-cierre-sesion-y-proteccion-panel/evidence/2026-12-23-login-credenciales-invalidas.png` |
| Permanencia de datos en `/dashboard` tras pulsar `"Salir"` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-3-inicio-cierre-sesion-y-proteccion-panel/evidence/2026-12-23-tras-salir-en-dashboard.png` |
| Renderizado de `/dashboard` sin sesión al navegar directamente (sin redirección a `/login`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/stories/STORY-SCRUM-3-inicio-cierre-sesion-y-proteccion-panel/evidence/2026-12-23-acceso-directo-dashboard-sin-sesion.png` |
| Atributos `Secure`/`SameSite`, respuesta HTTP `401` en endpoints autenticados y limpieza en botón «Atrás» | **Hipótesis** — propuesta de corrección QA sin documento que lo especifique |

## Contradicciones detectadas
* **`04-notas-tecnicas.md` + `prd.md` §5 vs. Producción:** los documentos declaran protección de dashboard en `middleware.ts`, pero en Producción `/dashboard` permanece visible tras `Salir` y accesible sin redirección al navegar directamente sin sesión (ticket `#69`).
* **`03-especificacion-funcional-v0.3.md` §3.2 vs. Producción:** `"Email o contraseña incorrectos"` vs. `"Email o contraseña inválidos."`.

## Preguntas abiertas
* ¿Se aprueba el Escenario 4 (HTTP `401` explícito en `/api/*` privados) y los atributos de cookie `HttpOnly` + `Secure` + `SameSite` como estándar de seguridad?
* ¿Cuál es el texto definitivo de error de login y qué debe informarse si el profesional intenta ingresar antes de confirmar su correo electrónico?
* ¿Cuál es el umbral de intentos fallidos repetidos y la política de bloqueo/rate limiting (`TBD`)?
