# Sesión Exploratoria UI: Bloqueos manuales de horarios y feriados (`SCRUM-11`)

**Fecha:** 2026-12-24
**Entorno:** Producción (`https://cita-ai.vercel.app/`)
**Duración:** 35 minutos
**Modo de ejecución:** Playwright MCP
**Cuenta de prueba:** `.env` (`TEST_USER_EMAIL`: `qa-eco-20261223@mailinator.com`, contraseña referenciada en `.env` vía `TEST_USER_PASSWORD`, sin exposición en claro)
**Misión:** Encontrar inconsistencias funcionales, de validación, usabilidad y layout en el flujo de creación, visualización y eliminación de bloqueos de tiempo (`SCRUM-11`, `/dashboard/availability`), aplicando heurísticas de datos vacíos/límites, *Goldilocks* + caracteres especiales/XSS, *Super User* (doble clic rápido) y *Back Button*, respetando los límites de Producción (sin carga masiva y eliminando al cierre cada bloqueo temporal creado).

> **Advertencia de entorno:** Según `.context/infrastructure/environments.md`, **Producción** es el único ambiente activo confirmado y no cuenta con restauración propia. Todos los bloqueos temporales creados durante los escenarios 4, 5, 6 y 7 en la cuenta descartable fueron eliminados inmediatamente mediante `DELETE /api/availability/blocks`, dejando el panel en su estado inicial exacto. Los escenarios de concurrencia/carga masiva y fallos `500` de servidor quedaron diseñados pero marcados `No ejecutado`.

## Escenarios Probados

