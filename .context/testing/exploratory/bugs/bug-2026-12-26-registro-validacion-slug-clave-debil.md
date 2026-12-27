# Bug: [Registro Profesional] Nombre Completo sin maxLength expone enumeración anónima de slugs, acepta clave débil en cliente y muestra error en inglés (#15)

**ID:** SCRUM-34
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Media
**Prioridad:** Media

## Descripción
En `/register`, el campo `"Nombre Completo"` no limita longitud (`maxLength` ausente), acepta 150 caracteres y dispara una consulta anónima directa a `GET .../rest/v1/professionals?select=id&slug=eq.<slug>` (`200`), exponiendo enumeración pública de `slugs`. Al mismo tiempo, la contraseña débil `"abcdefgh"` (8 minúsculas sin mayúscula ni número) supera la validación cliente y llega al backend, y el rechazo de `@example.com` (`#15`) muestra en pantalla un error crudo en inglés de Supabase.

## Pasos para Reproducir
1. Abrir `https://cita-ai.vercel.app/register` sin iniciar sesión.
2. Ingresar 150 caracteres en `"Nombre Completo"`, `"qa-goldilocks@example.com"` en `"Correo Electrónico"` y `"abcdefgh"` en `"Contraseña"`.
3. Pulsar `"Registrarse"` e inspeccionar las solicitudes de red y el mensaje mostrado en pantalla.

## Resultados
* **Esperado:** El registro debería acotar la longitud del nombre, aplicar reglas claras de seguridad en contraseñas, evitar consultas públicas anónimas para enumerar `slugs` y presentar mensajes de error en español — según `.context/architecture/prd.md` · §3 Feature 1 y `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#15` (`SCRUM-2`).
* **Real:** Se aceptaron 150 caracteres, se ejecutó `GET .../rest/v1/professionals?select=id&slug=eq.aaa...150...` (`200` sin sesión), `"abcdefgh"` pasó al endpoint `POST .../auth/v1/signup` (`400`) y la UI mostró el mensaje crudo en inglés `Email address "qa-goldilocks@example.com" is invalid`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-registro-goldilocks-pass-debil-fail.png`
* `.context/testing/exploratory/ui/evidence/cuenta-y-acceso-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-2` | Escenario 3: Registro *Goldilocks* (`Nombre Completo` 150 chars) + clave débil `"abcdefgh"` + dominio `@example.com` (`#15`) | `SCRUM-34` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-registro-goldilocks-pass-debil-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* **Datos de prueba usados:** correo sintético rechazado `qa-goldilocks@example.com` (ninguna cuenta creada)
* **IDs de traza:** No emitidos por endpoints externos de Supabase (`rest/v1/professionals`, `auth/v1/signup`)
