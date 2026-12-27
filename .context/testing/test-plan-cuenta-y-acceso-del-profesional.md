# Plan de Pruebas: Cuenta y acceso del profesional

**Epic:** SCRUM-1 (`SCRUM-2`, `SCRUM-3`, `SCRUM-4`, `SCRUM-5` — **4/4 verificadas en vivo e inspeccionadas Shift-Left**)
**Fecha:** 24/12/2026 *(actualizado con verificaciones en vivo de `SCRUM-2` y `SCRUM-4`, inspecciones Shift-Left y estado operativo de Smoke Test / `.env`)*

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Acceso al panel sin sesión y datos expuestos tras cerrar sesión (`#69`):** confirmado en Producción el 23/12/2026 que pulsar `"Salir"` mantiene visibles los datos de citas en `/dashboard` y navegar directo a `/dashboard` no redirige a `/login` (`SCRUM-3`, `inspeccion-SCRUM-3.md`). | 5 | 5 | 25 (Crítico) | Pruebas E2E (Playwright) de logout + recarga + botón «Atrás» y pruebas de integración HTTP sobre `/api/appointments`, `/api/clients` y `/api/availability/*` sin cookies/con sesión revocada. |
| R2 | **Fallo o fricción en recuperación de contraseña PKCE y entregabilidad (`SCRUM-4`):** un tercio de las consultas a soporte son por contraseña olvidada; en Producción (24/12/2026) `/forgot-password` invoca `supabase.co/auth/v1/recover` (`next=/reset-password`), pero falta verificar `/reset-password`, vencimiento a 1 h y apertura multi-dispositivo PKCE, además de mostrar dos enlaces redundantes de regreso (`inspeccion-SCRUM-4.md`). | 4 | 4 | 16 (Alto) | Pruebas de integración y E2E con una cuenta descartable dedicada en Mailinator verificando anti-enumeración, `/reset-password`, expiración a 1 hora, un solo uso y apertura en distinto navegador. |
| R3 | **Enumeración pública de `slugs` antes del registro y errores sin traducir (`#15`, `SCRUM-2`):** confirmado el 24/12/2026 que el cliente consulta `GET .../rest/v1/professionals?select=id&slug=eq.<slug>` sin sesión antes de `signup`, que registrar `@example.com` devuelve `400` mostrando en inglés `Email address "..." is invalid`, y que email duplicado omite enlace a `/forgot-password` (`inspeccion-SCRUM-2.md`). | 4 | 4 | 16 (Alto) | Pruebas de seguridad sobre exposición de `rest/v1/professionals`, pruebas E2E de registro con dominios válidos/rechazados (`#15`) y verificación de mensajes traducidos + flujo de recuperación. |
| R4 | **Falta de protección contra fuerza bruta en login (`TBD`) y divergencia de `slug` (`-147`):** sin política documentada de bloqueo ni rate limiting ante intentos fallidos (`SCRUM-3`); además el registro exige confirmación por correo y añade sufijo aleatorio `-147` a nombres únicos (`SCRUM-2`, `SCRUM-5`). | 3 | 4 | 12 (Alto) | Pruebas de seguridad controladas (OWASP ZAP / scripts HTTP en entorno aislado) y pruebas unitarias de normalización/colisión de `slug` y validaciones Zod. |
| R5 | **Etiquetas no acordadas en perfil público (`"Profesional verificado"`) y falla de copiado en móvil:** el perfil público muestra `"Profesional verificado"` y `"Atención Online / Presencial"` sin respaldo documental, y falta validar `navigator.clipboard` en móviles (`inspeccion-SCRUM-5.md`). | 3 | 3 | 9 (Medio) | Pruebas E2E responsivas (Playwright con viewports móviles y permisos de portapapeles denegados) y revisión con Producto. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(estado actual según `04-notas-tecnicas.md`: **0 tests automatizados**; requiere implementación — herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Normalización y generación de `slug` (tildes, `ñ`, espacios, caracteres especiales y manejo de colisiones).
  * Esquemas de validación Zod de registro, login y cambio de contraseña (longitudes 100/254, complejidad ≥ 8 caracteres con mayúscula y número).
  * Lógica de redirección/guardias de `middleware.ts` para rutas `/dashboard/*`.
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest + Supabase aislado** — hipótesis)*:
  * Flujo de Supabase Auth: alta (`auth.users` + trigger en `professionals`), confirmación de correo, login (`POST .../auth/v1/token?grant_type=password`), refresh token, logout e invalidación de cookies `httpOnly`.
  * Respuestas HTTP `401` en todos los endpoints autenticados del profesional cuando no hay sesión o tras logout, y restricción de consultas anónimas a `rest/v1/professionals`.
  * Flujo de recuperación de contraseña (`POST .../auth/v1/recover`, `/api/auth/callback?next=/reset-password`, token PKCE de 1 hora, un solo uso y rate limit `429`).
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Registro: campos vacíos, clave `< 8` (`"La contraseña debe tener al menos 8 caracteres."`), email existente (`"Esta dirección de email ya está en uso."`), dominio rechazado (`#15`) y alta completa en entorno aislado (`SCRUM-2`).
  * Login exitoso (ya cubierto en Smoke Test `PASSED`), login inválido (`"Email o contraseña inválidos."`), clic en `"Salir"`, navegación directa a `/dashboard` y botón «Atrás» (`SCRUM-3`).
  * Recuperación en `/forgot-password` (correo vacío, inexistente, registrado) y restablecimiento en `/reset-password` con enlace vigente, vencido y reutilizado (`SCRUM-4`).
  * Visualización, `"Abrir perfil"` sin sesión y `"Copiar enlace"` con y sin permiso de portapapeles (`SCRUM-5`).

