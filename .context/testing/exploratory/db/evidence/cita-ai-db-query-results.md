# Evidencia de Consultas SQL — Capa 3 (DB) `Cita.ai`

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/` — Supabase PostgreSQL)
**Estado de ejecución:** **NO EJECUTADO** *(sin MCP de base de datos conectado ni credenciales de lectura de QA; entorno productivo con datos reales de usuarios)*

> **Política de registro seguro de resultados (cuando se ejecuten):**
> * Ejecutar exclusivamente sentencias `SELECT` con un rol de solo lectura.
> * **Nunca** pegar filas con nombres o correos de profesionales o clientes reales de Producción en este archivo.
> * Registrar únicamente conteos, estados (`confirmed`/`cancelled`), nombres de políticas RLS, definiciones de constraints/índices y claves técnicas de la cuenta descartable (`b309e773-b0d9-439a-96c2-c6aff2346da7`).

## Plantilla de resultados pendientes (`Q1`–`Q12`)

| ID | Consulta / Objetivo | Resultado esperado | Resultado observado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `Q1` | `public.appointments` (`ac4963ac-...`, `bc2cccca-...`) | Ambas filas con `status = 'cancelled'` tras cancelación pública `SCRUM-38` | *(Pendiente de ejecución con acceso de solo lectura)* | `No ejecutado` |
| `Q2` | `pg_policies` en `public.appointments` | Confirmar si falta política `UPDATE` para el profesional dueño (`SCRUM-28`) y si `SELECT` bloquea a `anon` (`SCRUM-30`) | *(Pendiente)* | `No ejecutado` |
| `Q3` | `public.availability_rules` de `b309e773-...` | 5 filas `Lunes–Viernes 09:00–17:00`, 0 filas con `start_time >= end_time` | *(Pendiente)* | `No ejecutado` |
| `Q4` | `pg_policies` y `pg_constraint` en `public.availability_rules` | Confirmar política `INSERT` (`SCRUM-39`) y ausencia de `CHECK (start_time < end_time)` | *(Pendiente)* | `No ejecutado` |
| `Q5` | `public.time_blocks` de `b309e773-...` y UUIDs temporales | 0 filas para `92d2be72-...`, `403e0faf-...`, `694e5b27-...`; 1 fila `94604252-...` (`SCRUM-26`) | *(Pendiente)* | `No ejecutado` |
| `Q6` | `pg_constraint` en `time_blocks` y `appointments` | `start_before_end` presente en `time_blocks` (`SCRUM-40`); ausencia de `EXCLUDE` y fecha futura en `appointments` (`SCRUM-29`) | *(Pendiente)* | `No ejecutado` |
| `Q7` | `pg_class` (`relrowsecurity`) en las 5 tablas | `rls_enabled = true` en las 5 tablas | *(Pendiente)* | `No ejecutado` |
| `Q8` | `pg_policies` en `professionals` y `clients` | Confirmar permiso `SELECT` para `anon` en `professionals` (`SCRUM-34`) y modelo RLS en `clients` | *(Pendiente)* | `No ejecutado` |
| `Q9` | Conteo de clientes únicos en `appointments` de `b309e773-...` | `unique_clients_count = 1`, `has_qa_client = true` | *(Pendiente)* | `No ejecutado` |
| `Q10` | Solapamientos `confirmed` en `b309e773-...` | 0 filas (`RN-01`) | *(Pendiente)* | `No ejecutado` |
| `Q11` | `pg_indexes` en las 5 tablas | Inventario de índices reales frente a la deuda técnica de `system-design.md` §6 | *(Pendiente)* | `No ejecutado` |
| `Q12` | `auth.sessions` de `b309e773-...` | `active_sessions_count = 0` tras `logout?scope=global` (`SCRUM-32`) | *(Pendiente)* | `No ejecutado` |
