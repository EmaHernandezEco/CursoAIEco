# Story: Como profesional independiente, quiero iniciar y cerrar sesión de forma segura, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión
**ID:** SCRUM-3
**Epic:** SCRUM-1
**Implementación:** Parcial
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 23/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero iniciar y cerrar sesión de forma segura, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Puede probarse y validarse con cualquier cuenta profesional registrada. |
| Negociable | Sí | Los detalles de interfaz de login/logout son flexibles manteniendo la protección de sesión. |
| Valiosa | Sí | Mitiga un riesgo crítico de seguridad y privacidad confirmado en vivo en Producción (ticket `#69`). |
| Estimable | Parcial | Falta definir política ante intentos fallidos repetidos (`TBD`) y política formal de expiración/revocación de sesión. |
| Pequeña | Sí | Cubre autenticación básica, cierre de sesión y protección de rutas del panel. |
| Testeable | Sí | Los escenarios de login válido/inválido y acceso al panel tras logout son directamente verificables. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Inicio de sesión exitoso con cookies seguras (Happy Path)
**Given** que existe un profesional registrado y no tiene sesión iniciada en el navegador
**When** accede a `/login`, ingresa su correo electrónico y contraseña correctos y envía el formulario
**Then** el sistema lo autentica mediante Supabase Auth emitiendo la sesión en cookie `httpOnly`
**And** redirige al profesional a `/dashboard`

### Escenario 2: Inicio de sesión fallido con mensaje genérico (Regla de Negocio)
**Given** que el usuario está en `/login`
**When** envía un correo inexistente o una contraseña incorrecta para una cuenta registrada
**Then** el sistema deniega el acceso
**And** muestra un mensaje genérico sin revelar cuál de los dos campos falló (v0.3 especifica `"Email o contraseña incorrectos"`; en la app se observó `"Email o contraseña inválidos."`)

### Escenario 3: Cierre de sesión y bloqueo de acceso directo al panel (Caso Borde — Ticket #69)
**Given** que el profesional tiene una sesión activa en `/dashboard`
**When** ejecuta la acción de cerrar sesión (`Salir`)
**And** a continuación navega directamente (o pega la URL) a `/dashboard` o consulta un endpoint autenticado del profesional
**Then** la sesión queda invalidada de inmediato, el sistema redirige a `/login` sin dejar datos previos visibles en pantalla y `middleware.ts` bloquea cualquier acceso posterior a `/dashboard` sin sesión

### Escenario 4: Acceso al panel sin sesión o con sesión expirada (Caso Borde)
**Given** que un visitante no tiene cookies de sesión activas o su refresh token expiró (más de 7 días sin renovación)
**When** intenta abrir directamente una ruta protegida del panel (`/dashboard`)
**Then** el sistema impide el acceso al contenido del panel y redirige a `/login`

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Al abrir `/` sin sesión redirige a `/login` («Iniciar Sesión - CITA AI»), con campos `Correo Electrónico`, `Contraseña`, enlace `¿Olvidaste tu contraseña?` (`/forgot-password`), botón `Iniciar Sesión`, botón `Regístrate gratis` y leyenda `"Demo: Registra un usuario nuevo para probar."` | `evidence/2026-12-23-login-inicial.png` | `business-model.md` (§3, §4) ya documentaba la redirección `/` → `/login` y esos textos; `03-especificacion-funcional-v0.3.md` §3.2 |
| Al ingresar credenciales inexistentes o una cuenta aún sin confirmar muestra el mensaje literal `"Email o contraseña inválidos."` (sin indicar qué campo falló) | `evidence/2026-12-23-login-credenciales-invalidas.png` | `03-especificacion-funcional-v0.3.md` §3.2 indica el texto `"Email o contraseña incorrectos"` (diferencia literal menor; mismo comportamiento genérico) |
| Tras confirmar el correo de Supabase Auth e iniciar sesión con credenciales válidas, redirige a `/dashboard` mostrando el email del profesional, el botón `Salir` y los datos de la cuenta | `evidence/2026-12-23-dashboard-autenticado.png` | `03-especificacion-funcional-v0.3.md` §3.2 y `04-notas-tecnicas.md` `auth` |
| Al presionar `Salir` desde `/dashboard`, **no redirige a `/login`**: el navbar cambia a botones `Iniciar Sesión` y `Registrarse Gratis`, pero el cuerpo de `/dashboard` sigue mostrando en pantalla la cita confirmada (`QA Cliente Eco`, `24 de diciembre`, `10:00`) y el enlace público (`qa-curso-eco-2026-147`) del profesional que cerró sesión | `evidence/2026-12-23-tras-salir-en-dashboard.png` | `prd.md` §5 y `06-tickets-soporte-resumen.md` `#69` advierten que el panel no debe quedar accesible tras cerrar sesión; contradice la protección esperada |
| Al navegar directamente a `https://cita-ai.vercel.app/dashboard` tras cerrar sesión, **tampoco redirige a `/login`**: renderiza el shell completo de `/dashboard` sin sesión mostrando `"Perfil público no disponible / No pudimos encontrar tu slug. Contacta a soporte antes de compartir tu agenda."` y `0` citas (RLS oculta registros de DB, pero la ruta `/dashboard` no está protegida por redirección) | `evidence/2026-12-23-acceso-directo-dashboard-sin-sesion.png` | `04-notas-tecnicas.md` `auth` afirma que las rutas del dashboard están protegidas en `middleware.ts`; `06-tickets-soporte-resumen.md` `#69` reportaba acceso sin contraseña tras logout |

