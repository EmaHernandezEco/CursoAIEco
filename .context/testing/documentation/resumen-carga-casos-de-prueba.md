# Resumen de Carga de Casos de Prueba — Fase 7 (`Cita.ai`)

**Fecha:** 2026-12-27
**Proyecto Jira:** `SCRUM` (`https://hernandezemanuel11.atlassian.net/`)

## 1. Decisión de Ruta
* **Xray disponible:** NO
* **Ruta ejecutada:** **Ruta A (Jira sin Xray)** utilizando el tipo de actividad **`Test-Case`** (`id: 10009`, creado manualmente en el proyecto `SCRUM`, `hierarchyLevel: 0`, sin campos obligatorios adicionales incompatibles)
* **Tipo de vínculo aplicado:** `Relates` (`Test-Case` ↔ `Historia`) — **62/62 vinculados obligatoriamente**

## 2. Resultado de Carga (`SCRUM-44` a `SCRUM-105`)

| Epic | Historia | Keys creadas en Jira (`Test-Case`) | Automatizables (`Cucumber`) | Manuales | Vínculo `US <-> Test` | Carpeta local |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `SCRUM-1` | `SCRUM-2` | `SCRUM-44`, `SCRUM-45` | 1 | 1 | `Relates` (2/2) | `.context/testing/documentation/SCRUM-2/` |
| `SCRUM-1` | `SCRUM-3` | `SCRUM-46` a `SCRUM-50` | 5 | 0 | `Relates` (5/5) | `.context/testing/documentation/SCRUM-3/` |
| `SCRUM-1` | `SCRUM-4` | `SCRUM-51` a `SCRUM-54` | 1 | 3 | `Relates` (4/4) | `.context/testing/documentation/SCRUM-4/` |
| `SCRUM-1` | `SCRUM-5` | `SCRUM-55` a `SCRUM-58` | 2 | 2 | `Relates` (4/4) | `.context/testing/documentation/SCRUM-5/` |
| `SCRUM-6` | `SCRUM-10` | `SCRUM-59` a `SCRUM-64` | 5 | 1 | `Relates` (6/6) | `.context/testing/documentation/SCRUM-10/` |
| `SCRUM-6` | `SCRUM-11` | `SCRUM-65` a `SCRUM-75` | 6 | 5 | `Relates` (11/11) | `.context/testing/documentation/SCRUM-11/` |
| `SCRUM-6` | `SCRUM-12` | `SCRUM-76` a `SCRUM-78` | 3 | 0 | `Relates` (3/3) | `.context/testing/documentation/SCRUM-12/` |
| `SCRUM-6` | `SCRUM-13` | `SCRUM-79` a `SCRUM-84` | 3 | 3 | `Relates` (6/6) | `.context/testing/documentation/SCRUM-13/` |
| `SCRUM-7` | `SCRUM-14` | `SCRUM-85` a `SCRUM-90` | 3 | 3 | `Relates` (6/6) | `.context/testing/documentation/SCRUM-14/` |
| `SCRUM-7` | `SCRUM-15` | `SCRUM-91` a `SCRUM-96` | 4 | 2 | `Relates` (6/6) | `.context/testing/documentation/SCRUM-15/` |
| `SCRUM-7` | `SCRUM-16` | `SCRUM-97`, `SCRUM-98` | 2 | 0 | `Relates` (2/2) | `.context/testing/documentation/SCRUM-16/` |
| `SCRUM-8` | `SCRUM-17` | `SCRUM-99` a `SCRUM-102` | 3 | 1 | `Relates` (4/4) | `.context/testing/documentation/SCRUM-17/` |
| `SCRUM-9` | `SCRUM-20` | `SCRUM-103` a `SCRUM-105` | 2 | 1 | `Relates` (3/3) | `.context/testing/documentation/SCRUM-20/` |
| **Total** | **13 historias** | **`SCRUM-44` a `SCRUM-105` (62 casos)** | **40** | **22** | **62/62 vinculados** | **62 respaldos locales sincronizados** |

* **Errores o pendientes de subida:** Ninguno (`0` pendientes; `62/62` creados en Jira como `Test-Case`, vinculados a su historia mediante `Relates` y reflejados con su key real en local).

## 3. Pendiente para la Próxima Iteración (vuelve a Fase 6)

Los **46 escenarios** marcados como **`PROBAR ANTES DE DECIDIR`** en los 13 archivos `priorizacion-roi.md` (más las 5 historias sin sesión de Fase 6: `SCRUM-18`, `SCRUM-19`, `SCRUM-21`, `SCRUM-22`, `SCRUM-23`) permanecen abiertos y vuelven a Fase 6 (`.prompts/6-Testing Exploratorio/`) en cuanto se resuelvan sus bloqueadores:
1. **Entorno aislado (UAT/staging) con seed sintético y reset:** concurrencia simultánea (`N1`), rate limiting / fuerza bruta (`N2`), aislamiento RLS multi-profesional (`N3`), límite de 10 clientes (`N4`, `SCRUM-21`–`23`), `/reset-password` y colisiones de `slug`.
2. **Resolución de correos transaccionales (`SCRUM-43`):** flujo E2E completo de cancelación pública desde correo (`SCRUM-17`), confirmación/aviso (`SCRUM-18`) y aviso de cancelación (`SCRUM-19`).
3. **Acceso de solo lectura de QA a Supabase:** ejecución de las 12 consultas SQL diseñadas (`Q1`–`Q12`).
4. **Corrección de bloqueos funcionales en app:** persistencia de cancelación privada (`SCRUM-28`) y alta manual de clientes (`SCRUM-33`).
