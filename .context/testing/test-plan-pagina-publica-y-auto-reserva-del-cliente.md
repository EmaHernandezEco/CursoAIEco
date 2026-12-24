# Plan de Pruebas: Página pública y auto-reserva del cliente

**Epic:** SCRUM-7 (`SCRUM-14`, `SCRUM-15`, `SCRUM-16`)
**Fecha:** 24/12/2026

## 1. Matriz de Riesgos del Producto
| ID | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Nivel | Mitigación |
| :--- | :--- | :---: | :---: | :--- | :--- |
| R1 | **Dobles reservas por condición de carrera (sin transacción atómica):** `04-notas-tecnicas.md` confirma que `POST /api/public/appointments` realiza lectura y escritura separadas; dos reservas simultáneas pueden superar la doble verificación y superponerse (`SCRUM-16`, `#33`). | 4 | 5 | 20 (Crítico) | Pruebas automatizadas de concurrencia (solicitudes `POST` simultáneas con **k6** o **Promise.all** sobre el mismo slot) y verificación de restricción/transacción en PostgreSQL. |
| R2 | **Superposición o desfasaje por zonas horarias (`#35`):** clientes en Argentina, México o Chile reservando contra un mismo profesional ya produjeron turnos duplicados; la causa del primer caso (`#33`) sigue sin confirmarse (`transcripcion-reunion-2026-05-19.md`). | 4 | 5 | 20 (Crítico) | Pruebas E2E multi-huso con `timezoneId` en Playwright (`America/Mexico_City`, `America/Santiago`, `America/Argentina/Buenos_Aires`) e inspección de timestamps almacenados. |
| R3 | **Abuso / spam de reservas por ausencia de rate limiting y doble clic:** `04-notas-tecnicas.md` confirma que `POST /api/public/appointments` no tiene rate limiting y los correos son síncronos, lo que expone a vaciado malicioso de agenda o duplicados por doble clic (`SCRUM-15`). | 4 | 4 | 16 (Alto) | Pruebas de resiliencia de doble clic en UI, pruebas de ráfaga controlada en entorno aislado y revisión de controles anti-abuso con Desarrollo. |
| R4 | **Reserva accidental muy a futuro (`#63`) y falta de validaciones especificadas (`prd.md` §4):** no existe tope de anticipación máxima ni contrato formal de errores del formulario público (`SCRUM-14`, `SCRUM-15`). | 4 | 3 | 12 (Alto) | Pruebas de valores límite de fechas (hoy, pasado, +1 año), formatos inválidos de nombre/correo y validación backend de `RN-03` (horarios pasados). |
| R5 | **Sobrescritura o confusión de identidad por `clients.email` único global y reservas para terceros (`#40`):** un correo que reserva con distinto nombre (ej. madre reservando para dos hijos o con dos profesionales) comparte un único registro `clients` (`04-notas-tecnicas.md`). | 3 | 3 | 9 (Medio) | Pruebas de integración con el mismo correo y distinto nombre en dos reservas consecutivas y con dos profesionales diferentes. |

## 2. Niveles de Prueba (Pyramid)
* **Unitarias** *(hoy **0 tests automatizados**; herramienta sugerida: **Vitest / Jest** — hipótesis)*:
  * Cálculo de slots públicos disponibles excluyendo horarios pasados (`RN-03`), turnos `confirmed` y `time_blocks`.
  * Validación de payloads de reserva (nombre, formato de correo, `start_time` futuro) y conversión de zonas horarias.
* **Integración** *(herramienta sugerida: **Postman / Newman** + script de concurrencia / **k6** — hipótesis)*:
  * `GET /api/public/availability`: respuesta correcta sin sesión, manejo de `professionalId` inexistente, profesional sin reglas y cambio inmediato tras crear/cancelar turno (`RN-01`).
  * `POST /api/public/appointments`: creación exitosa (`201`), rechazo de horario pasado (`RN-03`), rechazo de slot ocupado (`RN-02`), reutilización de cliente existente en `clients.email`, y prueba de 2–10 peticiones simultáneas sobre el mismo slot.
* **E2E (UI)** *(herramienta sugerida: **Playwright**)*:
  * Acceso en contexto aislado (sin sesión) a `https://cita-ai.vercel.app/<slug>`, selección de fecha y horario, alta con nombre y correo y llegada a `/booking/success` (`SCRUM-14`, `SCRUM-15`).
  * Colisión `RN-02` con dos contextos simultáneos comprobando mensaje exacto (`"¡Casi! Parece que alguien más reservó este horario. Por favor, elegí otro."`), actualización del calendario y conservación de datos ingresados (`SCRUM-16`).
  * Navegación desde `slug` inexistente y pruebas en viewport móvil (`390×844`) y distintos `timezoneId`.

