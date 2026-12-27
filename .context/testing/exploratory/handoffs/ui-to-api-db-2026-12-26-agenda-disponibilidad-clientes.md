# Handoff UI -> API/DB: Agenda, disponibilidad recurrente, cancelación y clientes (`SCRUM-10`, `SCRUM-12`, `SCRUM-13`, `SCRUM-20`)

**Sesión origen:** `.context/testing/exploratory/ui/session-2026-12-26-agenda-disponibilidad-clientes.md`
**Prioridades para Capa 2 (API) y Capa 3 (DB):**
1. **PRIORIDAD 1:** Auditar `POST /api/appointments/[id]/cancel` (y política RLS `UPDATE` de `public.appointments` en Capa DB) para confirmar por qué devuelve `200 {"success":true}` dejando `status = 'confirmed'` sin cambios (cita reaparece tras `F5` y slot `16:00` no se libera).
2. Probar `POST /api/availability/rules` directo con rango invertido (`15:00–12:00`), cruce de medianoche (`22:00–02:00`) y solapamiento (en UI solo valida cliente).
3. Validar `GET /api/clients` y `GET /api/appointments` con y sin sesión (`401`) y políticas RLS de `clients`.

```json
{
  "feature": "agenda-disponibilidad-clientes (SCRUM-10, SCRUM-12, SCRUM-13, SCRUM-20)",
  "environment": "Producción",
  "ui_actions": [
    {
      "step": "Aceptar 'Cancelar' en /dashboard sobre cita 2026-12-31 16:00 y recargar (F5)",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/appointments/ac4963ac-7560-489f-a008-19f603709c24/cancel",
        "expected_status": 200,
        "observed_status": 200
      },
      "expected_db": {
        "table": "appointments",
        "operation": "UPDATE",
        "where": {
          "id": "ac4963ac-7560-489f-a008-19f603709c24",
          "expected_status_after": "cancelled",
          "suspected_actual_status": "confirmed"
        }
      }
    },
    {
      "step": "Invocar cancelación sobre cita pasada 2025-12-18",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/appointments/bc2cccca-830a-4015-acc1-519d5ae3c17b/cancel",
        "expected_status": 400,
        "observed_status": 200
      },
      "expected_db": {
        "table": "appointments",
        "operation": "NONE",
        "where": {
          "id": "bc2cccca-830a-4015-acc1-519d5ae3c17b"
        }
      }
    },
    {
      "step": "Guardar intervalo invertido (15:00-12:00) o cruce de medianoche (22:00-02:00) en disponibilidad recurrente",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/availability/rules",
        "expected_status": 400,
        "observed_status": null
      },
      "expected_db": {
        "table": "availability_rules",
        "operation": "NONE",
        "where": {
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Consultar listado de clientes en /dashboard/clients",
      "expected_api": {
        "method": "GET",
        "endpoint": "/api/clients",
        "expected_status": 200
      },
      "expected_db": {
        "table": "clients",
        "operation": "SELECT",
        "where": {
          "email": "qa-cliente-20261223@mailinator.com"
        }
      }
    }
  ],
  "test_data": {
    "email": "qa-eco-20261223@mailinator.com",
    "user_id": "b309e773-b0d9-439a-96c2-c6aff2346da7",
    "appointment_id_future": "ac4963ac-7560-489f-a008-19f603709c24",
    "appointment_id_past": "bc2cccca-830a-4015-acc1-519d5ae3c17b"
  },
  "trace_ids": {
    "request_id": "pendiente-capa-api",
    "correlation_id": "no-emitido"
  }
}
```
