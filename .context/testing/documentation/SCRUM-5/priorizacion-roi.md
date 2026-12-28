# Priorización de Pruebas: Visualización y copia de URL pública en el panel (`SCRUM-5`)

**Historia:** `SCRUM-5` (Epic `SCRUM-1`)
**Fecha:** 2026-12-27
**Matriz de riesgos usada:** `.context/testing/test-plan-cuenta-y-acceso-del-profesional.md`

## Matriz de Priorización

| # | Escenario | Frec. | Crit. | Compl. | Score | Decisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | Visualización del bloque `"Tu enlace público de reservas"` en `/dashboard` con URL completa, `slug`, `"Abrir perfil"` y `"Copiar enlace"` | 1.0 | 0.8 | 1.0 | 2.8 | AUTOMATIZAR | Frecuente, evita regresión de consulta #1 de soporte (`#38/#44`), mitiga R4/R5 y trivial de automatizar. |
| 2 | Copia rápida al portapapeles con `"Copiar enlace"` (`"Copiado"` + `"Enlace copiado al portapapeles."`) | — | — | — | — | PROBAR ANTES DE DECIDIR | No ejecutado en sesión Fase 6 del 26/12 (pendiente validar también en móvil). Mitiga R5. |
| 3 | Degradación controlada ante permiso de portapapeles denegado (`NotAllowedError`) mostrando fallback manual | 0.6 | 0.6 | 0.8 | 2.0 | MANUAL | Mitiga R5 (Nivel 9 Medio — fallas de `clipboard` en móvil/sin permisos); regresión manual o script puntual. |
| 4 | Apertura de la URL pública copiada en contexto aislado sin sesión cargando el portal sin pedir contraseña | 1.0 | 0.8 | 1.0 | 2.8 | AUTOMATIZAR | Flujo central de publicación, mitiga R5/R4 y muy estable en Playwright. |
| 5 | Coherencia exacta entre el `slug` asignado, el mostrado en `/dashboard` y la URL copiada | 0.8 | 0.7 | 0.9 | 2.4 | MANUAL | Mitiga R4 (Nivel 12 Alto — divergencia de sufijo `-147`); regresión manual / cubierto dentro del E2E de escenario 1 y 4. |
| 6 | Estado `"Perfil público no disponible"` para profesional autenticado sin `slug` | — | — | — | — | PROBAR ANTES DE DECIDIR | Nunca se probó con cuenta autenticada sin `slug`. Mitiga R4. |

## Resumen
* **Candidatos a automatización:** 2
* **Regresión manual:** 2
* **Probar antes de decidir:** 2
* **Descartados:** 0

## Trazabilidad

| Historia (US) | Caso / escenario | Riesgo mitigado | Origen |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | Escenarios 1, 5, 6 | `R4` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |
| `SCRUM-5` | Escenarios 2, 3, 4 | `R5` (`test-plan-cuenta-y-acceso-del-profesional.md`) | `analisis-escenarios.md` |

## Sin cobertura
* Escenarios 2 (móvil/Fase 6) y 6 (profesional autenticado sin `slug`) quedan en **Probar antes de decidir**.
