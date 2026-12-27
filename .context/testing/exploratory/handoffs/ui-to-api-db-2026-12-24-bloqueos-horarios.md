# Handoff UI -> API/DB: Bloqueos manuales de horarios y feriados (`SCRUM-11`)

**Sesión origen:** `.context/testing/exploratory/ui/session-2026-12-24-bloqueos-horarios.md`
**Notas detalladas:** `.context/testing/exploratory/ui/evidence/bloqueos-horarios-notes.md`
**Historia asociada:** `SCRUM-11` (Epic `SCRUM-6`)
**Prioridades para Capa 2 (API) y Capa 3 (DB):**
1. Validar si `POST /api/availability/blocks` rechaza `end_time <= start_time` (en UI la validación ocurre solo en frontend).
2. Confirmar contrato y código de estado (`200` observado vs. `201` esperado en creación; `200` observado vs. `404` esperado en `DELETE` de UUID inexistente/ya borrado).
3. Probar seguridad (peticiones sin cookie/sesión → `401`, y borrado/lectura de bloqueos ajenos / RLS).
4. Probar validación backend de fechas pasadas (D1) y longitud máxima de `reason` (D2).
5. Verificar en `public.time_blocks` (cuando exista acceso de solo lectura a BD) la ausencia de registros residuales de los UUID temporales eliminados y el estado del bloqueo solapado con turnos `confirmed` (`#52`, `#58`).

```json
{
  "feature": "bloqueos-horarios (SCRUM-11)",
  "environment": "Producción",
  "ui_actions": [
    {
      "step": "Clic en 'Crear Bloqueo' con fecha pasada (2025-01-10 09:00-11:00 UTC-3)",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/availability/blocks",
        "expected_status": 400,
        "observed_status": 200
      },
      "expected_db": {
        "table": "time_blocks",
        "operation": "INSERT",
        "where": {
          "id": "92d2be72-cc3c-493e-9b15-b0b873e63961",
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Clic en 'Crear Bloqueo' con motivo de 260 caracteres + caracteres especiales/XSS",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/availability/blocks",
        "expected_status": 400,
        "observed_status": 200
      },
      "expected_db": {
        "table": "time_blocks",
        "operation": "INSERT",
        "where": {
          "id": "403e0faf-b6bf-4e2d-bb61-ff908a9b42ae",
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Clic en 'Crear Bloqueo' con rango válido (2026-12-29 10:00-11:00 UTC-3)",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/availability/blocks",
        "expected_status": 201,
        "observed_status": 200
      },
      "expected_db": {
        "table": "time_blocks",
        "operation": "INSERT",
        "where": {
          "id": "694e5b27-ccc3-426b-b878-6143f329b2a9",
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Clic en eliminar bloqueo y aceptar diálogo confirm (y reintento sobre UUID ya eliminado)",
      "expected_api": {
        "method": "DELETE",
        "endpoint": "/api/availability/blocks?id=694e5b27-ccc3-426b-b878-6143f329b2a9",
        "expected_status": 200,
        "observed_status": 200
      },
      "expected_db": {
        "table": "time_blocks",
        "operation": "DELETE",
        "where": {
          "id": "694e5b27-ccc3-426b-b878-6143f329b2a9",
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Clic en 'Crear Bloqueo' con rango igual o invertido (validado solo en cliente)",
      "expected_api": {
        "method": "POST",
        "endpoint": "/api/availability/blocks",
        "expected_status": 400,
        "observed_status": null
      },
      "expected_db": {
        "table": "time_blocks",
        "operation": "NONE",
        "where": {
          "professional_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    }
  ],
  "test_data": {
    "email": "qa-eco-20261223@mailinator.com",
    "user_id": "b309e773-b0d9-439a-96c2-c6aff2346da7",
    "slug": "qa-curso-eco-2026-147",
    "cleaned_block_ids": [
      "92d2be72-cc3c-493e-9b15-b0b873e63961",
      "403e0faf-b6bf-4e2d-bb61-ff908a9b42ae",
      "694e5b27-ccc3-426b-b878-6143f329b2a9"
    ]
  },
  "trace_ids": {
    "request_id": "gru1::iad1::k74m4-1798090485832-242b5c3044d0",
    "additional_x_vercel_ids": [
      "gru1::iad1::h4sn7-1798090488074-e2b9e69a7ed7",
      "gru1::iad1::h4sn7-1798090489449-d611fa5977ac",
      "gru1::iad1::q9s48-1798090492997-4f2305a40b6b",
      "gru1::iad1::h4sn7-1798090501232-4f77e6955abe"
    ],
    "correlation_id": "no-emitido"
  }
}
```
