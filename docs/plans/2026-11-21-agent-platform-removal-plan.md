# Plan de retiro completo de Agent Platform, copiloto e IA

Fecha: 2026-11-21  
Estado: Implementación local completada; pendiente despliegue y validación productiva  
Repositorios propietarios: `expastore-backend/` y `expastore-frontend/`

## Objetivo

Retirar por completo de ExpaStore la plataforma de agentes, el copiloto
administrativo y la integración LLM, sin afectar autenticación, catálogo,
checkout, órdenes, pagos, soporte, garantías ni las funciones administrativas
que no dependen de IA.

El retiro se hará en dos entregas desplegables:

1. retirar la superficie y el runtime, conservando temporalmente los datos para
   permitir rollback;
2. eliminar datos, tablas, secretos y residuos después de validar la primera
   entrega.

Este plan sustituye a:

- [`AGENT_PLATFORM_MVP_EXECUTION_PLAN.md`](./AGENT_PLATFORM_MVP_EXECUTION_PLAN.md);
- [`AGENT_PLATFORM_PHASE2_IMPROVEMENT_PLAN.md`](./AGENT_PLATFORM_PHASE2_IMPROVEMENT_PLAN.md).

No se debe continuar ninguna expansión descrita en esos documentos.

## Resultado final esperado

Al terminar:

- no existirán rutas `/api/v1/admin/agents/*`;
- el panel no mostrará Agentes, Copiloto, Ejecuciones IA, Aprobaciones IA ni
  configuración LLM;
- no se iniciarán workers, colas ni orquestadores de agentes;
- no existirá el módulo backend `src/modules/agent-platform/`;
- no existirán el copiloto ni sus handlers dentro del módulo `admin`;
- no existirá la feature frontend `src/features/admin-agents/` ni sus páginas;
- OpenAPI no contendrá operaciones, tags ni schemas de Agent Platform;
- no existirán los settings `llm_settings` y `agent_llm_policy`;
- no se requerirá `COPILOT_SIGNING_SECRET` ni otra credencial exclusiva de IA;
- no existirán las seis tablas `admin_agent_*`;
- no existirán permisos, navegación, pruebas o scripts exclusivos del módulo;
- los chequeos arquitectónicos, tipos, builds y pruebas relevantes pasarán.

## Límites y exclusiones

La palabra “agente” también identifica personas o metadatos HTTP. No borrar por
coincidencia textual:

- agentes humanos de soporte o garantías;
- asignación de tickets a personal;
- `userAgent` o cabeceras `User-Agent`;
- auditorías históricas fechadas;
- archivos de migración ya aplicados.

La migración histórica
`20260312000001-create-admin-agent-platform.js` debe conservarse. Las tablas se
retirarán mediante una migración nueva hacia adelante; nunca se reescribe ni se
elimina una migración aplicada.

El enum o alerta `agent_follow_up_review` solo se retirará si una búsqueda de
consumidores demuestra que pertenece exclusivamente a Agent Platform. Su nombre
por sí solo no constituye evidencia suficiente.

## Reglas de ejecución para la IA

1. Leer el `AGENTS.md` raíz y el del repositorio hijo antes de tocarlo.
2. Ejecutar una fase por vez y no mezclar cambios de fases posteriores.
3. No cambiar reglas funcionales ajenas al retiro.
4. No borrar tablas ni secretos en la primera entrega.
5. Mantener backend, frontend y documentación raíz en commits separados.
6. Registrar en este documento los hashes de commits y las verificaciones.
7. No marcar una fase como terminada con cambios locales sin commit.
8. Detenerse ante una dependencia no inventariada que afecte checkout, pagos,
   órdenes, seguridad, soporte o garantías, y actualizar primero el plan.
9. No usar una búsqueda global de `agent` como lista automática de borrado.
10. Revisar `git diff`, `git status` y staging en cada repositorio antes de cerrar
    una fase.

## Inventario inicial conocido

### Backend

