# Handoff UI -> API/DB: Cuenta y acceso del profesional (`SCRUM-2`, `SCRUM-3`, `SCRUM-4`, `SCRUM-5`)

**Sesión origen:** `.context/testing/exploratory/ui/session-2026-12-26-cuenta-y-acceso.md`
**Prioridades para Capa 2 (API) y Capa 3 (DB):**
1. Verificar si los endpoints privados `/api/appointments`, `/api/clients`, `/api/availability/blocks`, `/api/availability/rules` y `/api/professionals/settings` rechazan con HTTP `401` cuando no existe cookie de sesión (dado que `middleware.ts` no redirige en `/dashboard*`).
2. Auditar la exposición pública de `GET https://uuhstroppfwbuxudziqe.supabase.co/rest/v1/professionals?select=id&slug=eq.<slug>` sin autenticación.
3. Confirmar políticas RLS en `public.professionals` y revocación de sesión tras `logout`.

```json
{
  "feature": "cuenta-y-acceso (SCRUM-2, SCRUM-3, SCRUM-4, SCRUM-5)",
  "environment": "Producción",
  "ui_actions": [
    {
      "step": "Acceso directo sin cookies a /dashboard, /dashboard/availability y /dashboard/clients",
      "expected_api": {
        "method": "GET",
        "endpoint": "/api/appointments, /api/clients, /api/availability/blocks",
        "expected_status": 401
      },
      "expected_db": {
        "table": "professionals",
        "operation": "SELECT",
        "where": {
          "id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    },
    {
      "step": "Clic en 'Registrarse' con nombre de 150 chars y @example.com",
      "expected_api": {
        "method": "POST",
        "endpoint": "/auth/v1/signup",
        "expected_status": 400
      },
      "expected_db": {
        "table": "professionals",
        "operation": "NONE",
        "where": {
          "email": "qa-goldilocks@example.com"
        }
      }
    },
    {
      "step": "Clic en 'Salir' en /dashboard",
      "expected_api": {
        "method": "POST",
        "endpoint": "/auth/v1/logout?scope=global",
        "expected_status": 204
      },
      "expected_db": {
        "table": "auth.sessions",
        "operation": "DELETE",
        "where": {
          "user_id": "b309e773-b0d9-439a-96c2-c6aff2346da7"
        }
      }
    }
  ],
  "test_data": {
    "email": "qa-eco-20261223@mailinator.com",
    "user_id": "b309e773-b0d9-439a-96c2-c6aff2346da7",
    "slug": "qa-curso-eco-2026-147"
  },
  "trace_ids": {
    "request_id": "no-emitido",
    "correlation_id": "no-emitido"
  }
}
```
