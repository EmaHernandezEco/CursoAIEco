# Análisis de Escenarios: Recuperación de contraseña del profesional (`SCRUM-4`)

**Historia:** `SCRUM-4` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Sesiones analizadas:**
* `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`

## Candidatos para Regresión

| # | Tipo | Escenario | Origen | Estado en la sesión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Funcional / Seguridad | Solicitud de recuperación en `/forgot-password` con correo no registrado mantiene respuesta anti-enumeración uniforme (`POST .../auth/v1/recover` → `200`) | `story.md` · Escenario 2 / Sesión UI (`Esc. 4`) | Ejecutado, PASS |
| 2 | Validación | Rechazo en cliente de correo vacío o con formato inválido (`"sin-arroba"`) en `/forgot-password` (`0` peticiones HTTP) | `story.md` · Escenario 3 / Sesión UI (`Esc. 4`) | Ejecutado, PASS |
| 3 | Resiliencia UI | Doble clic rápido (*Super User*) en `"Enviar enlace"` deshabilita el botón y dispara exactamente `1` petición `POST .../auth/v1/recover` | Sesión UI (`Esc. 4`) | Ejecutado, PASS |
| 4 | UX | Pantalla de confirmación `"Email enviado"` debe mostrar un único enlace claro de regreso a `/login` (sin enlaces duplicados) | Sesión UI (`Esc. 4`) / `SCRUM-36` | Ejecutado, FAIL (`SCRUM-36`: renderiza `"Volver al Login"` y `"Volver al inicio de sesión"`) |
| 5 | E2E | Restablecimiento completo en `/reset-password` con enlace vigente (< 1 hora) y nuevo login exitoso con la nueva clave | `story.md` · Escenario 1 / Sesión UI (`Esc. 8`) | No ejecutado |
| 6 | Seguridad / Caso borde | Rechazo de enlace de recuperación vencido (> 1 hora) o ya utilizado en `/reset-password` con opción de solicitar uno nuevo | `story.md` · Escenario 4 | Nunca se probó |
| 7 | Validación | Rechazo de contraseña débil (< 8 chars / sin mayúscula o número) en `/reset-password` sin invalidar el enlace vigente | `story.md` · Escenario 5 | Nunca se probó |
| 8 | Compatibilidad / Seguridad | Apertura del enlace PKCE de recuperación en otro navegador o dispositivo (escritorio ↔ móvil) y revocación de sesiones previas | Sesión UI (`Esc. 8`) / `inspeccion-SCRUM-4.md` | No ejecutado |

## Huecos de Cobertura

* **Segunda mitad completa del flujo (`/reset-password`, `story.md` · Escenarios 1, 4 y 5):** nunca ejecutada en Fase 6 para no modificar la contraseña activa de `.env` ni crear cuentas descartables adicionales en Producción.
* **Flujo PKCE multi-dispositivo y revocación de sesiones previas:** no probados (crítico porque un tercio del soporte histórico corresponde a contraseña olvidada).
* **Manejo de rate limit (`429`) o fallo `500` de Supabase Auth en `/forgot-password`:** nunca ejecutado.

## Descartados

* Ninguno *(todos los escenarios ejecutados en `Esc. 4` aportan cobertura de anti-enumeración, resiliencia y UX).*

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | Escenarios 1–3 (anti-enumeración, formato inválido y doble clic *Super User*) | — | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-4` | Escenario 4 (enlaces duplicados de regreso a `/login`) | `SCRUM-36` | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |
| `SCRUM-4` | Escenarios 5–8 (`/reset-password`, enlace vencido/usado, clave débil, PKCE multi-dispositivo) | — | `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md` |

## Sin cobertura

* **Cambio efectivo de contraseña en `/reset-password`, vencimiento >1 h, reutilización y PKCE multi-dispositivo (`Esc. 8`):** requieren una cuenta de prueba dedicada en entorno aislado (UAT/staging) para no alterar `.env` ni generar cuentas residuales en Producción.
