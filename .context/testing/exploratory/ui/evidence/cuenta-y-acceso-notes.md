# Notas de Sesión Exploratoria UI: `cuenta-y-acceso` (`SCRUM-2`, `SCRUM-3`, `SCRUM-4`, `SCRUM-5`)

**Fecha:** 2026-12-26
**Entorno:** Producción (`https://cita-ai.vercel.app/`)

## Observaciones Clave

1. **Rutas protegidas sin cookies (`browser.newContext()` limpio):**
   * `GET /dashboard` → `200` (renderiza `"Perfil público no disponible"`, `"Citas Hoy: 0"`, `"Próxima Cita: --:--"`, tarjetas `"En desarrollo"` y enlaces `"Iniciar Sesión"` / `"Registrarse Gratis"` en navbar).
   * `GET /dashboard/availability` → `200` (renderiza todos los formularios de Configuración General, Bloqueos y Horario Semanal).
   * `GET /dashboard/clients` → `200` (renderiza `"0 clientes registrados"` y `"Aún no tienes clientes"` / `"¡Comparte tu enlace de reserva para empezar a recibir citas!"`).
2. **Logout (`"Salir"`):**
   * Envía `POST https://uuhstroppfwbuxudziqe.supabase.co/auth/v1/logout?scope=global` → `204`.
   * Limpia el email del navbar pero **mantiene `Slug: qa-curso-eco-2026-147` visible** y no redirige a `/login`.
   * Tras `page.reload()` (`F5`), permanece en `/dashboard` (HTTP `200`) mostrando el shell vacío sin redirigir a `/login`.
3. **Registro (`SCRUM-2`):**
   * `Nombre Completo` aceptó `150` caracteres sin límite y lanzó `GET .../rest/v1/professionals?select=id&slug=eq.aaa...150...` (`200`).
   * Contraseña `"abcdefgh"` (8 letras minúsculas, sin mayúscula ni número) superó la validación cliente y llegó a `POST .../auth/v1/signup` (`400` solo por `@example.com`, error en inglés).
4. **Recuperación (`/forgot-password`, `SCRUM-4`):**
   * El botón `"Enviar enlace"` se deshabilita en el primer clic (bloqueó el segundo clic rápido *Super User*) y envió exactamente 1 `POST .../auth/v1/recover` (`200`).
5. **Portapapeles denegado (`SCRUM-5`):**
   * Al rechazar `navigator.clipboard.writeText` con `NotAllowedError`, no arrojó error no capturado y mostró el mensaje de fallback: `"No se pudo copiar. Selecciona el enlace manualmente."`.