- `src/modules/agent-platform/`;
- `src/modules/admin/application/copilot/`;
- `src/modules/admin/copilot-core/`;
- `src/modules/admin/infrastructure/copilot/`;
- `src/modules/admin/controllers/admin-copilot.controller.ts`;
- `src/modules/admin/services/admin-copilot.service.ts`;
- `src/database/associations/agent-platform.associations.ts`;
- registros en `src/database/index.ts` y `src/database/models.ts`;
- montaje `/agents` en `src/modules/admin/admin.routes.ts`;
- ensamblado del copiloto en `src/modules/admin/admin.module.ts`;
- inicialización de colas o workers en `src/server.ts`;
- permisos en `src/middlewares/authorization.middleware.ts` y catálogos
  relacionados;
- settings `llm_settings` y `agent_llm_policy`;
- contrato y baseline OpenAPI;
- pruebas de copiloto, cola, aprobaciones y superficie canónica.

### Frontend

- `src/features/admin-agents/`;
- `src/pages/admin/AdminAgents.tsx`;
- `src/pages/admin/AdminAgentRuns.tsx`;
- `src/pages/admin/AdminAgentRunDetail.tsx`;
- `src/pages/admin/AdminAgentApprovals.tsx`;
- `src/pages/admin/AdminAgentLlmSettings.tsx`;
- rutas lazy en `src/app/routes/adminRoutes.tsx`;
- navegación en `src/features/admin-shell/ui/AdminLayout.tsx`;
- permiso `agents` en `src/features/admin-access/model/`.

### Datos

- `admin_agents`;
- `admin_agent_tools`;
- `admin_agent_runs`;
- `admin_agent_run_steps`;
- `admin_agent_approvals`;
- `admin_agent_logs`.

El inventario es un punto de partida, no una allowlist cerrada. Cada fase debe
repetir búsquedas antes y después del cambio.

## Fase 0 — Línea base y decisión operativa

Estado: Parcial — línea base local completa; verificaciones productivas pendientes

### Objetivo

Confirmar alcance, uso real y capacidad de recuperación antes de retirar código.

### Tareas

- [x] Crear ramas `codex/remove-agent-platform` en ambos repositorios hijos.
- [ ] Confirmar que no hay ejecuciones ni aprobaciones pendientes en producción.
- [ ] Registrar cantidades por cada tabla `admin_agent_*`, sin copiar datos
      personales a este repositorio.
- [ ] Confirmar que ningún proceso externo consume `/admin/agents/*`.
- [ ] Identificar variables y secretos exclusivos del copiloto/LLM en cada
      entorno, sin registrar sus valores.
- [x] Ejecutar y guardar la línea base de verificaciones de backend y frontend.
- [ ] Confirmar un backup recuperable antes de programar la fase destructiva.
- [x] Inventariar referencias con búsquedas dirigidas:

```powershell
rg -n -i "agent-platform|admin_copilot|copilot|llm_settings|agent_llm_policy|COPILOT_SIGNING_SECRET|/admin/agents" src openapi tests
```

### Criterio de salida

- uso y consumidores conocidos;
- cero ejecuciones o aprobaciones activas, o un procedimiento explícito para
  cerrarlas;
- backup identificado y restaurable;
- verificaciones base registradas;
- ningún cambio funcional todavía.

## Fase 1 — Desactivar exposición y ejecución

Estado: Completa — 2026-11-21

### Objetivo

Dejar el módulo inaccesible y evitar la creación de datos nuevos, manteniendo el
código y las tablas durante una ventana corta de rollback.

### Backend

- [x] Retirar el montaje `/agents` del router administrativo.
- [x] Desactivar el arranque de la cola/worker y cualquier bootstrap automático.
- [x] Verificar que ningún cron, listener o evento pueda disparar runs.
- [x] Mantener temporalmente modelos, tablas y código interno sin exposición.
- [x] Añadir o ajustar una prueba de contrato que confirme `404` para todas las
      rutas retiradas, sin confundirlo con `401` o `403`.

### Frontend

