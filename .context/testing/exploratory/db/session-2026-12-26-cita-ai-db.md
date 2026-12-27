# Validación de Datos (capa DB) — Cita.ai

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/` — Supabase PostgreSQL)
**Origen de los datos:** Producción real (datos de personas reales; según `.context/infrastructure/test-data-strategy.md`, UAT histórico dejó de usarse y solo anonimizaba parcialmente `clients` dejando PII real en `professionals`)
**Modo de ejecución:** Solo consultas entregadas *(sin MCP de base de datos conectado y sin acceso directo de QA a Supabase)*

> ⚠️ **Advertencia obligatoria de entorno productivo y PII:** El único ambiente activo confirmado (`environments.md`, `test-data-strategy.md`) es **Producción con datos reales de usuarios**. Ninguna consulta de este documento fue ejecutada contra la base. Cuando QA cuente con acceso autorizado de **solo lectura** (preferentemente en un entorno aislado o con rol de mínimo privilegio), todas las consultas de abajo operan estrictamente en modo `SELECT` filtradas por claves técnicas de la cuenta descartable o por catálogos del sistema (`pg_policies`, `pg_constraint`, `pg_indexes`, `pg_class`). **Nunca copiar nombres ni correos reales a los reportes:** registrar únicamente conteos, estados y claves técnicas.

## Fuente de Entrada

* Documentos UI + API (handoffs de Fase 6) + arquitectura y estrategia de datos:
  * `.context/infrastructure/environments.md`
  * `.context/infrastructure/test-data-strategy.md`
  * `.context/architecture/system-design.md` (§3 Modelo de datos y §6 Deuda técnica)
  * `.context/testing/exploratory/handoffs/api-to-db-2026-12-26-cita-ai.md`
  * `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-24-bloqueos-horarios.md`
  * `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-cuenta-y-acceso.md`
  * `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-portal-publico-reservas.md`
  * `.context/testing/exploratory/handoffs/ui-to-api-db-2026-12-26-agenda-disponibilidad-clientes.md`

## Mapeo UI/API -> DB Utilizado

| Tabla / Catálogo objetivo | Operación auditada | Clave técnica de búsqueda | IDs de traza relacionados |
| :--- | :--- | :--- | :--- |
| `public.appointments` | `INSERT`, `UPDATE`, `SELECT` (`SCRUM-28`, `SCRUM-29`, `SCRUM-30`, `SCRUM-38`) | `professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'`, `id IN ('ac4963ac-7560-489f-a008-19f603709c24', 'bc2cccca-830a-4015-acc1-519d5ae3c17b')` | `gru1::iad1::8dhdv-1798332540952-29ac154bfcbf`, `gru1::iad1::d5558-1798332541980-a82749794a15`, `gru1::iad1::z6nmz-1798332528185-33dc65a553c9`, `gru1::iad1::js642-1798331201863-8aae45bb446c` |
| `public.availability_rules` | `DELETE` + `INSERT` no transaccional (`SCRUM-39`) | `professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'` | `gru1::iad1::xszl5-1798332539896-c0be1293f860`, `gru1::iad1::x2xlv-1798332735024-a0309134490b` |
| `public.time_blocks` | `INSERT`, `DELETE`, `CHECK` (`SCRUM-24`, `SCRUM-25`, `SCRUM-26`, `SCRUM-40`, `SCRUM-42`) | `professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'`, bloqueos temporales `92d2be72-...`, `403e0faf-...`, `694e5b27-...`, bloqueo activo `94604252-...` | `gru1::iad1::srmnq-1798332539052-57242e482c4a`, `gru1::iad1::k74m4-1798090485832-242b5c3044d0` |
| `public.clients` | `SELECT`, conteo de clientes únicos (`SCRUM-20`, `SCRUM-21`) | `id = '7ba7a486-ca6a-4697-b996-969b4c3fc80c'` (sin proyectar PII real) | `gru1::iad1::dqxlp-1798332538092-a6e215536892` |
| `public.professionals` / `auth.sessions` | `SELECT` anónimo (`SCRUM-34`), revocación logout (`SCRUM-32`) | `id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'` | No emitidos por Supabase Auth |
| `pg_policies`, `pg_constraint`, `pg_indexes`, `pg_class` | Auditoría de RLS, constraints e índices (`system-design.md` §3 y §6) | `schemaname = 'public'` | Aplica a toda la capa de datos |

## Consultas Diseñadas (Solo Lectura — No Ejecutadas)

> Todas las consultas son estrictamente `SELECT`. El detalle completo de criterios de aceptación esperados por consulta se documenta también en `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md`.