| # | Escenario | Resultado | Evidencia |
| :--- | :--- | :--- | :--- |
| 1 | Validación de campos vacíos (`Fecha Inicio` / `Fecha Fin`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-campos-vacios-pass.png` |
| 2 | Rango límite igual (`inicio == fin`: `26/12/2026 10:00–10:00`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-rango-igual-pass.png` |
| 3 | Rango invertido (`fin < inicio`: `26/12/2026 15:00–14:00`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-rango-invertido-pass.png` |
| 4 | Creación de bloqueo en fecha completamente pasada (`10/01/2025`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png` |
| 5 | *Goldilocks* (260 caracteres) + caracteres especiales / payload XSS en `Motivo (Opcional)` | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-goldilocks-xss-fail.png` |
| 6 | *Super User* (doble clic rápido en `"Crear Bloqueo"`) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-super-user-doble-clic-pass.png` |
| 7 | Cancelar diálogo nativo `confirm` de eliminación + heurística *Back Button* (`/dashboard` → Atrás) | PASS | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-cancelar-borrado-back-button-pass.png` |
| 8 | Consistencia visual de bloqueo existente superpuesto con turno confirmado (`#52`, `#58`) | FAIL | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-conflicto-turno-confirmado-fail.png` |
| 9 | Concurrencia y carga masiva de bloqueos solapados | No ejecutado | — *(prohibido en Producción sin entorno aislado ni restauración)* |
| 10 | Manejo de error HTTP `500` / caída de red en `POST` y `DELETE /api/availability/blocks` | No ejecutado | — *(sin entorno de pruebas ni inyección controlada en servidor)* |

## Defectos Encontrados

* **D1 (Funcional / Validación — Media):** El formulario de `"Bloqueos de Tiempo"` y el endpoint `POST /api/availability/blocks` permiten crear y persistir bloqueos en fechas completamente pasadas (`2025-01-10`, hace casi dos años). Los campos `Fecha Inicio` y `Fecha Fin` carecen de atributo `min` (`min=""`) y el backend respondió `200 OK` guardando el registro en `"Bloqueos Activos"`.
* **D2 (UX / Layout / Validación — Media-Alta):** El campo `Motivo (Opcional)` carece de límite de longitud (`maxLength: -1` en cliente y sin rechazo en backend). Aunque React escapó correctamente el payload XSS (`<img src=x onerror=...> <script>alert(1)</script>` no se ejecutó), una cadena larga continua (260 caracteres) desborda horizontalmente la tarjeta de `"Bloqueos Activos"`, se superpone sobre la columna derecha y rompe el ancho total de la página desplazando el botón de eliminar fuera del viewport.
* **D3 (Regla de negocio / Riesgo Crítico — `#52`, `#58`):** El bloqueo activo `"Vacaciones sobre turno confirmado"` (`24/12/26, 9:00 a. m. - 11:00 a. m.`) se muestra en `"Bloqueos Activos"` sin ninguna advertencia ni indicador visual de conflicto pese a solaparse con el turno confirmado de las `10:00` en `/dashboard`.
* **D4 (Accesibilidad y pulido UI — Baja):** (a) El botón de eliminar (ícono tacho) de cada tarjeta en `"Bloqueos Activos"` carece de nombre accesible (`aria-label`), (b) el enlace activo `"Disponibilidad"` en la barra superior renderiza `href=""`, y (c) el ícono nativo de calendario de los inputs `Fecha Inicio`/`Fecha Fin` se recorta levemente en la grilla estrecha de dos columnas.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-11` | Escenario 1: Validación de campos vacíos (`Fecha Inicio` / `Fecha Fin`) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-campos-vacios-pass.png` |
| `SCRUM-11` | Escenario 2: Rechazo de rango igual (`inicio == fin`) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-rango-igual-pass.png` |
| `SCRUM-11` | Escenario 3: Rechazo de rango invertido (`fin < inicio`) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-rango-invertido-pass.png` |
| `SCRUM-11` | Escenario 4: Bloqueo en fecha completamente pasada (`10/01/2025`) | `SCRUM-24` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png` |
| `SCRUM-11` | Escenario 5: *Goldilocks* (260 chars) + caracteres especiales / XSS en `Motivo (Opcional)` | `SCRUM-25` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-goldilocks-xss-fail.png` |
| `SCRUM-11` | Escenario 6: *Super User* (doble clic rápido en `"Crear Bloqueo"`) | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-super-user-doble-clic-pass.png` |
| `SCRUM-11` | Escenario 7: Cancelar diálogo `confirm` + navegación *Back Button* | — | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-cancelar-borrado-back-button-pass.png` |
| `SCRUM-11` | Escenario 8: Bloqueo existente sobre turno confirmado sin advertencia (`#52`, `#58`) | `SCRUM-26` (`#52`/`#58`) | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-conflicto-turno-confirmado-fail.png` |
| `SCRUM-11` | Accesibilidad de botón eliminar, `href=""` en nav activo y recorte en `input[type=date]` | `SCRUM-27` | `.context/testing/exploratory/ui/evidence/screenshots/2026-12-24-bloqueos-horarios-fecha-pasada-fail.png` |

## Sin cobertura

* **Escenario 9 (Concurrencia y carga masiva de bloqueos solapados):** No ejecutado. Producción es el único entorno disponible y carece de copia de seguridad o script de restauración; ejecutar carga masiva o concurrencia sostenida violaría las restricciones operativas acordadas.
* **Escenario 10 (Respuesta HTTP `500` o corte de red real del servidor):** No ejecutado. Requiere entorno aislado o control del backend para provocar un fallo real sin afectar usuarios reales.
* **Validación en servidor de rangos iguales o invertidos (`end_time <= start_time`):** En UI la validación ocurre completamente en cliente (`0` peticiones enviadas a `/api/availability/blocks`), por lo que queda pendiente verificar directamente en la capa API si el backend valida el rango al recibir un `POST` directo.
* **Comportamiento en viewports móviles reales:** La sesión se ejecutó en viewport de escritorio (Playwright Chromium); falta matriz oficial de compatibilidad móvil según `.context/infrastructure/environments.md`.
* **Datos personales:** No se utilizaron ni registraron datos personales reales; toda la sesión operó exclusivamente sobre la cuenta descartable sintética `qa-eco-20261223@mailinator.com`.

## Transferencia UI -> API/DB

### Acciones Disparadoras

* Clic en `"Crear Bloqueo"` con rango válido o fecha pasada → `POST https://cita-ai.vercel.app/api/availability/blocks` (devolvió `200 OK` en lugar de `201 Created`) + refresco RSC `GET /dashboard/availability?_rsc=...` → inserción en `public.time_blocks`.
* Clic en botón eliminar + aceptar diálogo nativo `"¿Estás seguro de eliminar este bloqueo?"` → `DELETE https://cita-ai.vercel.app/api/availability/blocks?id=<uuid>` (devolvió `200 OK`, cuerpo `{"success":true}`) + refresco RSC → borrado en `public.time_blocks`.
* Clic en botón eliminar + cancelar diálogo nativo (`dismiss`) → `0` peticiones HTTP; el registro permanece intacto.
* Clic en `"Crear Bloqueo"` con campos vacíos, rango igual o rango invertido → `0` peticiones HTTP (validación exclusivamente en frontend; pendiente validar robustez directa en API).
* **Nota adicional para API:** Una segunda petición `DELETE /api/availability/blocks?id=694e5b27-ccc3-426b-b878-6143f329b2a9` sobre un UUID ya borrado devolvió `200 OK` (`{"success":true}`) en lugar de `404 Not Found`.

### Datos de Prueba Utilizados

* `email`: `qa-eco-20261223@mailinator.com` (credenciales almacenadas en `.env`, sin exposición en claro)
* `professional_id`: `b309e773-b0d9-439a-96c2-c6aff2346da7`
* `slug`: `qa-curso-eco-2026-147`
* `block_id` temporales creados y eliminados durante la sesión:
  * Fecha pasada (`2025-01-10T12:00:00Z`–`14:00:00Z`): `92d2be72-cc3c-493e-9b15-b0b873e63961` (eliminado)
  * Goldilocks 260 chars + XSS (`2026-12-28T17:00:00Z`–`18:00:00Z`): `403e0faf-b6bf-4e2d-bb61-ff908a9b42ae` (eliminado)
  * Super User doble clic (`2026-12-29T13:00:00Z`–`14:00:00Z`): `694e5b27-ccc3-426b-b878-6143f329b2a9` (eliminado)
* Bloqueo preexistente mantenido intacto: `"Vacaciones sobre turno confirmado"` (`2026-12-24 09:00–11:00` hora local UTC-3)

### Trazas Observadas

* `x-vercel-id` (`POST` fecha pasada `#48`): `gru1::iad1::k74m4-1798090485832-242b5c3044d0`
* `x-vercel-id` (`DELETE` fecha pasada `#50`): `gru1::iad1::h4sn7-1798090488074-e2b9e69a7ed7`
* `x-vercel-id` (`POST` Goldilocks/XSS `#52`): `gru1::iad1::h4sn7-1798090489449-d611fa5977ac`
* `x-vercel-id` (`POST` Super User `#56`): `gru1::iad1::q9s48-1798090492997-4f2305a40b6b`
* `x-vercel-id` (`DELETE` repetido `#63`): `gru1::iad1::h4sn7-1798090501232-4f77e6955abe`
* `correlationId`: No devuelto por la aplicación en cabeceras HTTP.