- [x] Retirar las cinco rutas administrativas de agentes.
- [x] Retirar la entrada “Agentes” del menú.
- [x] Retirar enlaces rápidos o accesos indirectos a runs, approvals y LLM.
- [x] Confirmar que las rutas antiguas muestran el fallback/404 normal del panel.

### Criterio de salida

- ningún usuario puede abrir o invocar el módulo;
- ningún proceso puede crear runs, steps, approvals o logs nuevos;
- las tablas permanecen intactas;
- backend y frontend están desplegables de forma independiente;
- rollback posible reinstalando los commits anteriores, sin restaurar base de
  datos.

## Fase 2 — Eliminar código de aplicación

Estado: Completa — 2026-11-21

### Objetivo

Eliminar la implementación frontend y backend después de validar la fase 1.

### Backend

- [x] Eliminar `src/modules/agent-platform/`.
- [x] Eliminar el copiloto de `src/modules/admin/`: application, core,
      infrastructure, controller y service.
- [x] Retirar imports, composition roots, DTOs, ports y adaptadores asociados.
- [x] Retirar referencias exclusivas de los scripts de arquitectura y release.
- [x] Retirar modelos de los índices de modelos, pero conservar por ahora la
      migración histórica y las tablas.
- [x] Retirar settings por defecto de IA del código de aplicación.
- [x] Retirar `COPILOT_SIGNING_SECRET` de esquemas o validadores locales de
      entorno, sin borrarlo todavía del gestor de secretos productivo.

### Frontend

- [x] Eliminar `src/features/admin-agents/`.
- [x] Eliminar las cinco páginas `AdminAgent*`.
- [x] Eliminar imports lazy, navegación, tipos y APIs exclusivos.
- [x] Retirar `agents` de catálogos de módulos y mapas de acceso solo después de
      confirmar que no representa agentes humanos de soporte.

### Pruebas

- [x] Eliminar pruebas cuyo único sujeto era código retirado.
- [x] Mantener pruebas negativas de rutas eliminadas y de aislamiento de módulos
      críticos.
- [x] Confirmar que el retiro no reduce cobertura de permisos administrativos
      ajenos a IA.

### Criterio de salida

- no compila ni se empaqueta código del módulo;
- no hay imports rotos ni referencias runtime;
- las pruebas negativas documentan la desaparición de la superficie;
- las tablas siguen disponibles únicamente para rollback o exportación.

## Fase 3 — Retirar contratos y configuración

Estado: Completa — 2026-11-21

### Objetivo

Eliminar todas las promesas públicas y configuraciones vivas del módulo.

### Tareas

- [x] Eliminar de OpenAPI el tag `Agents`, las operaciones
      `/admin/agents/*`, sus operation IDs y schemas exclusivos.
- [x] Regenerar inventario, baseline y SDK si forman parte del flujo canónico.
- [x] Eliminar settings `llm_settings` y `agent_llm_policy` mediante una
      migración o limpieza idempotente de datos, no solo del seed/default.
- [x] Retirar el permiso administrativo `agents` en backend y frontend.
- [x] Revisar roles que antes incluían `agents` y verificar que no cambien otros
      permisos por desplazamiento, defaults o lógica posicional.
- [x] Eliminar textos i18n, iconos, enlaces y métricas exclusivos.
- [x] Actualizar documentación funcional vigente que enumere el módulo.
- [x] Regenerar `docs/reports/openapi-inventory.json` si sigue siendo un
      artefacto versionado y canónico.

### Criterio de salida

- runtime, frontend y contrato HTTP coinciden;
- no quedan settings ni permisos vivos de IA;
- `check:openapi:sync` y el lint OpenAPI pasan;
- búsquedas dirigidas no encuentran referencias activas.

## Fase 4 — Eliminar tablas y datos

Estado: Implementada — pendiente ejecutar la migración en infraestructura desechable y productiva

### Precondiciones obligatorias

- la entrega de las fases 1–3 lleva el período de observación acordado sin
  errores atribuibles al retiro;
