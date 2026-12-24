# Story: Como profesional independiente, quiero recibir un correo celebratorio y ver un banner permanente en mi panel al alcanzar los 10 clientes, para entender que mis clientes actuales siguen reservando y poder expresar interés en un plan superior
**ID:** SCRUM-23
**Epic:** SCRUM-9
**Implementación:** Sin verificar
**Modo de exploración:** Navegador automatizado
**Entorno observado:** Producción (`https://cita-ai.vercel.app/`) · 23/12/2026
**Estado de sincronización:** Sincronizado con Jira
**Estado:** Refinado

## Descripción
Como profesional independiente, quiero recibir un correo celebratorio y ver un banner permanente en mi panel al alcanzar los 10 clientes, para entender que mis clientes actuales siguen reservando y poder expresar interés en un plan superior.

## Análisis INVEST
| Criterio | Cumple | Observación |
| :--- | :--- | :--- |
| Independiente | Sí | Depende del conteo de 10 clientes únicos (`SCRUM-21`). |
| Negociable | Sí | Diseño del banner y plantilla de correo son negociables preservando el tono celebratorio y la aclaración sobre clientes actuales. |
| Valiosa | Sí | Único mecanismo actual para medir la hipótesis de conversión (> 15 % de clics al límite) y evitar confusión del profesional (`#46`). |
| Estimable | Parcial | Persiste contradicción en la etiqueta del botón («Solicitar Upgrade» vs. «Ver Opciones» vs. «Más información sobre el Plan Pro») y falta definir el feedback/registro exacto al hacer clic. |
| Pequeña | Parcial | Combina correo celebratorio y banner/botón del panel; divisible si la telemetría de interés y la plantilla de correo se implementan por separado. |
| Testeable | Parcial | En Producción no es seguro cargar 10–11 clientes de prueba sin entorno aislado; además, la falta de entrega de correos transaccionales observada en `SCRUM-17` impide verificar el correo celebratorio. |

## Criterios de Aceptación (Gherkin)

### Escenario 1: Envío único del correo celebratorio al alcanzar el décimo cliente único (Happy Path)
**Given** que un profesional en plan gratuito tiene 9 clientes únicos registrados
**When** se registra su décimo cliente único (por reserva pública o carga manual)
**Then** el sistema envía de inmediato un único correo al profesional con tono celebratorio (*"¡Felicitaciones, tu negocio está creciendo! Alcanzaste el límite de 10 clientes de tu plan gratuito. Tus clientes actuales pueden seguir reservando, pero no se pueden agregar nuevos. ¿Listo para el siguiente nivel?"*)
**And** el mensaje aclara explícitamente que sus clientes actuales pueden seguir reservando sin interrupción (`#46`)

### Escenario 2: Visualización permanente del banner en el panel al alcanzar 10 clientes (Happy Path)
**Given** que el profesional alcanzó el límite de 10 clientes únicos
**When** inicia sesión y navega por su panel autenticado
**Then** el panel muestra un aviso (banner) permanente, visible y no invasivo informando que alcanzó el límite de 10 clientes
**And** el banner incluye el botón de acción (etiqueta más reciente acordada: `"Más información sobre el Plan Pro"`)

### Escenario 3: Registro de interés al presionar el botón del banner sin exigir pago (Regla de Negocio)
**Given** que el profesional visualiza el banner de límite en su panel
**When** hace clic en el botón `"Más información sobre el Plan Pro"`
**Then** el sistema registra el interés del profesional (para medir la hipótesis de conversión > 15 %) sin solicitar datos de pago
**And** muestra un mensaje de confirmación agradeciendo el interés e indicando que el Plan Pro estará disponible próximamente

### Escenario 4: Ausencia de banner por debajo del límite y no reenvío repetido del correo (Caso Borde)
**Given** que un profesional tiene menos de 10 clientes únicos
**When** navega por su panel (`/dashboard` y `/dashboard/clients`)
**Then** no se muestra el banner de límite alcanzado
**And** para un profesional que ya alcanzó los 10 clientes y ya recibió el correo celebratorio, las reservas adicionales de clientes existentes o intentos bloqueados del cliente #11 no reenvían indefinidamente el correo celebratorio

## Comportamiento observado
| Qué hace | Evidencia | Qué decía la documentación |
| :--- | :--- | :--- |
| Con `0` clientes en `/dashboard`, no se muestra ningún banner de límite ni indicador del plan gratuito (`0/10`); las tarjetas `"Clientes Totales"` e `"Ingresos Mes"` muestran `"-- / En desarrollo"` | `evidence/2026-12-23-dashboard-sin-banner-limite.png` | Coincide con la ausencia de banner por debajo de 10 clientes (`03-especificacion-funcional-v0.3.md` §8.2); **nada en la documentación menciona** las tarjetas `"Clientes Totales"` ni `"Ingresos Mes"` (de hecho `01` y `03` excluyen reportes y pagos del alcance) |
| En `/dashboard/clients` con `0` clientes se muestra `"Lista de Clientes / 0 clientes registrados"` y un botón `"Nuevo Cliente"`, sin mostrar cupo restante del plan gratuito ni aviso de límite | `evidence/2026-12-23-clientes-plan-gratuito-0-de-10.png` | Coincide con la ausencia de aviso por debajo de 10 clientes; el comportamiento real al alcanzar 10 clientes **no se ejecutó** para evitar carga masiva de 10–11 registros en Producción |

