# Bug: [Bloqueos de Tiempo] Motivo largo sin espacios desborda el layout de Bloqueos Activos y desplaza el botón eliminar fuera del viewport

**ID:** SCRUM-25
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Alta
**Prioridad:** Media

## Descripción
En `/dashboard/availability`, el campo `Motivo (Opcional)` no aplica límite máximo de caracteres en cliente (`maxLength: -1`) ni en backend (`POST /api/availability/blocks`). Aunque el payload XSS probado fue correctamente escapado por React (no ejecutó JavaScript), una cadena de 260 caracteres sin espacios desborda horizontalmente la tarjeta en `"Bloqueos Activos"`, pisa la columna `"Horario Semanal Recurrente"` y expande todo el viewport horizontal, desplazando el botón de eliminar fuera de pantalla.

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Navegar a `/dashboard/availability`.
3. En `"Bloqueos de Tiempo"`, completar una fecha futura válida (`28/12/2026`, `14:00` a `15:00`).
4. Ingresar en `Motivo (Opcional)` una cadena de 260 caracteres que contenga un bloque continuo sin espacios.
5. Hacer clic en `"Crear Bloqueo"`.

## Resultados
* **Esperado:** El campo `Motivo (Opcional)` debería limitar la longitud máxima o envolver/truncar el texto dentro de la tarjeta (`break-words` / `overflow-hidden`) sin romper el layout ni desplazar acciones críticas — según `.context/testing/inspections/inspeccion-SCRUM-11.md` · Defectos 3 y 4 *(tope exacto de 200 caracteres propuesto como hipótesis pendiente de confirmar)*.
* **Real:** `POST /api/availability/blocks` devolvió HTTP `200 OK` aceptando 260 caracteres (`id: 403e0faf-b6bf-4e2d-bb61-ff908a9b42ae`), el texto rompió el contenedor de `"Bloqueos Activos"`, se superpuso sobre la columna derecha y generó un scroll horizontal masivo desplazando el botón de eliminar al extremo derecho *(eliminado tras la prueba)*. El payload XSS sí quedó escapado de forma segura.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-goldilocks-xss-fail.png`
* `.context/testing/exploratory/ui/evidence/bloqueos-horarios-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenario 5: *Goldilocks* (260 caracteres) + caracteres especiales / payload XSS en `Motivo (Opcional)` | `SCRUM-25` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-goldilocks-xss-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`), `professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`, motivo sintético de 260 caracteres (eliminado tras la prueba)
* **IDs de traza:** `x-vercel-id`: `gru1::iad1::h4sn7-1798090489449-d611fa5977ac` / `correlationId`: no emitido