## Notas de QA
* **Defecto confirmado en Producción (ticket `#69`):** la protección de `/dashboard` tras cerrar sesión sigue fallando en dos niveles: (1) al hacer clic en `Salir` no redirige ni limpia el estado renderizado (datos del turno siguen visibles en pantalla) y (2) al recargar o pegar `/dashboard` sin sesión no redirige a `/login`.
* **No se guardan credenciales** en este archivo ni en capturas con contraseñas en claro (la prueba se realizó con una cuenta descartable de Mailinator).
* **Pendiente de validar por API:** verificar respuesta HTTP de `GET /api/appointments` y `GET /api/clients` sin cookies de sesión y política ante intentos fallidos repetidos.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Ingreso del profesional y requisito de que el panel no sea accesible sin sesión | `.context/architecture/prd.md` · §3 Feature 1, §5 Seguridad y acceso |
| Login con correo y contraseña y mensaje genérico `"Email o contraseña incorrectos"` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.2 (borrador histórico) |
| Supabase Auth, token de 15 min, refresh token de 7 días en cookie `httpOnly` y `middleware.ts` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `auth` |
| Reporte de acceso al panel sin contraseña tras cerrar sesión | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #69 |
| Pantalla `/login` y redirección desde `/` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-login-inicial.png` |
| Mensaje literal `"Email o contraseña inválidos."` ante credenciales inválidas | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-login-credenciales-invalidas.png` |
| Ingreso exitoso a `/dashboard` tras autenticar cuenta confirmada | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-dashboard-autenticado.png` |
| Al pulsar `Salir` no redirige y mantiene datos de citas visibles en `/dashboard` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-tras-salir-en-dashboard.png` |
| Acceso directo a `/dashboard` sin sesión renderiza el panel sin redirigir a `/login` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-acceso-directo-dashboard-sin-sesion.png` |
| Bloqueo ante intentos fallidos repetidos y política formal de inactividad | **Hipótesis** — figura `TBD` en `03-especificacion-funcional-v0.3.md` §3.3 |

## Contradicciones detectadas
* **Protección de `/dashboard` en `middleware.ts` vs. comportamiento real:** `04-notas-tecnicas.md` afirma que el dashboard está protegido por `middleware.ts` y `prd.md` §5 exige que no sea accesible sin sesión; lo observado el 23/12/2026 muestra que ni al hacer clic en `Salir` ni al navegar directamente a `/dashboard` se redirige a `/login`, dejando incluso los datos previos en pantalla al cerrar sesión (confirma que el incidente `#69` sigue vigente).
* **Texto literal de error de login:** `03-especificacion-funcional-v0.3.md` §3.2 indica `"Email o contraseña incorrectos"`; el sistema muestra `"Email o contraseña inválidos."`. No se resuelve cuál texto debe prevalecer sin confirmación de Producto.

## Preguntas abiertas
* ¿Se priorizará corregir el fallo observado tras `Salir` y la falta de redirección a `/login` al abrir `/dashboard` sin sesión (ticket `#69`)?
* ¿Cuál es el texto oficial definitivo de error de login: `"Email o contraseña incorrectos"` (v0.3) o `"Email o contraseña inválidos."` (actual)?
* ¿Debe bloquearse temporalmente la cuenta o aplicarse rate limiting ante intentos fallidos repetidos de login (`TBD` en `03-especificacion-funcional-v0.3.md` §3.3)?
* ¿Cuál es la política formal de expiración de sesión por inactividad y revocación de tokens en el servidor al cerrar sesión?