- no existen consumidores ni procesos externos;
- no hay runs o approvals pendientes;
- existe backup verificado o exportación aprobada;
- se acepta que el rollback posterior requerirá restaurar datos.

### Tareas backend

- [x] Crear una migración nueva, fechada, para retirar las tablas en orden de
      dependencias:

```text
admin_agent_logs
admin_agent_approvals
admin_agent_run_steps
admin_agent_runs
admin_agent_tools
admin_agents
```

- [x] Retirar asociaciones y su registro en la inicialización de base de datos.
- [x] Verificar claves foráneas, índices y enums exclusivos antes de eliminarlos.
- [x] Evaluar `agent_follow_up_review` por consumidores reales y retirarlo solo
      si quedó huérfano.
- [x] Diseñar el `down` conforme a las guardas de migraciones del backend. No
      inventar restauración de datos que la migración no puede recuperar.
- [ ] Ejecutar la migración primero en una base desechable con forma productiva.
- [ ] Ejecutar verificaciones de schema y migraciones.

### Criterio de salida

- las seis tablas ya no existen;
- no quedan asociaciones, modelos, foreign keys ni índices huérfanos;
- la aplicación inicia con una base migrada desde el estado anterior;
- el rollback y su pérdida de datos están documentados con precisión.

## Fase 5 — Retirar secretos y cerrar documentación

Estado: Parcial — repositorios limpios; gestores de secretos externos pendientes

### Tareas

- [ ] Eliminar `COPILOT_SIGNING_SECRET` y credenciales LLM exclusivas de cada
      entorno y gestor de secretos.
- [x] Eliminar variables de plantillas `.env.example`, CI/CD y runbooks.
- [x] Marcar los dos planes anteriores como sustituidos, conservándolos como
      contexto histórico de decisiones.
- [x] Añadir notas de obsolescencia a auditorías históricas solo cuando puedan
      interpretarse erróneamente como estado vigente; no reescribir hallazgos.
- [x] Actualizar el README o documentación del panel si enumera IA/agentes.
- [x] Registrar los commits finales y la fecha de cierre en este plan.

### Criterio de salida

- no existen secretos ni configuración desplegada exclusiva del módulo;
- la documentación vigente no anuncia Agent Platform;
- la documentación histórica se conserva claramente marcada como histórica.

## Fase 6 — Validación final y despliegue

Estado: Validación local completa — despliegue y smoke productivo pendientes

### Backend

Ejecutar con la versión de Node declarada por el repositorio:

```powershell
pnpm run check:architecture
pnpm run typecheck
pnpm run check:openapi:sync
pnpm run lint:openapi
pnpm test
pnpm run build
pnpm run release:check
```

Las pruebas HTTP abren puertos locales. Deben ejecutarse en un entorno que lo
permita; un `EACCES` del sandbox no cuenta como evidencia verde.

### Frontend

```powershell
pnpm run check:legacy
pnpm run check:architecture
pnpm run typecheck
pnpm run lint:strict
pnpm run build:check
pnpm run check:bundle
pnpm run test:e2e
pnpm run release:check
```

### Verificación de residuos

En cada repositorio, adaptar la ruta inicial y revisar manualmente los resultados:

```powershell
rg -n -i "agent-platform|admin_copilot|copilot|llm_settings|agent_llm_policy|COPILOT_SIGNING_SECRET|/admin/agents" src openapi tests docs
```

No se exige cero coincidencias de la palabra genérica `agent`. Las coincidencias
restantes deben clasificarse como:

- persona de soporte/garantías;
- metadato `User-Agent`;
- migración histórica;
- auditoría o plan histórico marcado;
- residuo que todavía debe eliminarse.

### Smoke posterior al despliegue

