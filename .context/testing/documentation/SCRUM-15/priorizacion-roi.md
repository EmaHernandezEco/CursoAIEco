# Priorización de Pruebas: Creación de reserva sin cuenta (`SCRUM-15`)

**Historia:** `SCRUM-15` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-pagina-publica-y-auto-reserva-del-cliente.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Reserva exitosa sin cuenta (`POST /api/public/appointments` → `201`), reutilización de `client_id` y confirmación en `/booking/success` | 1.0 | 1.0 | 0.9 | 2.9 | AUTOMATIZAR | Flujo core de conversión en cada release, mitiga R1/R4 (Nivel 25/16) y estable en Playwright/API. |
| 2 | Rechazo `400` de nombre solo espacios (`"     "`), payload vacío `{}` y correo inválido (`"no-es-email"`) | 1.0 | 0.8 | 1.0 | 2.8 | AUTOMATIZAR | Mitiga R4 (Nivel 16 Alto — validaciones de entrada); rápido y determinista vía API/UI. |
| 3 | Doble clic rápido (*Super User*) en `"Confirmar Reserva"` envía exactamente `1` petición `POST` sin duplicar turno | 0.8 | 0.9 | 0.8 | 2.5 | MANUAL | Mitiga R3/R4 (Nivel 20/16 — evita dobles reservas por doble clic); mantener en regresión manual (score 2.5 en frontera). |
| 4 | `POST /api/public/appointments` con fecha/horario pasado (`2025-12-18 09:00`) debe rechazarse con `400` (`RN-03` — `SCRUM-29`) | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Mitiga R2 (Nivel 20 Crítico — `SCRUM-29`); verificación inmediata en API. |
| 5 | Intento de *mass assignment* inyectando `status: "cancelled"` en `POST /api/public/appointments` | 0.8 | 0.8 | 1.0 | 2.6 | AUTOMATIZAR | Mitiga R4 (seguridad de payload en endpoint público) y trivial de mantener en suite Newman/API. |
| 6 | Envío y recepción de correos de confirmación al cliente y aviso al profesional tras reservar (`SCRUM-43`) | 1.0 | 1.0 | 0.5 | 2.5 | MANUAL | Mitiga R4 (Nivel 16 Alto — falsa promesa en `/booking/success`, `SCRUM-43`); complejo de automatizar sin sandbox SMTP/Mailpit, mantener en regresión manual hasta habilitar buzón automatizable. |
| 7 | Límites `maxLength` en `"Nombre Completo"` y `"Correo Electrónico"` (`> 250` chars) y sanitización XSS | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (evitado en Producción para no corromper `clients.name` global). Mitiga R4. |
| 8 | Reserva con correo existente ingresando un nombre distinto (reserva para terceros `#40`) | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó ni definido por Producto. Mitiga R5. |
| 9 | Rate limiting ante ráfagas sobre `POST /api/public/appointments` (`N2`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (prohibido en Producción). Mitiga R4. |
| 10 | Auditoría SQL de constraints en `public.appointments` (`Q1`, `Q6`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado (sin acceso de lectura a Supabase). Mitiga R2/R3. |

## Resumen
* **Candidatos a automatización:** 4
* **Regresión manual:** 2
* **Probar antes de decidir:** 4
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-15` | Escenarios 1 | `R1` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-15` | Escenarios 4, 10 | `R2` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-15` | Escenarios 3, 10 | `R3` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-15` | Escenarios 1, 2, 3, 5, 6, 7, 9 | `R4` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-15` | Escenario 8 | `R5` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 7, 8, 9 y 10 quedan en **Probar antes de decidir** hasta contar con entorno aislado (UAT/staging) y rol de lectura en Supabase.
