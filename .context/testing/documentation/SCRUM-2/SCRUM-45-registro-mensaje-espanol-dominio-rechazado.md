# Caso de Prueba: Mensaje traducido al español ante dominio de correo rechazado (#15)

**ID:** SCRUM-45
**Historia:** SCRUM-2
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Manual
**Prioridad:** Media
**Automatizable:** No

## Precondiciones
* Navegador sin sesión activa en el formulario de registro de `https://cita-ai.vercel.app/login`.

## Datos de Prueba
* `Nombre Completo`: `"QA Prueba Dominio"`.
* `Correo Electrónico`: `"qa-dominio-test@example.com"` (dominio rechazado por Supabase Auth).
* `Contraseña`: clave sintética válida (≥ 8 caracteres, mayúscula y número).

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Abrir `/login` y pulsar `"Regístrate gratis"` | Se muestra el formulario `"Crea tu cuenta profesional"` |
| 2 | Completar nombre, correo `@example.com` y contraseña válida | Los campos aceptan los datos |
| 3 | Pulsar `"Registrarse"` | El sistema rechaza el alta (`400`) y muestra un mensaje claro traducido al español sin exponer texto crudo en inglés de Supabase |

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-2` | SCRUM-45 | `SCRUM-34` | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 5, score 2.4
* **Criterio de aceptación cubierto:** `story.md` · Escenario 5 (#15)
