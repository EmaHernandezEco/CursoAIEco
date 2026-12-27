# Bug: [Clientes] Botón "+ Nuevo Cliente" en /dashboard/clients es inoperativo, carece de disabled/aria-disabled y muestra plural incorrecto (#50)

**ID:** SCRUM-33
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Alta
**Prioridad:** Media

## Descripción
En `/dashboard/clients`, el botón `"+ Nuevo Cliente"` es un elemento visual inoperativo que simula estar deshabilitado únicamente mediante CSS (`opacity-50 cursor-not-allowed`), pero tiene `disabled: false`, `aria-disabled: null`, `title: ""` y ningún manejador de clic. Además, cuando hay un único cliente registrado, el encabezado muestra concordancia incorrecta (`"1 clientes registrados"`).

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba de `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Navegar a `/dashboard/clients`.
3. Inspeccionar las propiedades DOM del botón `"+ Nuevo Cliente"` (`disabled`, `aria-disabled`, `title`, clases CSS) y hacer clic sobre él.
4. Revisar el texto del contador de clientes con 1 registro existente.

## Resultados
* **Esperado:** El control `"+ Nuevo Cliente"` debería habilitar el alta manual de clientes o, mientras esté deshabilitado, exponer semántica accesible (`disabled`/`aria-disabled`) y un mensaje explicativo claro, además de usar pluralización correcta — según `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#50` y `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md` (`SCRUM-20`).
* **Real:** El botón solo aplica `opacity-50 cursor-not-allowed` con `disabled: false`, `aria-disabled: null`, `title: ""`, sin acción al hacer clic, y el contador indica `"1 clientes registrados"`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-nuevo-cliente-deshabilitado-fail.png`
* `.context/testing/exploratory/ui/evidence/agenda-disponibilidad-clientes-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-20` | Escenario 4: Inspección de `/dashboard/clients`: listado de clientes y botón `"+ Nuevo Cliente"` (`#50`) | `SCRUM-33` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-agenda-clientes-nuevo-cliente-deshabilitado-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`) con `1` cliente descartable (`QA Cliente Eco`)
* **IDs de traza:** No aplica (hallazgo de interfaz/DOM sin petición disparada)