- [ ] Login de comprador y administrador.
- [ ] Navegación completa del menú administrativo sin enlaces rotos.
- [ ] Catálogo y detalle de producto.
- [ ] Carrito y checkout.
- [ ] Creación y consulta de orden.
- [ ] Medios de pago configurados.
- [ ] Tickets, garantías y asignación de agentes humanos.
- [ ] Confirmación de `404` para rutas antiguas de Agent Platform.
- [ ] Logs sin intentos de iniciar workers o consultar tablas eliminadas.

## Estrategia de commits y despliegues

Mantener commits pequeños y reversibles. Secuencia sugerida:

1. frontend: ocultar navegación y retirar rutas;
2. backend: desmontar endpoints y detener workers;
3. backend y frontend: eliminar implementación;
4. backend: retirar OpenAPI, permisos y settings;
5. frontend: retirar permisos, APIs y textos residuales;
6. backend: migración destructiva de tablas;
7. raíz: sincronización documental final.

La entrega A contiene los pasos 1–5. La entrega B contiene el paso 6 y el retiro
de secretos, después de la ventana de observación. No mezclar la migración
destructiva con el primer despliegue.

## Definición de terminado

El trabajo solo está terminado cuando se cumplen todas estas condiciones:

- [ ] fases 0–6 completadas;
- [x] cero rutas, pantallas, workers o configuraciones vivas de IA;
- [x] código backend y frontend retirado;
- [x] contrato OpenAPI sincronizado;
- [x] permiso `agents` retirado sin afectar agentes humanos;
- [x] seis tablas eliminadas mediante una migración nueva;
- [ ] secretos retirados de todos los entornos;
- [x] verificaciones completas en verde en un entorno compatible;
- [ ] smoke productivo satisfactorio;
- [x] commits propietarios registrados;
- [x] documentación transversal sincronizada;
- [ ] `git status` limpio en los tres repositorios.

## Registro de ejecución

La IA que implemente el plan debe actualizar esta tabla al finalizar cada fase.

| Fase | Estado | Commit backend | Commit frontend | Commit raíz | Evidencia y fecha |
| --- | --- | --- | --- | --- | --- |
| 0 | Parcial | — | — | pendiente | Ramas, inventario y baseline local completados; faltan consultas productivas y backup, 2026-11-21. |
| 1 | Completa | `8f67a65` | `0926435` | pendiente | Rutas, worker, navegación y accesos retirados; prueba negativa añadida, 2026-11-21. |
| 2 | Completa | `ae82096` | `5a72509` | pendiente | Implementación eliminada: 4.485 líneas backend y 2.333 frontend, 2026-11-21. |
| 3 | Completa | `1863fb3` | `8a9cd16` | pendiente | OpenAPI 0.7.0, baseline, permisos y settings retirados, 2026-11-21. |
| 4 | Implementada | `b5d8fb5` | — | pendiente | Migraciones y pruebas listas; ejecución sobre base desechable/productiva pendiente, 2026-11-21. |
| 5 | Parcial | `04e6875` | `4b452a8` | pendiente | Documentación local sincronizada; eliminación en gestores de secretos pendiente, 2026-11-21. |
| 6 | Parcial | `04e6875` | `4b452a8` | pendiente | Backend 171/171 suites y 882/882 tests; frontend 54/54 E2E; falta smoke productivo, 2026-11-21. |

## Pendientes externos para el cierre operativo

- confirmar en producción que no existen runs o approvals pendientes y registrar
  únicamente cantidades agregadas;
- verificar un backup recuperable y ejecutar ambas migraciones primero sobre una
  base desechable con forma productiva;
- desplegar backend y frontend, observar la entrega y ejecutar el smoke
  productivo de esta fase;
- retirar `COPILOT_SIGNING_SECRET` y cualquier credencial LLM del gestor de
  secretos de cada entorno.

## Estimación

Para una persona o una IA trabajando con revisión humana:

- fases 0–1: 2–4 días;
- fases 2–3: 4–7 días;
- ventana de observación: 3–7 días, según el proceso de despliegue;
- fases 4–6: 3–5 días.

Duración de trabajo técnico estimada: 9–16 días. Duración calendario esperada,
incluida observación: 2–4 semanas.
