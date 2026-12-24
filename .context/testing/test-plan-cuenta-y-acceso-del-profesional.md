# Plan de Pruebas: Cuenta y acceso del profesional

**Epic:** SCRUM-1 (`SCRUM-2`, `SCRUM-3`, `SCRUM-4`, `SCRUM-5`)
**Fecha:** 24/12/2026

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Acceso al panel sin sesión y datos expuestos tras cerrar sesión (`#69`):** confirmado en Producción el 23/12/2026 que pulsar `"Salir"` mantiene visibles los datos de citas en `/dashboard` y navegar directo a `/dashboard` no redirige a `/login`. | 5 | 5 | 25 (Crítico) | Pruebas E2E (Playwright) de logout + recarga + botón «Atrás» y pruebas de integración HTTP sobre `/api/appointments`, `/api/clients` y `/api/availability/*` sin cookies/con sesión revocada (`SCRUM-3`, `inspeccion-SCRUM-3.md`). |
| R2 | **Fallo o fricción en recuperación de contraseña PKCE y entregabilidad:** un tercio de las consultas a soporte son por contraseña olvidada; el enlace PKCE puede fallar al abrirse en otro dispositivo o caer en spam por falta de dominio verificado (`SCRUM-4`). | 4 | 4 | 16 (Alto) | Pruebas de integración y E2E con casillas descartables (Mailinator) verificando anti-enumeración, expiración a 1 hora, un solo uso y apertura en el mismo y distinto navegador. |
| R3 | **Rechazo de correos legítimos o registro bloqueado con errores genéricos (`#15`) y divergencia de `slug` (`-147`):** en Producción se observó que el registro exige confirmación por email y asigna sufijo `-147` a nombres únicos, contradiciendo v0.3 §3.1 y §3.4 (`SCRUM-2`, `SCRUM-5`). | 4 | 3 | 12 (Alto) | Pruebas unitarias de normalización/colisión de `slug` y validaciones Zod, más pruebas E2E de registro con dominios válidos/rechazados y verificación del enlace en `/dashboard`. |
| R4 | **Falta de protección contra fuerza bruta en login (`TBD`):** no hay política documentada de bloqueo ni rate limiting ante intentos fallidos repetidos (`03-especificacion-funcional-v0.3.md` §3.3, `dudas-abiertas.md`). | 3 | 4 | 12 (Alto) | Pruebas de seguridad controladas (OWASP ZAP / scripts HTTP en entorno aislado) verificando tasa de intentos fallidos y mensaje uniforme anti-enumeración. |
| R5 | **Etiquetas no acordadas en perfil público (`"Profesional verificado"`) y falla de copiado en móvil:** el perfil público muestra `"Profesional verificado"` en cuentas sin validación real y falta validar `navigator.clipboard` en móviles (`inspeccion-SCRUM-5.md`). | 3 | 3 | 9 (Medio) | Pruebas E2E responsivas (Playwright con viewports móviles y permisos de portapapeles denegados) y revisión con Producto. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(estado actual según `04-notas-tecnicas.md`: **0 tests automatizados**; requiere implementación — herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Normalización y generación de `slug` (tildes, `ñ`, espacios, caracteres especiales y manejo de colisiones).
  * Esquemas de validación Zod de registro, login y cambio de contraseña (longitudes 100/254, complejidad ≥ 8 caracteres con mayúscula y número).
  * Lógica de redirección/guardias de `middleware.ts` para rutas `/dashboard/*`.
* **Integración** *(herramienta sugerida: **Postman / Newman** o **Vitest + Supabase aislado** — hipótesis)*:
  * Flujo de Supabase Auth: alta (`auth.users` + trigger en `professionals`), confirmación de correo, login, refresh token (15 min / 7 días), logout e invalidación de cookies `httpOnly`.
  * Respuestas HTTP `401` en todos los endpoints autenticados del profesional cuando no hay sesión o tras logout.
  * Flujo de recuperación de contraseña (token PKCE de 1 hora, un solo uso, anti-enumeración).
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Registro completo + confirmación de correo + ingreso a `/dashboard` (`SCRUM-2`).
  * Login exitoso, login con credenciales inválidas, clic en `"Salir"`, navegación directa a `/dashboard` y botón «Atrás» (`SCRUM-3`).
  * Recuperación de contraseña con enlace vigente, vencido y reutilizado (`SCRUM-4`).
  * Visualización, `"Abrir perfil"` sin sesión y `"Copiar enlace"` con y sin permiso de portapapeles (`SCRUM-5`).

## 3. Pruebas No Funcionales
* **Seguridad** *(herramienta sugerida: **OWASP ZAP** + inspección de cabeceras/cookies — hipótesis)*:
  * Auditoría de atributos de cookie (`HttpOnly`, `Secure`, `SameSite`), protección de `middleware.ts` en `/dashboard`, `/dashboard/availability` y `/dashboard/clients`, y ausencia de enumeración de usuarios en `/login` y `/forgot-password`.
  * Pruebas de fuerza bruta / rate limiting en login y recuperación (solo en entorno aislado, nunca sobre Producción).
* **Performance y compatibilidad**:
  * No existen SLA ni matriz de navegadores/dispositivos aprobados (`prd.md` §5, `environments.md` §1). Como verificación mínima exploratoria (hipótesis), comprobar carga usable de `/login` y `/dashboard` y usabilidad en viewport móvil (`390×844`).

## 4. Necesidades de Entorno y Datos
> Según `environments.md`, hoy solo está confirmado **Producción** (`https://cita-ai.vercel.app/`), con datos y correos reales y sin restauración. **Local** no tiene URLs ni seed documentados, y **UAT histórico** (`uat.cita.ai`) dejó de usarse y contenía emails reales de `professionals`. **No existe un entorno aislado operativo**, lo cual es un bloqueante para pruebas destructivas, de fuerza bruta y de regresión automatizada.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado con base Supabase separada, seed sintético y reset | UAT / entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1, §3 y §5 |
| Cuentas fijas de profesional de prueba con credenciales gestionadas fuera del repo | Producción / entorno aislado | **No** | `test-data-strategy.md` · §2 (sin usuarios fijos; prohibido usar la cuenta de Fernando ni el `.txt` no ignorado) |
| Casillas descartables (p. ej., Mailinator) para validar confirmación y recuperación | Producción *(solo bajo autorización puntual)* | **Parcial** | `test-data-strategy.md` · §1 y §2; `nota-ambientes-y-accesos.md` |
| Acceso de mínimo privilegio a base de prueba para verificar `professionals` y `auth.users` | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 y Preguntas abiertas (QA sin acceso directo a DB) |
| Repositorio de aplicación accesible para ejecutar unit tests y revisar `middleware.ts` | Local | **No** | `environments.md` · §3 y Preguntas abiertas |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-1` y estado de `SCRUM-2`..`SCRUM-5` | `.context/PBI/epics/EPIC-SCRUM-1-cuenta-y-acceso-del-profesional/epic.md` y sus `story.md` |
| Hallazgos críticos en Producción (`#69`, `"Email o contraseña inválidos."`, sufijo `-147`, `"Profesional verificado"`) | `.context/testing/inspections/inspeccion-SCRUM-3.md` e `inspeccion-SCRUM-5.md` |
| Ausencia de tests automatizados, stack (`middleware.ts`, Zod, Supabase Auth) | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Entornos reales (`Producción`, `Local` no documentado, `UAT histórico` inactivo) y falta de restauración/seed/usuarios fijos | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Ausencia de política formal de seguridad y matriz de compatibilidad | `.context/architecture/prd.md` · §5; `.context/dudas-abiertas.md` |
| Selección de herramientas (Vitest/Jest, Postman/Newman, OWASP ZAP), viewport móvil `390×844` y escenarios de prueba de fuerza bruta | **Hipótesis** — propuesta de estrategia QA sin estándar aprobado en la documentación |

## Contradicciones detectadas
* **Protección del dashboard (`middleware.ts`):** `04-notas-tecnicas.md` afirma que el panel está protegido, pero `SCRUM-3` confirmó en Producción el 23/12/2026 que `/dashboard` sigue visible tras `"Salir"` y renderiza sin redirección al navegar sin sesión (`#69`).
* **Registro con login automático vs. confirmación obligatoria:** `03-especificacion-funcional-v0.3.md` §3.1 indica inicio de sesión automático al registrarse; en Producción el 23/12/2026 se observó alerta exigiendo confirmar el correo antes de poder iniciar sesión.
* **Formato del `slug`:** `03-especificacion-funcional-v0.3.md` §3.4 indica sufijo numérico solo en colisión; Producción agregó `-147` a un nombre único (`SCRUM-5`).
* **Ambientes:** `04-notas-tecnicas.md` describe UAT + Producción; `environments.md` (basado en `nota-ambientes-y-accesos.md`) confirma Producción como único entorno activo. Se toma `environments.md`.

## Preguntas abiertas
* **Bloqueante de entorno:** ¿Cuándo se habilitará un entorno aislado con base Supabase propia, seed sintético y reset para ejecutar pruebas de autenticación y seguridad sin afectar Producción?
* ¿Cuándo se corregirá el defecto `#69` en `/dashboard` y cuál es la política formal de expiración, revocación y bloqueo por intentos fallidos (`SCRUM-3`)?
* ¿Se mantendrá la confirmación obligatoria de correo en el registro y el sufijo aleatorio en los `slugs` (`SCRUM-2`, `SCRUM-5`)?
* ¿Cuál es la matriz oficial de navegadores y dispositivos móviles soportados para validar `/login`, `/dashboard` y el copiado al portapapeles?