## Notas de QA
* **Por qué permanece `Sin verificar`:** conforme a la autorización de no realizar carga masiva en Producción (`https://cita-ai.vercel.app/`), solo se verificó el estado con `< 10` clientes (parte del Escenario 4). El disparo al cliente #10 (banner, etiqueta real del botón y correo celebratorio) requiere un entorno aislado (UAT) o autorización expresa para crear 10–11 clientes descartables.
* **Dependencia con correo transaccional:** el fallo de entrega de correos observado en `SCRUM-17` también afecta potencialmente la entrega del correo celebratorio.

## Fuentes
| Dato / afirmación | De dónde sale |
| :--- | :--- |
| Tono celebratorio, hipótesis > 15 % de clics, registro de interés sin plan pago y etiqueta inicial «Solicitar Upgrade» | `.context/Confluence-corporativo/01-minuta-kickoff.md` · «El modelo: freemium» y «Qué queremos que pase» |
| Texto del correo celebratorio, banner permanente no invasivo, etiqueta «Ver Opciones» y ausencia de plan pago | `.context/Confluence-corporativo/03-especificacion-funcional-v0.3.md` · §8.2, §8.3 (borrador histórico) |
| Decisión más reciente (03/03/2026): etiqueta «Más información sobre el Plan Pro» | `.context/Confluence-corporativo/05-hilo-mail-cambio-de-alcance.md` · 22/02/2026 y 03/03/2026 |
| Confusión real en soporte sobre si los clientes actuales pueden seguir reservando tras recibir el correo | `.context/Confluence-corporativo/06-tickets-soporte-resumen.md` · #46 |
| Ausencia de banner en `/dashboard` con `0` clientes y tarjetas `"Clientes Totales"` / `"Ingresos Mes"` (`En desarrollo`) | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-dashboard-sin-banner-limite.png` |
| Vista `/dashboard/clients` con `"0 clientes registrados"` sin banner ni indicador de cupo `0/10` | **Observado** — Producción (`https://cita-ai.vercel.app/`), 23/12/2026. Evidencia: `evidence/2026-12-23-clientes-plan-gratuito-0-de-10.png` |
| Texto exacto del feedback tras hacer clic en el botón, mecanismo de persistencia del clic y no reenvío repetido del correo celebratorio | **Hipótesis** — ningún documento describe qué muestra la UI al hacer clic, dónde se persiste el interés ni la idempotencia del envío del correo |

## Contradicciones detectadas
* **Etiqueta del botón del banner:** `01-minuta-kickoff.md` propone «Solicitar Upgrade», `03-especificacion-funcional-v0.3.md` dice «Ver Opciones», y `05-hilo-mail-cambio-de-alcance.md` decide «Más información sobre el Plan Pro» el 03/03/2026. Pendiente de comprobar en vivo en un entorno aislado al llegar a 10 clientes.
* **Tarjetas `"Clientes Totales"` e `"Ingresos Mes"` (`En desarrollo`) en `/dashboard`:** `01-minuta-kickoff.md`, `03-especificacion-funcional-v0.3.md` y `prd.md` §1 excluyen explícitamente reportes/estadísticas y pagos del alcance, pero `/dashboard` exhibe ambas tarjetas marcadas `"En desarrollo"`.

## Preguntas abiertas
* ¿Cuál es la etiqueta definitiva del botón del banner en Producción al alcanzar 10 clientes y coincide con «Más información sobre el Plan Pro»?
* ¿Qué mensaje o pantalla debe ver el profesional al hacer clic en el botón y dónde se registra ese clic para medir la hipótesis de conversión (> 15 %)?
* ¿El correo celebratorio se dispara al registrarse el cliente `#10` o recién cuando el cliente `#11` es bloqueado (`#61`)?
* ¿Se mostrará al profesional su progreso hacia el límite (p. ej., `X / 10 clientes`) antes de llegar al tope, o solo el banner al alcanzarlo?
* ¿Deben mantenerse en `/dashboard` las tarjetas `"Clientes Totales"` e `"Ingresos Mes"` (`En desarrollo`) dado que reportes y pagos están fuera de alcance?
* ¿Cuál será el precio, contenido y modelo de cobro del futuro Plan Pro?
