# Bug: [Recuperación de Contraseña] Pantalla de confirmación en /forgot-password renderiza dos enlaces redundantes de regreso al login

**ID:** SCRUM-36
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Baja
**Prioridad:** Baja

## Descripción
Al solicitar el enlace de recuperación de contraseña en `/forgot-password`, la pantalla de confirmación `"Email enviado"` presenta dos enlaces redundantes con textos distintos que navegan al mismo destino (`/login`): `"Volver al Login"` y `"Volver al inicio de sesión"`.

## Pasos para Reproducir
1. Abrir `https://cita-ai.vercel.app/forgot-password`.
2. Ingresar un correo con formato válido (p. ej. `qa-superuser-20261226@mailinator.com`) y hacer clic en `"Enviar enlace"`.
3. Inspeccionar los enlaces visibles en la vista de confirmación `"Email enviado"`.

## Resultados
* **Esperado:** La pantalla de confirmación debería presentar un único enlace claro y consistente en español para regresar a `/login` — según `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` (consistencia UX de `SCRUM-4`).
* **Real:** Se renderizan simultáneamente dos enlaces apuntando a `/login`: `"Volver al Login"` y `"Volver al inicio de sesión"`.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-forgot-password-superuser-pass.png`
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | Escenario 4: Recuperación `/forgot-password` (vista de confirmación tras envío) | `SCRUM-36` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-cuenta-y-acceso-forgot-password-superuser-pass.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
* **Datos de prueba usados:** correo sintético descartable `qa-superuser-20261226@mailinator.com`
* **IDs de traza:** No emitidos por Supabase Auth (`POST .../auth/v1/recover` → `200`)