## 3. Pruebas No Funcionales
* **Seguridad** *(herramienta sugerida: **OWASP ZAP** + inspección de cabeceras/cookies — hipótesis)*:
  * Auditoría de atributos de cookie (`HttpOnly`, `Secure`, `SameSite`), protección de `middleware.ts` en `/dashboard`, `/dashboard/availability` y `/dashboard/clients`, cierre de enumeración anónima en `rest/v1/professionals` y ausencia de enumeración en `/login` y `/forgot-password`.
  * Pruebas de fuerza bruta / rate limiting en login y recuperación (solo en entorno aislado, nunca sobre Producción).
* **Performance y compatibilidad**:
  * No existen SLA ni matriz de navegadores/dispositivos aprobados (`prd.md` §5, `environments.md` §1). Como verificación mínima exploratoria (hipótesis), comprobar carga usable de `/login`, `/forgot-password` y `/dashboard` y usabilidad en viewport móvil (`390×844`).

## 4. Necesidades de Entorno y Datos
> Según `environments.md`, hoy solo está confirmado **Producción** (`https://cita-ai.vercel.app/`), con datos y correos reales y sin restauración. **Smoke Test** de portada y login básico ya ejecutado con resultado **`PASSED`** (`smoke-2026-12-24-produccion.md`) reutilizando la cuenta descartable `qa-eco-20261223@mailinator.com` ahora configurada en `.env` (ignorado por Git). **No existe un entorno aislado operativo**, lo cual sigue siendo bloqueante para pruebas destructivas, de fuerza bruta, registro masivo y reseteo de clave sin alterar `.env`.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado con base Supabase separada, seed sintético y reset | UAT / entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1, §3 y §5 |
| Cuenta descartable reutilizable configurada en `.env` (`TEST_USER_EMAIL`/`TEST_USER_PASSWORD`) | Producción *(uso acotado sin carga masiva)* | **Sí (acotado)** | `.env` (ignorado en `.gitignore`), `smoke-2026-12-24-produccion.md` (prohibido usar la cuenta de Fernando ni el `.txt` histórico) |
| Cuenta descartable secundaria para probar `/reset-password` sin alterar `.env` | Entorno aislado / Producción *(autorizado)* | **Parcial** | `test-data-strategy.md` · §1 y §2; `inspeccion-SCRUM-4.md` |
| Acceso de mínimo privilegio a base de prueba para verificar `professionals` y `auth.users` | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 (QA sin acceso directo a DB) |
| Repositorio de aplicación accesible para ejecutar unit tests y revisar `middleware.ts` | Local | **No** | `environments.md` · §3 y Preguntas abiertas |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-1` y estado verificado de `SCRUM-2`..`SCRUM-5` | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/epic.md` y sus `story.md` |
| Hallazgos críticos Shift-Left (`#69`, `#15`, enumeración `rest/v1/professionals`, `/forgot-password` doble enlace, sufijo `-147`, `"Profesional verificado"`) | `.context/testing/inspections/inspeccion-SCRUM-2.md`, `inspeccion-SCRUM-3.md`, `inspeccion-SCRUM-4.md` e `inspeccion-SCRUM-5.md` |
| Smoke Test `PASSED` con login básico en Producción y configuración local de `.env` | `.context/testing/exploratory/smoke/smoke-2026-12-24-produccion.md`; `.env.example` |
| Ausencia de tests automatizados, stack (`middleware.ts`, Zod, Supabase Auth) | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Entornos reales y falta de restauración/seed/acceso DB | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Selección de herramientas (Vitest/Jest, Postman/Newman, OWASP ZAP), viewport móvil `390×844` y escenarios de fuerza bruta | **Hipótesis** — propuesta de estrategia QA sin estándar aprobado en la documentación |

## Contradicciones detectadas
* **Protección del dashboard (`middleware.ts`):** `04-notas-tecnicas.md` afirma que el panel está protegido, pero `SCRUM-3` confirmó en Producción que `/dashboard` sigue visible tras `"Salir"` y renderiza sin redirección al navegar sin sesión (`#69`).
* **Registro (auto-login, `slug`, `#15` y enlace a recuperación):** v0.3 §3.1/§3.4 difiere de Producción en confirmación obligatoria por correo, sufijo `-147` para nombre único, error crudo en inglés de Supabase para `@example.com` y omisión de enlace a `/forgot-password` ante correo duplicado.
* **Copy de recuperación (`/forgot-password`):** v0.3 §3.3 vs. texto literal observado con doble enlace redundante de regreso (`SCRUM-4`).
* **Ambientes:** `04-notas-tecnicas.md` describe UAT + Producción; `environments.md` confirma Producción como único entorno activo.

## Preguntas abiertas
* **Bloqueante de entorno:** ¿Cuándo se habilitará un entorno aislado con base Supabase propia, seed sintético y reset para ejecutar pruebas de autenticación, `/reset-password` y seguridad sin afectar Producción?
* ¿Cuándo se corregirá el defecto `#69` en `/dashboard` y se restringirá la consulta anónima `GET .../rest/v1/professionals` previa al registro (`SCRUM-2`)?
* ¿Se traducirá el error `#15` al español, se eliminará el enlace duplicado en `/forgot-password` y se confirmará si el enlace PKCE funciona entre escritorio y móvil?
* ¿Cuál es la matriz oficial de navegadores y dispositivos móviles soportados para validar `/login`, `/dashboard` y el copiado al portapapeles?
