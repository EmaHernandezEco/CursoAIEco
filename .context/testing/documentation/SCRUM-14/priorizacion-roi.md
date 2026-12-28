# Priorización de Pruebas: Consulta de disponibilidad en el portal público (`SCRUM-14`)

**Historia:** `SCRUM-14` (Epic `SCRUM-7`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-pagina-publica-y-auto-reserva-del-cliente.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Consulta pública de disponibilidad sin sesión en `/<slug>` (`GET /api/public/availability`) sin marketplace ni login | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Flujo central de entrada del cliente final, mitiga R1 (Nivel 25 Crítico) y 100 % automatizable. |
| 2 | Exclusión obligatoria de fechas y horarios pasados (`RN-03`) en selector UI y `GET /api/public/availability?date=2025-12-18` (`SCRUM-29`) | 1.0 | 1.0 | 1.0 | 3.0 | AUTOMATIZAR | Mitiga R2 (Nivel 20 Crítico — `SCRUM-29`); verificación inmediata y determinista en API/UI. |
| 3 | Límite de anticipación máxima (`max`) en selector y backend (`2027-12-23`, `#63`) y feedback de `"Compartir perfil"` (`SCRUM-35`) | 0.8 | 0.7 | 0.9 | 2.4 | MANUAL | Mitiga R5 (Nivel 12 Alto — `#63`, `SCRUM-35`); regresión manual hasta que Producto fije el tope exacto en días. |
| 4 | Manejo de parámetros faltantes, `professionalId` inválido y fecha `9999-99-99` devolviendo `400` JSON en español sin `500` (`SCRUM-41`) | 0.9 | 0.7 | 1.0 | 2.6 | AUTOMATIZAR | Mitiga R2/R5 (contrato API y robustez — `SCRUM-41`); ejecución trivial y rápida en Newman/API. |
| 5 | Día sin disponibilidad configurada (Sábado) muestra `"No hay horarios disponibles para este día."` | 0.7 | 0.5 | 0.9 | 2.1 | MANUAL | Estado vacío funcional estable; mantener en regresión manual (impacto medio sobre R5). |
| 6 | Acceso a `slug` inexistente devuelve HTTP `404` controlado | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en sesión Fase 6 del 26/12 (pendiente definir localización en español). Mitiga R5. |
| 7 | Visualización y selección táctil en dispositivos móviles reales (`390x844`) sin desborde horizontal | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en dispositivos móviles reales. Mitiga R5. |
| 8 | Latencia de `GET /api/public/availability` bajo umbral objetivo `< 500 ms` (`B1`: `1171 ms`) | 0.8 | 0.6 | 0.7 | 2.1 | MANUAL | Mitiga R1 (rendimiento/caché); monitorear manualmente o con k6 cuando existan SLA acordados. |

## Resumen
* **Candidatos a automatización:** 3
* **Regresión manual:** 3
* **Probar antes de decidir:** 2
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-14` | Escenarios 1, 8 | `R1` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-14` | Escenarios 2, 4 | `R2` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |
| `SCRUM-14` | Escenarios 3, 4, 5, 6, 7 | `R5` (`test-plan-pagina-publica-y-auto-reserva-del-cliente.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 6 y 7 quedan en **Probar antes de decidir** (falta matriz móvil real y verificación de `404` localizado en Fase 6).
