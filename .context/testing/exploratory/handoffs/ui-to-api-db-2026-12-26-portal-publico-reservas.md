# Handoff UI -> API/DB: Portal público y auto-reserva (`SCRUM-14`, `SCRUM-15`, `SCRUM-16`)

**Sesión origen:** `.context/testing/exploratory/ui/session-2026-12-26-portal-publico-reservas.md`
**Prioridades para Capa 2 (API) y Capa 3 (DB):**
1. Reproducir vía `curl`/Postman que `GET /api/public/availability` y `POST /api/public/appointments` aceptan fechas pasadas (`2025-12-18`) violando `RN-03`.
2. Diagnosticar por qué `GET /api/public/availability?...&date=2026-12-31` devolvió el slot `16:00` (`19:00Z`) ocupado tras `POST` `201` (comparando llamadas repetidas, cabeceras de caché y horarios límite del día).
3. Validar `POST /api/public/appointments` con `status` inyectado, campos faltantes y `409 SLOT_OCCUPIED`.

```json
{
  "feature": "portal-publico-reservas (SCRUM-14, SCRUM-15, SCRUM-16)",
  "environment": "Producción",
  "ui_actions": [
    {
      "step": "Confirmar reserva en fecha pasada 2025-12-18 09:00 (RN-03)",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/public/appointments",
        "expected_status": 400,
        "observed_status": 201
      },
      "expected_db": {
        "table": "appointments",
        "operation": "INSERT",
        "where": {
          "id": "bc2cccca-830a-4015-acc1-519d5ae3c17b",
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Confirmar reserva con nombre solo espacios ('     ')",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/public/appointments",
        "expected_status": 400,
        "observed_status": 400
      },
      "expected_db": {
        "table": "appointments",
        "operation": "NONE",
        "where": {
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Confirmar reserva 2026-12-31 16:00 y consultar disponibilidad desde America/Mexico_City",
      "expected_api": {
        "method": "GET",
        "endpoint": "/api/public/availability?professionalId=b309e773-b0d9-439a-96c2-c6aff2346da7&date=2026-12-31",
        "expected_status": 200
      },
      "expected_db": {
        "table": "appointments",
        "operation": "INSERT",
        "where": {
          "id": "ac4963ac-7560-489f-a008-19f603709c24",
          "status": "confirmed"
        }
      }
    }
  ],
  "test_data": {
    "email": "qa-cliente-20261223@mailinator.com",
    "user_id": "7ba7a486-ca6a-4697-b996-969b4c3fc80c",
    "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7",
    "appointment_ids": [
      "bc2cccca-830a-4015-acc1-519d5ae3c17b",
      "ac4963ac-7560-489f-a008-19f603709c24"
    ]
  },
  "trace_ids": {
    "request_id": "gru1::iad1::js642-1798331201863-8aae45bb446c",
    "additional_x_vercel_ids": [
      "gru1::iad1::t92gb-1798331211377-f1ddb85684df",
      "gru1::iad1::2bzvb-1798331218276-e1ffc438cc57",
      "gru1::iad1::4rp2z-1798331223834-4e0ef6acc8f1"
    ],
    "correlation_id": "no-emitido"
  }
}
```