```sql
-- Q1: Estado persistido de las citas descartables tras cancelación privada (SCRUM-28) vs. pública (SCRUM-38) y fecha pasada (SCRUM-29)
SELECT id, professional_id, client_id, start_time, end_time, status, created_at
FROM public.appointments
WHERE id IN (
  'ac4963ac-7560-489f-a008-19f603709c24',
  'bc2cccca-830a-4015-acc1-519d5ae3c17b'
)
ORDER BY start_time;

-- Q2: Políticas RLS sobre public.appointments (diagnóstico causa raíz SCRUM-28 UPDATE y SCRUM-30 SELECT anon)
SELECT schemaname, tablename, policyname, permissive, roles, cmd, qual, with_check
FROM pg_policies
WHERE schemaname = 'public'
  AND tablename = 'appointments'
ORDER BY cmd, policyname;

-- Q3: Estado restaurado de public.availability_rules para la cuenta descartable (SCRUM-39)
SELECT id, day_of_week, start_time, end_time, created_at
FROM public.availability_rules
WHERE professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'
ORDER BY day_of_week, start_time;

-- Q4: Políticas RLS y constraints en public.availability_rules (confirmar fallo RLS C8 y falta de CHECK start_time < end_time en C8b)
SELECT schemaname, tablename, policyname, permissive, roles, cmd, qual, with_check
FROM pg_policies
WHERE schemaname = 'public'
  AND tablename = 'availability_rules'
ORDER BY cmd, policyname;

SELECT conname, contype, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid = 'public.availability_rules'::regclass
ORDER BY contype, conname;

-- Q5: Limpieza de bloqueos temporales eliminados y estado del bloqueo solapado (#52/#58, SCRUM-26)
SELECT id, start_time, end_time, length(reason) AS reason_len, created_at
FROM public.time_blocks
WHERE professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7'
   OR id IN (
     '92d2be72-cc3c-493e-9b15-b0b873e63961',
     '403e0faf-b6bf-4e2d-bb61-ff908a9b42ae',
     '694e5b27-ccc3-426b-b878-6143f329b2a9',
     '94604252-b1dd-40f8-9b6b-16923148ef46'
   )
ORDER BY start_time;

-- Q6: Constraints en public.time_blocks y public.appointments (start_before_end, status check, ausencia de exclusión de solapamiento o RN-03)
SELECT conrelid::regclass AS table_name, conname, contype, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid IN ('public.time_blocks'::regclass, 'public.appointments'::regclass)
ORDER BY table_name, contype, conname;

-- Q7: Confirmar que RLS está activo en las 5 tablas documentadas
SELECT relname AS table_name, relrowsecurity AS rls_enabled, relforcerowsecurity AS rls_forced
FROM pg_class
WHERE relnamespace = 'public'::regnamespace
  AND relname IN ('professionals', 'clients', 'appointments', 'availability_rules', 'time_blocks')
ORDER BY relname;

-- Q8: Políticas RLS en public.professionals y public.clients (enumeración anónima de slugs SCRUM-34 y aislamiento de clients)
SELECT tablename, policyname, permissive, roles, cmd, qual, with_check
FROM pg_policies
WHERE schemaname = 'public'
  AND tablename IN ('professionals', 'clients')
ORDER BY tablename, cmd, policyname;

-- Q9: Conteo de clientes únicos vinculados a la cuenta descartable (sin proyectar PII real)
SELECT COUNT(DISTINCT a.client_id) AS unique_clients_count,
       BOOL_OR(a.client_id = '7ba7a486-ca6a-4697-b996-969b4c3fc80c') AS has_qa_client
FROM public.appointments a
WHERE a.professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7';

-- Q10: Detección de turnos confirmados superpuestos (RN-01) dentro de la cuenta descartable
SELECT a.id AS appt_a, b.id AS appt_b, a.start_time AS start_a, b.start_time AS start_b
FROM public.appointments a
JOIN public.appointments b
  ON a.professional_id = b.professional_id
 AND a.id < b.id
 AND a.status = 'confirmed'
 AND b.status = 'confirmed'
 AND a.start_time < b.end_time
 AND a.end_time > b.start_time
WHERE a.professional_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7';

-- Q11: Auditoría de índices en las 5 tablas (deuda técnica de rendimiento documentada en system-design.md §6)
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename IN ('professionals', 'clients', 'appointments', 'availability_rules', 'time_blocks')
ORDER BY tablename, indexname;

-- Q12: Conteo de sesiones activas del usuario descartable tras logout global (solo si el rol tiene lectura en auth.sessions)
SELECT COUNT(*) AS active_sessions_count
FROM auth.sessions
WHERE user_id = 'b309e773-b0d9-439a-96c2-c6aff2346da7';
```

## Resultados

