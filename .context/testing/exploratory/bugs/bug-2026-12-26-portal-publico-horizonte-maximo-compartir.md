# Bug: [Portal Público] Selector de fecha sin horizonte máximo (ofrece slots a un año vista) y botón "Compartir perfil" sin feedback visible (#63)

**ID:** SCRUM-35
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Media
**Prioridad:** Media

## Descripción
En el portal público `/<slug>`, el selector `input[type="date"]` tiene el atributo `max=""` y el backend tampoco restringe la antelación máxima, permitiendo consultar y reservar horarios a un año vista (`2027-12-23`, 8 horarios ofrecidos) y reproduciendo el ticket `#63`. Además, hacer clic en el botón `"Compartir perfil"` no generó ningún feedback visual observable en navegador de escritorio.

## Pasos para Reproducir
1. Abrir `https://cita-ai.vercel.app/qa-curso-eco-2026-147` en navegador de escritorio.
2. Hacer clic en el botón `"Compartir perfil"` y comprobar si aparece un mensaje, toast o notificación.
3. Ingresar la fecha `2027-12-23` en el selector `input[type="date"]` (un año en el futuro).
4. Revisar la lista de horarios ofrecidos por `GET /api/public/availability`.

## Resultados
* **Esperado:** El sistema debería definir un límite de antelación máxima para reservas futuras (valor exacto pendiente de confirmación por Product Owner) y mostrar feedback claro al pulsar `"Compartir perfil"` — según `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · ticket `#63` y `.context/architecture/prd.md` · §3 Feature 4 (`SCRUM-14`).
* **Real:** El atributo `max` está vacío y el sistema ofreció 8 horarios disponibles para `2027-12-23`; pulsar `"Compartir perfil"` no mostró ningún feedback visual en escritorio.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-futuro-2027-compartir-fail.png`
* `.context/testing/exploratory/ui/evidence/portal-publico-reservas-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | Escenario 2: Botón `"Compartir perfil"` + consulta de fecha a 1 año vista (`2027-12-23` — `#63`) | `SCRUM-35` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-26-portal-publico-futuro-2027-compartir-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
* **Datos de prueba usados:** `slug: qa-curso-eco-2026-147` (`professional_id: b309e773-b0d9-439a-96c2-c6aff2346da7`), fecha consultada `2027-12-23`
* **IDs de traza:** No capturado para consulta `GET` de solo lectura (validar política de horizonte en Capa API)