## 3. Pruebas No Funcionales
* **Seguridad**:
  * Verificar que `POST /api/public/appointments` no permita inyectar `status` arbitrario, modificar turnos de otros clientes ni consultar datos privados de `clients` o `appointments` sin sesión (políticas RLS).
  * Evaluar ausencia de rate limiting y riesgo de saturación de agenda pública (solo en entorno aislado).
* **Performance**:
  * `prd.md` §5 y `04-notas-tecnicas.md` aclaran que no hay SLA aprobados (las mediciones históricas del desarrollador —página pública < 2 s, API 300–500 ms p95, ~100 usuarios concurrentes— son solo referencias no acordadas). Además, los correos síncronos agregan latencia (~894 ms observado en `POST /api/public/appointments` el 23/12/2026). Medir p95 y concurrencia real con **k6** cuando haya entorno aislado.
* **Compatibilidad móvil**:
  * Verificar usabilidad táctil del selector de fecha y botones de slots en dispositivos móviles reales/emulados (matriz oficial aún sin definir).

## 4. Necesidades de Entorno y Datos
> **Producción** (`https://cita-ai.vercel.app/`) es el único entorno activo en `environments.md`. Ejecutar pruebas de concurrencia, ráfagas (rate limit) o carga sobre Producción contaminaría datos reales y dispararía correos reales.

| Necesidad | Entorno | ¿Disponible hoy? | Referencia |
| :--- | :--- | :--- | :--- |
| Entorno aislado con PostgreSQL/Supabase dedicado para pruebas de concurrencia y carga | Entorno aislado *(inexistente hoy)* | **No (Bloqueante)** | `environments.md` · §2 y §5; `test-data-strategy.md` · §1 y §5 |
| Profesional sintético con agenda semanal abierta, duración configurada y < 10 clientes | Entorno aislado | **No** | `test-data-strategy.md` · §2 y §3 (sin seed ni usuarios fijos) |
| Correos sintéticos / descartables reutilizables sin llegar al tope de 10 clientes ni enviar correos externos reales | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §3 y §4 |
| Acceso de lectura a la tabla `appointments` para verificar ausencia de solapamientos y timestamps UTC/locales | Entorno aislado | **No (Bloqueante)** | `test-data-strategy.md` · §1 (QA sin acceso directo a DB) |

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Alcance de `SCRUM-7` y criterios de `SCRUM-14`..`SCRUM-16` | `.context/PBI/epics/EPIC-SCRUM-7-pagina-publica-y-auto-reserva-del-cliente/epic.md` y sus `story.md` |
| Ausencia de transacción atómica, ausencia de rate limiting, `clients.email` único global y mediciones no acordadas de performance | `.context/Confluence-corporativo/04-notas-tecnicas.md`; `.context/architecture/system-design.md` |
| Incidentes `#33`, `#35`, `#41`, `#63` y `#40`; falta de validaciones especificadas | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md`; `.context/architecture/prd.md` · §4 y §5 |
| Respuesta `201` (894 ms) de `POST /api/public/appointments` y redirección a `/booking/success` | Observado en el registro de red durante la exploración de `SCRUM-11`/`SCRUM-17` el 23/12/2026 |
| Entornos y falta de seed/acceso DB/reset | `.context/infrastructure/environments.md`; `.context/infrastructure/test-data-strategy.md` |
| Herramientas (Vitest/Jest, Postman/Newman, k6) y prueba de 2–10 peticiones simultáneas | **Hipótesis** — propuesta de estrategia QA sin documento que lo establezca |

## Contradicciones detectadas
* **Causa de los turnos duplicados (`#33`):** `06-tickets-soporte-resumen.md` (#33) y `resumen-automatico-reunion-2026-05-19.md` atribuyen ambos casos a zona horaria y los dan por resueltos; `transcripcion-reunion-2026-05-19.md` (`00:03:16`–`00:03:58`) aclara que la causa del primero nunca se confirmó. Se toma la transcripción y el riesgo permanece abierto.
* **Cifras de rendimiento como objetivo vs. medición:** `04-notas-tecnicas.md` advierte que Producto tomó sus mediciones como objetivos acordados; `prd.md` §5 confirma que no hay objetivos de rendimiento aprobados.

## Preguntas abiertas
* **Bloqueante de entorno:** ¿Cuándo estará disponible un entorno aislado para ejecutar pruebas de concurrencia, rate limiting y zonas horarias sin impactar Producción?
* ¿Cuál fue la causa raíz del primer caso de turno duplicado (`#33`) y cuándo se implementará una transacción atómica o constraint de exclusión en PostgreSQL?
* ¿Cuál será el tope de anticipación máxima para reservar (`#63`) y las validaciones/errores exactos del formulario público (`SCRUM-15`)?
* ¿Cómo se resolverá el caso de reserva para un tercero (`#40`) dado que `clients.email` es único globalmente?
* ¿Qué objetivos formales de latencia, concurrencia y compatibilidad móvil aprueba el equipo?
