# Caso de Prueba: Visualización del bloque "Tu enlace público de reservas" en /dashboard

**ID:** SCRUM-55
**Historia:** SCRUM-5
**Estado de sincronización:** Sincronizado con Jira
**Ruta:** A
**Tipo:** Cucumber
**Prioridad:** Alta
**Automatizable:** Sí

## Precondiciones
* Profesional autenticado en `/dashboard` (cuenta descartable de `.env` con `slug` asignado).

## Datos de Prueba
* Credenciales desde `.env`; `slug` esperado: `qa-curso-eco-2026-147`.

## Pasos
| # | Acción | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Iniciar sesión y acceder a `/dashboard` | Se muestra el bloque `"Tu enlace público de reservas"` |
| 2 | Verificar elementos del bloque | Muestra URL completa (`https://cita-ai.vercel.app/qa-curso-eco-2026-147`), etiqueta `Slug`, enlace `"Abrir perfil"` y botón `"Copiar enlace"` |

## Escenario Gherkin
```gherkin
Feature: Visibilidad de la URL pública en el panel

  @Automate @Priority:High @SCRUM-5
  Scenario: El profesional visualiza su enlace público y controles en /dashboard
    Given que el profesional ha iniciado sesión con un slug asignado
    When accede a "/dashboard"
    Then visualiza el bloque "Tu enlace público de reservas" con la URL completa, el slug, "Abrir perfil" y "Copiar enlace"
```

## Trazabilidad
| Historia (US) | Caso / escenario | Bug de origen | Evidencia |
| :--- | :--- | :--- | :--- |
| `SCRUM-5` | SCRUM-55 | — | `analisis-escenarios.md` |

## Origen
* **Priorización:** `priorizacion-roi.md` · escenario 1, score 2.8
* **Criterio de aceptación cubierto:** `story.md` · Escenario 1
