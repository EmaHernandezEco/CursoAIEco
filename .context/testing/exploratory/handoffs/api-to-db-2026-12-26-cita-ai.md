# Handoff API -> DB: Verificación de persistencia, RLS y restricciones (`Cita.ai`)

**Sesión API origen:** `.context/testing/exploratory/api/session-2026-12-26-cita-ai-api.md`
**Evidencia HTTP:** `.context/testing/exploratory/api/evidence/cita-ai-api-responses.md`
**Entorno:** Producción (`https://cita-ai.vercel.app/` — Supabase PostgreSQL, acceso directo de QA pendiente)

## Prioridades para Capa 3 (DB — `exploratory-db-test.md`)

1. **Política RLS `UPDATE` en `public.appointments` (Causa raíz de `SCRUM-28`):**
   * `POST /api/appointments/[id]/cancel` (autenticado con cookie de profesional) devolvió `200 {"success":true}` sin cambiar `status = 'confirmed'`, mientras que `POST /api/public/appointments/[id]/cancel` (sin sesión, vía `service_role`) **sí** canceló efectivamente la cita `ac4963ac-7560-489f-a008-19f603709c24` (confirmado al vaciarse `GET /api/appointments` → `[]`).
   * **Verificar en DB:** `pg_policies` sobre `public.appointments` para operaciones `UPDATE` y `SELECT`, y el estado actual de `ac4963ac-7560-489f-a008-19f603709c24` y `bc2cccca-830a-4015-acc1-519d5ae3c17b`.
2. **Política RLS `SELECT` en `public.appointments` para rol `anon` (Causa raíz de `SCRUM-30`):**
   * En contexto anónimo (`B1` y `B2`), `GET /api/public/availability` devolvió los 8 horarios completos incluyendo los slots `confirmed` (`2026-12-31T19:00:00Z` y `2025-12-18T12:00:00Z`), mientras `POST /api/public/appointments` (`B8`) sí los detectó y respondió `409 SLOT_OCCUPIED`.
   * **Verificar en DB:** si `SELECT` sobre `public.appointments` está bloqueado para rol `anon` mientras el endpoint `GET /api/public/availability` ejecuta con cliente sin `service_role`.
3. **Política RLS `INSERT` y atomicidad en `public.availability_rules` (Nuevo defecto crítico `API-2`):**
   * `POST /api/availability/rules` (`C8`) devolvió `500`: `new row violates row-level security policy for table "availability_rules"` y **dejó la tabla sin filas para el profesional** (evidencia de `DELETE` previo fuera de transacción).
   * **Verificar en DB:** políticas `RLS` y `CHECK constraints` de `public.availability_rules`, y confirmar que las 5 reglas `Lunes–Viernes 09:00–17:00` de `b309e773-b0d9-439a-96c2-c6aff2346da7` quedaron restauradas.
4. **Constraints en `public.time_blocks` y `public.appointments`:**
   * Confirmar la existencia de `CHECK constraint "start_before_end"` en `public.time_blocks` (expuesta en error `500` de `C5`/`C6`), y la ausencia de constraint de no-solapamiento (`EXCLUDE USING gist`) o fecha futura (`RN-03`) en `public.appointments`.
5. **Políticas RLS en `public.professionals` y `public.clients`:**
   * Auditar lectura anónima de `public.professionals` (`SCRUM-34`) y aislamiento de `public.clients` (email único global).

```json
{
  "feature": "cita-ai-api (Capa 2 -> Capa 3)",
  "environment": "Producción",
  "db_checks": [
    {
      "table": "appointments",
      "check": "Verificar status actual de citas descartables tras cancelación privada vs pública y políticas RLS UPDATE/SELECT",
      "where": {
        "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7",
        "ids": [
          "ac4963ac-7560-489f-a008-19f603709c24",
          "bc2cccca-830a-4015-acc1-519d5ae3c17b"
        ]
      }
    },
    {
      "table": "availability_rules",
      "check": "Verificar restauración de 5 reglas L-V 09:00-17:00, check constraints de start_time < end_time y políticas RLS",
      "where": {
        "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
      }
    },
    {
      "table": "time_blocks",
      "check": "Verificar check constraint start_before_end y ausencia de bloqueos basura",
      "where": {
        "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
      }
    },
    {
      "table": "clients",
      "check": "Verificar conteo = 1 cliente descartable y políticas RLS multi-profesional",
      "where": {
        "email": "qa-cliente-20261223@mailinator.com"
      }
    }
  ]
}
```