| # | Validación | Esperado | Observado | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| Q1 | Persistencia del cambio a `status = 'cancelled'` en `ac4963ac-...` y `bc2cccca-...` (`SCRUM-28`, `SCRUM-38`) | 2 filas con `status = 'cancelled'` tras cancelación pública | — | No ejecutado |
| Q2 | Políticas RLS `UPDATE` y `SELECT` en `public.appointments` (`SCRUM-28`, `SCRUM-30`) | Política `UPDATE` permite al profesional dueño; política `SELECT` permite o el backend usa consulta controlada para descontar slots ocupados | — | No ejecutado |
| Q3 | Reglas restauradas en `public.availability_rules` para la cuenta descartable (`SCRUM-39`) | 5 filas (`day_of_week` 1..5, `09:00`–`17:00`) y 0 reglas invertidas | — | No ejecutado |
| Q4 | Políticas RLS y `CHECK` constraint `start_time < end_time` en `public.availability_rules` (`SCRUM-39`) | Política `INSERT` coherente + `CHECK (start_time < end_time)` | — | No ejecutado |
| Q5 | Ausencia de bloqueos temporales borrados (`92d2be72-...`, `403e0faf-...`, `694e5b27-...`) y verificación de `94604252-...` (`SCRUM-24`..`26`) | 0 filas residuales de los 3 UUID borrados; 1 fila activa `94604252-...` | — | No ejecutado |
| Q6 | Constraints en `public.time_blocks` y `public.appointments` (`SCRUM-29`, `SCRUM-40`) | `start_before_end` en `time_blocks`, check `status` en `appointments`, verificar ausencia de `EXCLUDE` de solapamiento y fecha futura | — | No ejecutado |
| Q7 | RLS habilitado (`relrowsecurity = true`) en las 5 tablas (`system-design.md` §3) | 5 de 5 tablas con `rls_enabled = true` | — | No ejecutado |
| Q8 | Políticas RLS en `public.professionals` y `public.clients` (`SCRUM-34`, `SCRUM-20`, `SCRUM-21`) | Sin exposición excesiva a `anon` en `professionals`; aislamiento validado en `clients` | — | No ejecutado |
| Q9 | Conteo de clientes únicos de la cuenta descartable (`SCRUM-20`, `SCRUM-21`) | `unique_clients_count = 1`, `has_qa_client = true` | — | No ejecutado |
| Q10 | Integridad `RN-01` (0 turnos confirmados solapados en cuenta descartable) | 0 filas | — | No ejecutado |
| Q11 | Índices en `appointments(professional_id, start_time)` y `clients` (`system-design.md` §6) | Índices presentes para consulta de disponibilidad y conteo de clientes | — | No ejecutado |
| Q12 | Sesiones activas en `auth.sessions` tras `logout?scope=global` (`SCRUM-32`) | `active_sessions_count = 0` tras cerrar sesión | — | No ejecutado |

**Resumen:** **12 validaciones diseñadas** — **0 ejecutadas** · **12 `No ejecutado`** *(bloqueadas por falta de acceso directo de QA a Supabase y ausencia de MCP de base de datos)*.

## Trazabilidad

| Historia (US) | Caso / escenario | Bug | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-13`, `SCRUM-17` | `Q1`, `Q2`: Estado de citas canceladas y política RLS `UPDATE` en `appointments` | `SCRUM-28`, `SCRUM-38` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-16` | `Q2`, `Q10`: Política RLS `SELECT` `anon` en `appointments` y ausencia de solapamientos (`RN-01`) | `SCRUM-30` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-14`, `SCRUM-15` | `Q1`, `Q6`: Persistencia de cita pasada (`2025-12-18`) y ausencia de constraint `RN-03` | `SCRUM-29` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-10` | `Q3`, `Q4`: Restauración de reglas, política RLS y ausencia de `CHECK (start_time < end_time)` en `availability_rules` | `SCRUM-39` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-11` | `Q5`, `Q6`: Ausencia de bloqueos borrados, bloqueo solapado `#52/#58` y constraint `start_before_end` | `SCRUM-24`, `SCRUM-25`, `SCRUM-26`, `SCRUM-40`, `SCRUM-42` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-2`, `SCRUM-3` | `Q7`, `Q8`, `Q12`: RLS en `professionals` (`anon`) y revocación de `auth.sessions` | `SCRUM-32`, `SCRUM-34` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |
| `SCRUM-20`, `SCRUM-21` | `Q8`, `Q9`, `Q11`: Aislamiento de `clients`, conteo de clientes únicos e índices | `SCRUM-33` | `.context/testing/exploratory/db/evidence/cita-ai-db-query-results.md` |

## Sin cobertura

* **Ejecución en vivo de las 12 consultas (`Q1`–`Q12`):** **No ejecutadas** porque no existe un MCP de PostgreSQL/Supabase conectado y QA no tiene acceso directo autorizado (ni rol de solo lectura) a la base de datos de Supabase (`environments.md`, `test-data-strategy.md`).
* **Verificación en entorno aislado (UAT / Staging):** No existe un entorno de pruebas aislado con datos sintéticos confirmado; al otorgarse acceso en Producción, ejecutar únicamente con usuario de solo lectura (`SELECT`) y sin registrar valores personales reales.
* **Pruebas de triggers y `audit_log`:** `system-design.md` no documenta triggers ni tabla `audit_log`; incluir una inspección de `information_schema.triggers` una vez habilitado el acceso de lectura.
