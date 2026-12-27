# Bug: [Disponibilidad Pública] GET /api/public/availability devuelve HTTP 500 vacío ante fecha inválida, 200 [] con UUID malformado y error en inglés

**ID:** SCRUM-41
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Media
**Prioridad:** Media

## Descripción
El endpoint `GET /api/public/availability` maneja de forma inconsistente los parámetros de entrada inválidos: falla con HTTP `500` sin body (`content-type: null`) al recibir una fecha inexistente (`9999-99-99`), responde `200 []` ante un `professionalId` que no es UUID (`invalid-id`) y devuelve errores en inglés (`"Missing parameters"`) cuando faltan parámetros.

## Pasos para Reproducir
1. Enviar `GET https://cita-ai.vercel.app/api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=9999-99-99`.
2. Enviar `GET https://cita-ai.vercel.app/api/public/availability?professionalId=invalid-id&date=2026-12-31`.
3. Enviar `GET https://cita-ai.vercel.app/api/public/availability` sin parámetros.

## Resultados
* **Esperado:** El servidor debería validar el formato UUID de `professionalId` y la validez de `date` (`YYYY-MM-DD`) devolviendo HTTP `400 Bad Request` en JSON consistente y en español, sin lanzar `500` — según `.context/architecture/system-design.md` · §4 y `.context/architecture/prd.md` · §3 Feature 4 (`SCRUM-14`).
* **Real:** `date=9999-99-99` devolvió `500` con body vacío (`""`, `content-type: null`), `professionalId=invalid-id` devolvió `200 []` (`591 ms`) y la llamada sin parámetros devolvió `400 {"error":"Missing parameters"}`.

## Evidencia
* `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
* `.context/testing/exploratory/api/postman/collections/exploratory-cita-ai-api.postman_collection.json`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | Casos `B3`, `B4` y `B5`: Parámetros ausentes, `professionalId` inválido y fecha `9999-99-99` en `GET /api/public/availability` | `SCRUM-41` | `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
* **Datos de prueba usados:** `professionalId` descartable `b309e773-b0d9-439a-96c2-c6aff2346da7` y entradas sintéticas inválidas
* **IDs de traza:** `x-vercel-id: gru1::iad1::kmjl7-1798332530630-3efdc3932f00` (`B5`); `gru1::iad1::t7gtf-1798332530039-8540addd2af5` (`B4`); `gru1::iad1::t7gtf-1798332529850-195711322c11` (`B3`)
