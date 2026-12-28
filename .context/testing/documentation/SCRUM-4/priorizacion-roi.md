# Priorización de Pruebas: Recuperación de contraseña del profesional (`SCRUM-4`)

**Historia:** `SCRUM-4` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-cuenta-y-acceso-del-profesional.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Solicitud en `/forgot-password` con correo no registrado mantiene respuesta anti-enumeración uniforme (`200`) | 1.0 | 0.8 | 0.9 | 2.7 | AUTOMATIZAR | Frecuente, mitiga R2 (Nivel 16 Alto — 1/3 del soporte) y fácil de automatizar sin alterar cuentas reales. |
| 2 | Rechazo en cliente de correo vacío o formato inválido (`"sin-arroba"`) sin peticiones HTTP | 0.8 | 0.6 | 1.0 | 2.4 | MANUAL | Mitiga R2 (Nivel 16 Alto, impacto secundario de validación); regresión manual o cubierto en suite de formularios. |
| 3 | Doble clic rápido (*Super User*) en `"Enviar enlace"` deshabilita botón y dispara exactamente `1` petición `recover` | 0.7 | 0.7 | 0.8 | 2.2 | MANUAL | Mitiga R2 (Nivel 16 Alto); verificación de resiliencia recomendada en regresión manual o smoke de release. |
| 4 | Pantalla `"Email enviado"` muestra un único enlace de regreso a `/login` (sin duplicado `SCRUM-36`) | 0.5 | 0.2 | 0.9 | 1.6 | MANUAL | Hallazgo UX de severidad baja (`SCRUM-36`, ligado a R2); verificar manualmente al corregir. |
| 5 | Restablecimiento completo en `/reset-password` con enlace vigente (`< 1 h`) y login con nueva clave | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (para no alterar credenciales `.env` en Producción). Mitiga R2. |
| 6 | Rechazo de enlace vencido (`> 1 h`) o reutilizado en `/reset-password` | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó. Mitiga R2. |
| 7 | Rechazo de contraseña débil en `/reset-password` sin invalidar enlace vigente | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó. Mitiga R2. |
| 8 | Apertura de enlace PKCE multi-dispositivo (escritorio ↔ móvil) y revocación de sesiones previas | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado. Mitiga R2. |

## Resumen
* **Candidatos a automatización:** 1
* **Regresión manual:** 3
* **Probar antes de decidir:** 4
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-4` | Escenarios 1–8 | `R2` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Los escenarios 5, 6, 7 y 8 (segunda mitad del flujo `/reset-password` y PKCE) quedan en **Probar antes de decidir** hasta contar con una cuenta dedicada en entorno aislado.
