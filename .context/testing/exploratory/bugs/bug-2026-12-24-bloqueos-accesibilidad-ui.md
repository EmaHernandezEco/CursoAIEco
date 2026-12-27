# Bug: [Bloqueos de Tiempo] Accesibilidad y UI: botón eliminar sin aria-label, enlace activo con href vacío y recorte de ícono en input date

**ID:** SCRUM-27
**Estado de sincronización:** Sincronizado con Jira
**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Severidad:** Baja
**Prioridad:** Baja

## Descripción
En `/dashboard/availability` se detectaron tres detalles de accesibilidad y pulido UI:
1. El botón de eliminar (solo ícono papelera) en cada tarjeta de `"Bloqueos Activos"` carece de `aria-label` o texto accesible.
2. El enlace activo `"Disponibilidad"` en la barra superior de navegación renderiza `href=""`.
3. En los inputs `type="date"` (`Fecha Inicio` y `Fecha Fin`), el ícono nativo de calendario se recorta levemente en el borde derecho dentro de la grilla de dos columnas.

## Pasos para Reproducir
1. Iniciar sesión en `https://cita-ai.vercel.app/login` con el usuario de prueba configurado en `.env` (`TEST_USER_EMAIL` / `TEST_USER_PASSWORD`).
2. Navegar a `/dashboard/availability` contando con al menos un bloqueo activo.
3. Inspeccionar el árbol de accesibilidad del botón eliminar en `"Bloqueos Activos"`, el atributo `href` del enlace `"Disponibilidad"` y la presentación de los inputs `Fecha Inicio` / `Fecha Fin`.

## Resultados
* **Esperado:** Los botones solo-ícono deben exponer nombre accesible (`aria-label`), los enlaces de navegación mantener su ruta válida (`/dashboard/availability`) y los selectores de fecha mostrarse sin recorte visual — según estándares de accesibilidad y usabilidad UI *(sin regla explícita en la documentación heredada; confirmar prioridad con Diseño/Producto)*.
* **Real:** El botón eliminar se expone como `button` sin nombre accesible, el enlace `"Disponibilidad"` muestra `/url: ""` y el ícono nativo de los campos de fecha queda parcialmente recortado.

## Evidencia
* `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png`
* `.context/testing/exploratory/ui/evidence/bloqueos-horarios-notes.md`
* `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`

## Trazabilidad
| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Accesibilidad de botón eliminar, `href=""` en nav activo y recorte en `input[type=date]` | `SCRUM-27` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png` |

## Referencia Cruzada
* **Sesión de origen:** `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
* **Datos de prueba usados:** cuenta descartable `qa-eco-20261223@mailinator.com` (`.env`)
* **IDs de traza:** No aplica (observación de DOM y renderizado en cliente)
