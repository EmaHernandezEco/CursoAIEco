# Story: Como profesional independiente, quiero iniciar y cerrar sesión de forma segura, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión
**ID:** SCRUM-3
**Epic:** SCRUM-1
**Implementación:** Sin verificar
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero iniciar y cerrar sesión de forma segura, para administrar mi cuenta protegiendo mis datos y los de mis clientes frente a accesos sin sesión.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Puede probarse y validarse con cualquier cuenta profesional registrada. |
| Negociable | Sí | Los detalles de interfaz de login/logout son flexibles manteniendo la protección de sesión. |
| Valiosa | Sí | Mitiga un riesgo crítico de seguridad y privacidad reportado en producción (ticket `#69`). |
| Estimable | Parcial | Falta definir política ante intentos fallidos repetidos (`TBD`) y redirección exacta al expirar o cerrar sesión. |
| Pequeña | Sí | Cubre autenticación básica, cierre de sesión y protección de rutas del panel. |
| Testeable | Sí | Los escenarios de login válido/inválido y acceso al panel tras logout son directamente verificables. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Inicio de sesión exitoso con cookies seguras (Happy Path)
**Given** que existe un profesional registrado y no tiene sesión iniciada en el navegador
**When** accede a `/login`, ingresa su correo electrónico y contraseña correctos y envía el formulario
**Then** el sistema lo autentica mediante Supabase Auth emitiendo la sesión en cookie `httpOnly`
**And** redirige al profesional a su panel autenticado

### Escenario 2: Inicio de sesión fallido con mensaje genérico (Regla de Negocio)
**Given** que el usuario está en `/login`
**When** envía un correo inexistente o una contraseña incorrecta para una cuenta registrada
**Then** el sistema deniega el acceso
**And** muestra el mensaje genérico `"Email o contraseña incorrectos"` sin revelar cuál de los dos campos falló

### Escenario 3: Cierre de sesión y bloqueo de acceso directo al panel (Caso Borde — Ticket #69)
**Given** que el profesional tiene una sesión activa en el panel
**When** ejecuta la acción de cerrar sesión
**And** a continuación navega directamente (o pega la URL) a cualquier ruta del panel o consulta un endpoint autenticado del profesional
**Then** la sesión queda invalidada, el acceso al panel es bloqueado por `middleware.ts`
**And** el sistema redirige a `/login` sin mostrar datos del profesional ni de sus clientes

### Escenario 4: Acceso al panel sin sesión o con sesión expirada (Caso Borde)
**Given** que un visitante no tiene cookies de sesión activas o su refresh token expiró (más de 7 días sin renovación)
**When** intenta abrir directamente una ruta protegida del panel
**Then** el sistema impide el acceso al contenido del panel y redirige a `/login`

## Notas de QA
* **Seguridad crítica:** priorizar la verificación del Escenario 3 en navegador y vía HTTP (con y sin caché/botón Atrás) para confirmar si el incidente `#69` sigue reproducible.
* **No guardar ni exponer credenciales** en archivos del repositorio ni en reportes.
* **Dependencias:** Supabase Auth, `middleware.ts` y políticas RLS en las cinco tablas de PostgreSQL.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Ingreso del profesional y requisito de que el panel no sea accesible sin sesión | `.context/architecture/prd.md` · §3 Feature 1, §5 Seguridad y acceso |
| Login con correo y contraseña y mensaje genérico `"Email o contraseña incorrectos"` | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §3.2 (borrador histórico) |
| Supabase Auth, token de 15 min, refresh token de 7 días en cookie `httpOnly` y `middleware.ts` | `.context/Confluence-corporativo/04-notas-tecnicas.md` · `auth` |
| Incidente real: tras cerrar sesión, pegar la URL del panel permitía entrar y ver datos sin contraseña | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #69 |
| Redirección específica a `/login` al acceder sin sesión o tras logout y comportamiento ante caché del navegador | **Hipótesis** — comportamiento esperado estándar derivado del ticket `#69` y la redirección `/` → `/login`, no especificado en detalle |

## Contradicciones detectadas
* **Protección de rutas declarada vs. incidente real:** `04-notas-tecnicas.md` afirma que el dashboard está protegido por `middleware.ts` y cookies `httpOnly`, pero el ticket `#69` (07/05/2026) reporta acceso sin contraseña tras cerrar sesión y permanecía abierto en mayo de 2026. Queda pendiente de verificación real.

## Preguntas abiertas
* ¿Sigue abierto y reproducible el ticket `#69` (acceso al panel sin contraseña después de cerrar sesión)?
* ¿Debe bloquearse temporalmente la cuenta o aplicarse rate limiting ante intentos fallidos repetidos de login (`TBD` en `03-especificacion-funcional-v0.3.md` §3.3)?
* ¿Cuál es la política formal de expiración de sesión, inactividad y revocación de tokens en el servidor al cerrar sesión?
