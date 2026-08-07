# Plan para completar el contrato OpenAPI de ExpaStore — 2026-08-05

## Objetivo

Convertir `expastore-backend/openapi/openapi.yaml` en el contrato HTTP completo y verificable de ExpaStore, suficiente para generar clientes web o móviles sin consultar controladores, rutas ni servicios frontend para descubrir comportamientos ocultos.

Este objetivo exige corregir tanto la especificación como cualquier implementación que contradiga el contrato. OpenAPI cubrirá HTTP; Socket.IO, Web Push y eventos asíncronos tendrán contratos complementarios enlazados desde la documentación principal.

## Línea base

La medición estática inicial (aproximada, por regex) mostraba 260 paths/323 operaciones, 178 usos de `GenericDataResponse`, 156 `x-source-route`, ~510 rutas Express en 49 archivos y 369 llamadas HTTP frontend en 51 archivos.

**Actualizado 2026-08-05** con el inventario semántico real (`pnpm inventory:openapi`, extractor AST vía `ts-morph` + `js-yaml` en `expastore-backend/src/scripts/openapi-inventory/`, reporte completo en [`docs/reports/openapi-comparison.md`](../reports/openapi-comparison.md)):

- **512 operaciones runtime** resueltas estáticamente (0 no resolubles) en **48/49** archivos `*.routes.ts` (uno, `agent-platform.routes.ts`, es un re-export puro sin declaraciones propias);
- **323 operaciones OpenAPI** en **260 paths**, **323 `operationId`** (sin duplicados: 0 `operationId` repetidos);
- **177 usos de `GenericDataResponse`** (177/323 ≈ 55% de las operaciones sin schema propio);
- **156 `x-source-route`**, 0 apuntando a un archivo inexistente;
- **347 llamadas HTTP** detectadas en **507 archivos** TS/TSX escaneados del frontend;
- **400 discrepancias totales**: 206 rutas runtime sin OpenAPI (muchas con consumidor frontend real, ej. todo el dominio `/admin/users/*` y `/admin/security/*`), 17 operaciones OpenAPI sin ruta runtime (documentación obsoleta — ej. `/payment-methods` y `/popups` documentan CRUD administrativo que ya fue removido y reubicado bajo `/admin/*`, y `/health` está documentado bajo `/api/v1` pero la ruta real no lleva ese prefijo), 0 mismatches de nombre de parámetro, 0 `x-source-route` colgantes, 0 rutas no resolubles, 177 respuestas genéricas;
- `check-openapi-sync.ts` seguía comprobando solo existencia y versión 3.1.0 antes de esta sesión — ver Fase 7 para el gate real agregado.

Ver clasificación propuesta (no destructiva) en [`docs/reports/openapi-classification.md`](../reports/openapi-classification.md).

## Definición de “100%”

Se considerará completo cuando se cumplan simultáneamente estas condiciones:

1. Toda operación HTTP montada en runtime existe en OpenAPI con método y path equivalentes.
2. Ninguna operación OpenAPI apunta a una ruta inexistente o retirada.
3. Cada operación declara audiencia, autenticación, permisos, parámetros, request body, respuestas y errores reales.
4. Cada payload propio tiene schema concreto; no quedan respuestas genéricas para datos controlados por ExpaStore.
5. Cookies, Bearer, CSRF, refresh, 2FA y logout coinciden con el comportamiento real para web y móvil.
6. Uploads, descargas, webhooks, paginación, filtros, ordenamiento e idempotencia están descritos.
7. Un cliente generado desde OpenAPI compila y completa los flujos móviles críticos sin tipos escritos manualmente.
8. CI bloquea rutas sin contrato, contratos sin ruta y cambios incompatibles no declarados.
9. Los eventos no HTTP están documentados en un contrato complementario y enlazados desde el portal de API.

## Principios de trabajo

- El backend real y sus pruebas determinan el comportamiento vigente; las contradicciones se resuelven explícitamente, no se ocultan en la documentación.
- No se elimina una ruta solo porque no aparezca en el frontend. Primero se clasifica como pública, móvil, administrativa, webhook, interna, legacy o muerta.
- Toda eliminación pública requiere búsqueda de consumidores, periodo de deprecación cuando aplique y prueba de ausencia de uso.
- Los schemas se construyen desde DTOs de entrada y presenters de salida, no directamente desde modelos Sequelize.
- Los detalles internos, secretos y datos sensibles nunca deben aparecer en ejemplos o schemas públicos.

## Fase 1 — Inventario canónico del runtime

### Trabajo

1. Crear un extractor que recorra los montajes de `app.ts`, routers anidados y archivos `*.routes.ts`.
2. Generar un manifiesto estable con método, path final, archivo fuente, handler, middlewares, autenticación y módulo.
3. Detectar rutas duplicadas, sombras por orden, routers no montados y expresiones de parámetros incompatibles con OpenAPI.
4. Extraer un segundo inventario de llamadas realizadas por el frontend.
5. Comparar manifiesto runtime, OpenAPI y consumidores en un reporte versionable.

### Salidas

- manifiesto de operaciones HTTP;
- reporte `runtime ↔ OpenAPI ↔ frontend`;
- conteo real de cobertura, sin aproximaciones por regex;
- lista de contradicciones priorizada por flujo de negocio.

### Criterio de cierre

Cada ruta queda identificada por un ID estable y tiene propietario funcional.

## Fase 2 — Clasificación, eliminación y deprecación

### Trabajo

Clasificar cada operación en una de estas decisiones:

- **Conservar y documentar**: comportamiento vigente y necesario.
- **Corregir implementación**: el contrato deseado es correcto, pero el runtime difiere.
- **Corregir OpenAPI**: el runtime es correcto y la especificación está desactualizada.
- **Unificar**: existen rutas duplicadas para la misma capacidad.
- **Deprecar**: hay consumidores activos que requieren transición.
- **Eliminar**: ruta no montada, duplicada sin consumidor o funcionalidad abandonada.
- **Restringir**: operación interna o administrativa expuesta con controles insuficientes.

Antes de eliminar se comprobarán imports, frontend, scripts, webhooks, documentación, registros de staging disponibles y pruebas. Las rutas de proveedores o callbacks externos se conservan hasta validar sus configuraciones reales.

### Criterio de cierre

No existen rutas huérfanas, duplicadas sin justificación ni endpoints legacy sin una decisión registrada.

## Fase 3 — Autenticación web y móvil

### Trabajo

1. Definir dos transportes soportados:
   - web: cookies HttpOnly y CSRF;
   - móvil: `Authorization: Bearer`, refresh token rotatorio y almacenamiento seguro del dispositivo.
2. Resolver la contradicción actual de `/auth/refresh`, cuya documentación admite body pero el controlador solo lee cookie.
3. Definir cómo un cliente móvil recibe access y refresh tokens sin exponerlos al cliente web.
4. Agregar `bearerAuth` y expresar correctamente las alternativas de seguridad por operación.
5. Documentar registro, PIN, login, 2FA, refresh, logout, revocación, expiración, dispositivos y códigos de error.
6. Probar aislamiento de sesiones, rotación, replay, revocación y compatibilidad web existente.

### Criterio de cierre

Una aplicación móvil nueva puede iniciar sesión, renovar, completar 2FA, consumir rutas protegidas y cerrar sesión usando únicamente el contrato publicado.

## Fase 4 — Schemas y semántica HTTP completos

### Trabajo

1. Sustituir `GenericDataResponse` por schemas concretos de cada operación.
2. Crear DTOs y presenters explícitos donde los controladores aún devuelvan modelos o objetos ad hoc.
3. Normalizar los envelopes de éxito, error y validación sin alterar respuestas públicas de forma accidental.
4. Documentar:
   - códigos y estados HTTP reales;
   - campos requeridos, opcionales y nullable;
   - enums, formatos, límites y patrones;
   - paginación, filtros y ordenamiento;
   - multipart, archivos y límites de tamaño;
   - headers de rate limit, caché, idempotencia y correlación;
   - ejemplos anonimizados de request y response.
5. Marcar campos de solo lectura, escritura, sensibles o deprecados.

### Criterio de cierre

El generador produce modelos tipados útiles y ninguna respuesta propia depende de `Record<string, unknown>` o equivalentes genéricos.

## Fase 5 — Cobertura por dominios

La actualización se ejecutará en olas que siempre cierren código, OpenAPI y pruebas juntos:

1. **Plataforma y acceso**: status, maintenance, CSRF, auth, sesiones, uploads y configuración pública.
2. **Descubrimiento**: productos, categorías, búsqueda, promociones, CMS, popups y ubicaciones.
3. **Compra**: carrito, wishlist, cupones, checkout draft, cotización, pickup, órdenes, pagos y transferencias.
4. **Poscompra**: tracking, Delivery PIN, acceso digital, reseñas, garantías, soporte y contacto.
5. **Cuenta**: perfil, direcciones, facturación, preferencias, notificaciones, dispositivos y seguridad.
6. **Administración**: usuarios, productos, checkout, pagos, shipping, CMS, agentes, reportes, auditoría, backups, seguridad y correo.
7. **Integraciones**: webhooks, callbacks de pago, inbound email, Cloudinary y proveedores logísticos.

Cada ola incluye pruebas de contrato, lint, generación de cliente y smoke tests del flujo afectado antes de continuar.

## Fase 6 — Eventos y capacidades fuera de OpenAPI

### Trabajo

1. Inventariar eventos Socket.IO emitidos y consumidos.
2. Crear un contrato AsyncAPI o equivalente para nombres, payloads, autenticación y reconexión.
3. Separar Web Push del futuro push móvil nativo; documentar qué requiere FCM/APNs y qué pertenece al navegador.
4. Documentar deep links, callbacks de pago y navegación desde notificaciones.
5. Enlazar estos contratos desde el portal OpenAPI para ofrecer una entrada única a desarrolladores.

### Criterio de cierre

Ninguna funcionalidad necesaria para una app móvil queda implícita únicamente en el frontend web.

## Fase 7 — Automatización que impida nueva deriva

### Trabajo

Reemplazar el control nominal actual por verificaciones que fallen cuando:

- exista una ruta runtime sin operación OpenAPI;
- exista una operación OpenAPI sin ruta runtime;
- método, path, seguridad o parámetros no coincidan;
- falte `operationId`, tag, `x-source-route` o audiencia;
- un `operationId` esté duplicado;
- una operación propia use un schema genérico no autorizado;
- las respuestas observadas en pruebas no validen contra su schema;
- un cambio incompatible no incremente versión o no pase la política de deprecación.

La pipeline ejecutará lint OpenAPI, comparación semántica, pruebas de contrato, detección de breaking changes y generación del SDK.

### Criterio de cierre

No puede integrarse una ruta nueva o modificada sin actualizar su contrato y sus pruebas.

## Fase 8 — Cliente generado y certificación móvil

### Trabajo

1. Generar un SDK de referencia desde el contrato limpio.
2. Compilar al menos un cliente móvil objetivo y un cliente TypeScript de control.
3. Ejecutar contra un entorno descartable los recorridos:
   - registro/login/2FA/refresh/logout;
   - catálogo, búsqueda y detalle;
   - carrito, cupón, checkout y pago de prueba;
   - retiro y envío;
   - órdenes, tracking y cancelación permitida;
   - perfil, direcciones, notificaciones, reseñas y garantía.
4. Verificar expiración, errores, reintentos, pérdida de red e idempotencia.
5. Publicar guía de inicio, selección de servidor, autenticación y manejo de errores.

### Criterio de cierre

Los flujos certificados no contienen endpoints, campos o reglas añadidos manualmente fuera del contrato generado.

## Estrategia de pruebas

- pruebas unitarias de DTOs y presenters;
- pruebas de inventario y paridad exacta de operaciones;
- validación de requests y responses contra OpenAPI;
- pruebas de autorización por audiencia y rol;
- regresión completa del backend;
- arquitectura, typecheck, schema, lint OpenAPI y build;
- typecheck, arquitectura, lint y build del frontend;
- compilación del SDK generado;
- pruebas end-to-end de web y móvil sobre datos descartables;
- smoke test en Google Chrome para proteger el cliente actual.

## Orden de commits recomendado

1. Inventario y controles de paridad.
2. Limpieza/deprecación de rutas.
3. Autenticación móvil y contrato de seguridad.
4. Contratos de plataforma y acceso.
5. Contratos de descubrimiento y compra.
6. Contratos de poscompra y cuenta.
7. Contratos administrativos e integraciones.
8. Contrato de eventos y SDK móvil.
9. Documentación, certificación y cierre transversal.

Cada commit debe ser reversible, mantener las suites verdes y evitar mezclar eliminaciones masivas con cambios de comportamiento no relacionados.

## Evidencia final requerida

- reporte de paridad con cero faltantes en ambos sentidos;
- lista de rutas eliminadas o deprecadas y sus consumidores revisados;
- listado de operaciones por audiencia;
- cero schemas genéricos para respuestas propias;
- resultado del detector de breaking changes;
- SDK generado y compilado;
- evidencia de recorridos web y móvil;
- commits propietarios de backend y frontend;
- actualización del estado transversal y de la auditoría histórica relacionada.

## Resultado esperado

Al completar este plan, OpenAPI será suficiente para implementar una nueva aplicación sobre todos los endpoints HTTP soportados. Las capacidades asíncronas o específicas de plataforma estarán cubiertas por contratos complementarios, evitando presentar OpenAPI como si pudiera describir por sí solo todo el sistema.

## Cierre de sesión — 2026-08-05

### Qué quedó hecho

- **Fase 1 completa**: inventario semántico real en `expastore-backend/src/scripts/openapi-inventory/` (extractor de rutas runtime vía AST con `ts-morph`, extractor de paths OpenAPI vía `js-yaml`, extractor de llamadas frontend, comparador de 3 vías). Comando: `pnpm inventory:openapi`. Reportes versionables en `docs/reports/openapi-inventory.json`, `openapi-comparison.{json,md}`.
- **Fase 2 parcial**: clasificación no destructiva automática (`docs/reports/openapi-classification.{json,md}`) — **371 de 396** discrepancias clasificadas como "corregir OpenAPI" (el runtime es la fuente de verdad, sin tocar código), **0** como "conservar y documentar" (ningún webhook/callback quedó sin consumidor), **25** como "revisar manualmente" (sin consumidor frontend detectado — candidatas a inspección antes de decidir). **No se eliminó ni deprecó ninguna ruta.**
- **Fase 4 parcial**: las 4 operaciones de `/cart` (`getCart`, `addCartItem`, `updateCartItem`, `mergeCart`) que ya tenían presenter (`CartPresenter`) dejaron de usar `GenericDataResponse` y ahora usan `CartResponse` con schemas concretos (`Cart`, `CartItem`, `CartProduct`, etc.) en `openapi/openapi.yaml`. Los otros 5 presenters (`admin-order`, `admin-product`, `public-order`, `public-product`, `pickup-location`) resultaron **no aplicables** a esta fase: sus operaciones o ya tenían schema concreto (no genérico) o directamente no existen todavía en el spec (ver Fase 5).
- **Fase 7 parcial**: `check-openapi-sync.ts` dejó de ser un stub — ahora corre el comparador real y falla si aparece deriva nueva fuera de `openapi/drift-allowlist.json` (396 entradas conocidas, generadas con `pnpm generate:openapi-allowlist`). Verificado manualmente que el gate detecta una discrepancia nueva simulada y vuelve a pasar al restaurar el allowlist.
- Verificación completa: `pnpm typecheck`, `pnpm build`, `pnpm lint:openapi` (redocly) y `pnpm test` (140 suites / 700 tests) en verde. Ningún cambio de comportamiento runtime — solo tooling nuevo y edición de spec.

### Ronda 2 (misma sesión) — corrección de las 17 entradas "openapi-only" y mejoras al extractor

Continuando la misma sesión, se atacó la lista priorizada arriba:

- **Payment methods**: el CRUD admin (`create/list-all/reorder/get/update/delete/toggle`) estaba documentado bajo `/payment-methods/*` público pero ese código ya no existe ahí (fue removido y reubicado bajo `/admin/payment-methods/*`, según el propio comentario en `paymentMethod.routes.ts`). Se relocaron las 5 operaciones obsoletas a `/admin/payment-methods/*`, reutilizando los schemas existentes (`PaymentMethodDetailResponse`, `PaymentMethodCollectionResponse`) y agregando `AdminPaymentMethodWriteRequest`/`AdminPaymentMethodReorderRequest` nuevos porque el controller admin usa campos (`icon`, `instructions`, `config`, `requiresOnlinePayment`) y un body (`methodOrders`) distintos a los que el spec viejo asumía. También se enriqueció el schema `PaymentMethod` (antes casi vacío con `additionalProperties: true`) con esos mismos campos.
- **Popups**: el CRUD admin documentado bajo `/popups/*` (top-level) resultó ser un **duplicado exacto** de un bloque `/admin/popups/*` que ya existía correctamente en el spec (por eso nunca apareció como "runtime-only"). Se eliminó el bloque duplicado en vez de relocarlo.
- **`/admin/copilot/message`**: relocado a `/admin/agents/copilot/message` (path real, `x-source-route` corregido al archivo real `agent-platform.routes.ts`).
- **`GET /health`**: documentado con un `servers` override a nivel de path item (sin sufijo `/api/v1`, ya que esta ruta se monta directo en `app.ts` fuera del router versionado) y con un schema propio `HealthCheckResponse` en vez de `GenericDataResponse` (la respuesta real no tiene envoltorio `data`). El comparador automático todavía no interpreta `servers` por path item, así que esta única entrada queda como falso positivo conocido y documentado en el `reason` del allowlist — no amerita más inversión en el comparador por un solo endpoint de infraestructura.
- **`OPTIONS /csrf-token`**: se descubrió que era un **bug real del extractor**, no una brecha de documentación — `app.options(...)` existe en `app.ts:439` pero el extractor solo reconocía los verbos `get/post/put/patch/delete/all`, sin `options`/`head`/`trace`. Corregido en `runtime-route-extractor.ts` y `types.ts`.
- **Extractor de llamadas frontend, dos bugs adicionales encontrados y corregidos** (bajaron la lista "revisar manualmente" de 25 a 16 entradas reales):
  - Rutas construidas como `` `${this.baseUrl}/...` `` (2 archivos, ej. `admin.products.ts`) no se resolvían porque el regex exigía que el literal empezara con `/`. Ahora se resuelve `this.baseUrl`/`baseUrl` leyendo el campo de la clase en el mismo archivo.
  - Llamadas con genérico de TypeScript (`api.get<T>(url)`, 11 archivos) no coincidían porque el regex no toleraba `<...>` entre el verbo y el paréntesis.
  - Un sufijo `` `${buildQueryString({...})}` `` al final de un path (solo en `admin.reports.ts`) se interpretaba como parámetro de ruta en vez de query string opcional, generando 6 falsos positivos en el dominio `/admin/reports/*` y `/admin/audit/*`. Se corrigió con un patrón específico por nombre de función (no genérico, para no romper casos reales como `${encodeURIComponent(filename)}` en `admin.backup.ts`, que sí es un parámetro de ruta legítimo).

### Ronda 3 (misma sesión) — Fase 5 completa para el dominio admin, cierre de Fase 2 y endurecimiento de Fase 7

Continuando la misma sesión, se documentaron en OpenAPI, en 7 olas sucesivas (cada una verificada con `lint:openapi` + `typecheck` + `pnpm inventory:openapi` antes de seguir), las **198 rutas runtime-only** restantes menos 4 dejadas deliberadamente sin documentar:

1. `admin-products.routes.ts` (41 rutas: productos, variantes, cupones por producto, reglas de shipping, categorías).
2. `admin-operations.routes.ts` (32 rutas: sucursales de retiro, transportistas, zonas y tarifas de envío, envíos, backups).
3. `admin-users-security.routes.ts` (21 rutas: CRUD de usuarios, sesiones, dispositivos, denylist de IPs, incidentes de seguridad).
4. `admin-orders.routes.ts` + `admin-payments.routes.ts` (30 rutas: gestión de órdenes, entregas, tracking, pagos manuales, cuentas bancarias admin, transferencias, calculadora de precios).
5. `admin-reports.routes.ts` + `admin-notifications.routes.ts` (29 rutas: auditoría, reportes de negocio, notificaciones, analytics de entrega, alertas internas).
6. `admin-warranty.routes.ts` + `admin-reviews.routes.ts` (24 rutas: reclamos de garantía, detección de fraude, moderación de reseñas).
7. `agent-platform`, `payments/bank-accounts/sensitive-changes` (flujo de autorización por email para editar cuentas bancarias), `attributes/*/reorder`, `users/security/sessions/revoke-others`, `admin/checkout/config/history/count` (19 rutas).

Cada operación se documentó leyendo el controller/service real (no se inventó ningún campo) con schemas propios por dominio (`AdminProduct`, `AdminOrder`, `AdminUser`, `AdminShipment`, `AdminBackupInfo`, `AdminWarrantyClaim`, etc.) — reutilizando schemas ya existentes cuando el mismo presenter alimenta dos rutas distintas (ej. `PickupLocation` para sucursales admin, `AdminBankAccount` compartido entre `/admin/payments/bank-accounts` y el flujo de cambios sensibles). Donde el modelo real es un objeto abierto (`...spread` de un modelo Sequelize, agregaciones de reportes/analytics), se usó `additionalProperties: true` **con los campos conocidos igual declarados** — más informativo que `GenericDataResponse` aunque no sea 100% cerrado; documentado explícitamente en cada caso, no es un compromiso oculto.

**Bug real encontrado y corregido en el propio bloque de popups**: al relocar rutas se detectó que un bloque `/popups/*` a nivel raíz duplicaba exactamente un bloque `/admin/popups/*` ya existente y correcto — se eliminó el duplicado en vez de mantenerlo.

**Cierre de Fase 2**: las 4 rutas runtime-only restantes (`/api-docs`, `/api-docs/openapi.yaml`, `/health`, `/admin/health/deep`) quedaron con decisión explícita registrada en `openapi/drift-allowlist.json`: **conservar sin documentar como parte del contrato de negocio** (son infraestructura — docs del propio Swagger UI y health checks de proceso, no funcionalidad de la aplicación). No quedó ninguna ruta huérfana sin una decisión tomada.

**Endurecimiento de Fase 7**: `check-openapi-sync.ts` ahora también falla si alguna operación documentada no tiene `operationId` o al menos un tag (protege contra que un generador de SDK futuro produzca nombres de método inservibles). Verificado en 510 operaciones: 0 faltantes.

**Deliberadamente no completado en esta ronda — los 166 `GenericDataResponse` restantes**: no se tocaron los que ya eran drift antes de la Ronda 3 (integraciones de pago externas como Payphone/PayPal, `addresses`, `users/profile`, `attributes`, `review-requests`, `warranties` legacy, `popups` públicos, `email`, `delivery-pins`, `locations`, `settings`, `webhooks` — 88 de esos 166 son endpoints admin que ya existían en el spec desde antes de esta sesión, no de las olas nuevas). Requiere la misma investigación cuidadosa que las 7 olas de arriba, dominio por dominio — se dejó fuera de esta sesión para no sacrificar precisión por velocidad en la recta final.

### Cifras reales de cobertura al cierre (tras las 3 rondas)

**171 discrepancias** (400 → 396 → 365 → **171**, una reducción del 57% en la sesión). Desglose final: **4 rutas runtime sin OpenAPI** (infraestructura, decisión tomada — ver arriba), **1 operación OpenAPI sin ruta runtime** (falso positivo conocido de `/health`, documentado), 0 mismatches de parámetro, 0 `operationId` duplicados, 0 `x-source-route` colgantes, 0 rutas no resolubles, **166 `GenericDataResponse` restantes**. Clasificación: **167 "corregir OpenAPI"** (todos los `GenericDataResponse` pendientes), **0 "conservar y documentar"**, **4 "revisar manualmente"** (las 4 rutas de infraestructura, ya con decisión registrada aunque la clasificación automática no distingue "decidido" de "pendiente"). 510 operaciones OpenAPI totales, 416 paths, todas con `operationId` y tag. Backend: `pnpm typecheck`, `pnpm build`, `pnpm lint:openapi` (1 warning aceptado — ver abajo), `pnpm check:openapi:sync`, `pnpm test` (140 suites / 700 tests) en verde. Cero cambios de comportamiento runtime en toda la sesión.

**Warning de lint aceptado conscientemente**: redocly marca como "paths ambiguos" `/payments/bank-accounts/sensitive-changes/{authorizationId}` vs `/payments/bank-accounts/{id}/set-default` — es una ambigüedad real de análisis estático de OpenAPI, pero Express la resuelve sin problema porque las rutas literales (`sensitive-changes/...`) están registradas antes que el patrón `:id` en `bank-account.routes.ts`. No se restructuró el spec para silenciar el warning porque documenta fielmente el comportamiento real.

### Ronda 4 (misma sesión) — los 166 `GenericDataResponse` restantes, hasta 0

Continuando la misma sesión, se reemplazaron los 166 usos restantes de `GenericDataResponse` por schemas propios, dominio por dominio, cada uno verificado con `lint:openapi` + `typecheck` + `pnpm inventory:openapi`:

1. **payments (18)**: `bank-accounts`/`transfers`/`payment-methods` públicos reutilizando los schemas `AdminBankAccount*` ya creados (mismo controller que el montaje admin); Payphone/PayPal (9 operaciones) documentadas con un `PaymentGatewayResponse` compartido — la forma real la define el gateway externo, no ExpaStore.
2. **addresses (6) + users (9)**: nuevo schema `Address` (antes inexistente) y reutilización de `User`; perfil, sesiones, dispositivos y seguridad propia del usuario autenticado.
3. **attributes (9) + review-requests (8)**: `AttributeDefinition`/`AttributeValue` con paginación real; solicitudes y moderación de reseñas.
4. **warranty/warranties (12) + popups públicos (4) + email/delivery-pins/locations/settings/webhooks (28)**: incluye una corrección real — los 3 endpoints de tracking de popups (`impression`/`click`/`conversion`) solo devolvían `{success, message}` pero estaban documentados con un schema de datos; ahora usan `MessageSuccessResponse` correctamente. También se corrigió `OPTIONS /csrf-token`, que en el código responde `204` sin cuerpo (`res.sendStatus(204)`) pero estaba documentado como `200` con JSON — ahora el spec describe la respuesta real.
5. **admin pre-existente (88)**: `checkout/config`, `dashboard/stats`, `agent-platform copilot/message` (reusando `AgentPlatformDataResponse`), `media`, `promotions` (10), `settings`/CMS (19), `popups` admin (6), `email-templates` (4), y los dos dominios más grandes — `emails` (25: logs, hilos, reputación de dominio, proveedores, respuestas rápidas) y `support-tickets` (15: CRUD, notas, historial, adjuntos, escalamiento) — documentados con schemas propios por dominio, usando `additionalProperties: true` donde el dato real es abierto (agregaciones, resultados de proveedor externo) pero siempre con nombre y wrapper propios, nunca el genérico compartido.

**Resultado: `GenericDataResponse` llegó a 0 usos en las 510 operaciones del contrato.** Redocly lo marcó como componente no usado — se eliminó la definición del schema y se agregó un guardia permanente en `check-openapi-sync.ts` que falla si la cadena `GenericDataResponse` vuelve a aparecer en el archivo, para que nadie lo reintroduzca sin darse cuenta.

### Cifras finales de cobertura al cierre de la sesión

**5 discrepancias** (400 al inicio → 5 al final, **98.75% de reducción**). Las 5 restantes son conocidas y tienen decisión registrada: 4 rutas de infraestructura (`/api-docs`, `/api-docs/openapi.yaml`, `/health`, `/admin/health/deep`) conservadas deliberadamente sin documentar, y 1 falso positivo del comparador (`/health` vs su `servers` override, ver Ronda 2). **0 `GenericDataResponse`. 0 rutas huérfanas sin decisión.** 510 operaciones OpenAPI en 416 paths, todas con `operationId` y tag. Backend: `pnpm typecheck`, `pnpm build`, `pnpm lint:openapi` (1 warning aceptado — paths ambiguos entre `sensitive-changes/{authorizationId}` y `{id}/set-default`, resuelto correctamente por Express via orden de registro), `pnpm check:openapi:sync` (deriva + metadatos + guardia de schema genérico, los 3 en verde), `pnpm test` (140 suites / 700 tests). Cero cambios de comportamiento runtime en las 4 rondas de la sesión — todo el trabajo fue tooling nuevo y edición de spec.

### Qué sigue (para la próxima sesión — ya no es "completar el inventario", es profundizar)

1. **Precisión de los schemas `additionalProperties: true`**: varios dominios (emails, support-tickets, promotions, media, settings, agent-platform, warranty legacy) quedaron con schemas nombrados pero con cuerpos abiertos en vez de campos declarados exhaustivamente — se priorizó cobertura completa (0 `GenericDataResponse`) sobre profundidad máxima por dominio dado el volumen (88 operaciones solo en el bloque admin final). Repasarlos con la misma exhaustividad que `AdminProduct`/`AdminOrder`/`AdminUser` de la Ronda 3 es el siguiente nivel de calidad, no una brecha de cobertura.
2. **Hallazgo fuera del plan original, todavía sin resolver**: varias operaciones ya documentadas antes de esta sesión (ej. `Product` en `/products/{slug}`) usan `additionalProperties: true` con solo un puñado de campos — tan flojo como `GenericDataResponse` sin usar ese nombre literal. El detector de "generic-response" solo busca el schema por nombre; ampliarlo para detectar esto sería valioso pero es un cambio de herramienta, no de spec.
3. **Mejora pendiente del comparador**: interpretar `servers` a nivel de path item (afecta solo a `/health` hoy).
4. **No tocado deliberadamente en toda la sesión**: comportamiento de auth (`/auth/refresh` body vs cookie), contrato AsyncAPI de Socket.IO, generación/certificación de SDK móvil (Fase 8), tests de contrato que validen respuestas reales contra schema (parte de Fase 7 no implementada), y cualquier eliminación/deprecación real de rutas.

### Ronda 5 (misma sesión, continuación tras compactación) — profundidad de schemas + Fase 7 completa

Retomando el punto 1 de "Qué sigue" de la Ronda 4 y cerrando Fase 7:

1. **Fase 7 completa — detección de breaking changes + tests de contrato reales**: `openapi-inventory/contract-signature.ts` (resuelve cada operación a una firma de campos requeridos de request/response, drillando el envelope `data`) y `openapi-inventory/breaking-change-detector.ts` (compara contra `openapi/contract-baseline.json` y falla si hay cambios incompatibles — operación eliminada, operationId renombrado, seguridad restringida, campo requerido eliminado o campo vuelto requerido en el request — salvo que `info.version` haya subido, en cuyo caso solo advierte). Nuevo script `generate:openapi-baseline`. `check-openapi-sync.ts` ahora corre 5 gates en cadena: existencia/versión → deriva runtime↔spec↔frontend → metadatos completos → prohibición de `GenericDataResponse` → breaking changes. Además, 4 tests de contrato nuevos (`tests/openapi-contract.test.ts` + `tests/support/openapi-schema-validator.ts`, con `ajv`/`ajv-formats` como devDependencies) que llaman a presenters de producción reales (`PublicProductPresenter`, `presentCart`, `AdminProductPresenter`, `presentStoreLocation`) con fixtures en memoria y validan la salida contra el schema OpenAPI real vía ajv — sin mocks de la lógica del presenter, sin servidor ni DB.
2. **Profundidad de schemas en los dominios señalados como "parcial"**: `emails` (25 operaciones: logs, hilos, envío/respuesta, estadísticas, reputación de dominio, proveedores SMTP/IMAP, respuestas rápidas), `support-tickets` (15: CRUD, notas, historial, adjuntos con `multipart/form-data` real, descarga binaria, escalamiento, estadísticas), `promotions` (10, incluyendo el hallazgo de que `/promotions/*` y `/admin/promotions/*` son literalmente el mismo controller montado dos veces — mismo shape real en ambos sets de schemas), `settings` (3: los diccionarios `{ settingKey: valor }` se documentaron con `description` explicando por qué siguen `additionalProperties: true` — son genuinamente dinámicos, no pereza — y se agregó `AdminSettingRecord` para la lista cruda de metadata), y `warranty legacy` (21 operaciones entre `/warranty/*`, `/warranties/*` legacy y `/admin/warranty/*`, incluyendo el hallazgo de que varias operaciones "legacy" delegan al mismo `adminWarrantyService` que sus equivalentes admin — mismo shape real). Se corrigieron además bugs de spec descubiertos al derivar los campos reales: `POST/DELETE .../providers/{id}/activate|deactivate` documentados como `201` + objeto completo cuando el controller responde `200` + solo `message`; `.../providers/{id}/test` documentado como `201` cuando responde `200` con `{success, error?}` (no el objeto del provider); `.../providers/polling-status` reusaba por error el mismo schema que el provider en sí; el endpoint de descarga de adjuntos (`GET .../attachments/files/{id}/download`) estaba documentado como JSON cuando el controller hace `res.sendFile` binario (`Content-Disposition`/`Content-Type` reales) — ahora es `application/octet-stream`; y un `$ref` a `PaginationInfo` (schema inexistente) se corrigió a `Pagination` (el schema real ya usado en el resto del contrato).
3. **`info.version` subido de `0.1.0` a `0.2.0`** y baseline regenerado — el ratchet de breaking changes detectó correctamente que decenas de campos pasaron de `additionalProperties: true` a tipados/requeridos (una restricción real del contrato, aunque sin cambio de comportamiento runtime) y exigió el bump antes de aceptar el nuevo baseline, confirmando que el gate funciona como debe.

**Resultado**: los 6 dominios nombrados explícitamente (`emails`, `support-tickets`, `promotions`, `settings`, `agent-platform`, `warranty legacy`) tienen ahora schemas con campos reales y exhaustivos derivados de los modelos Sequelize y las respuestas reales de cada controller, en vez de `additionalProperties: true` sin más. `agent-platform` se dejó deliberadamente abierto solo en las 4 operaciones donde el propio `AgentPlatformQueryPort` declara `Promise<unknown>` (no hay contrato TypeScript que documentar con precisión). Verificación: `pnpm lint:openapi` (mismo warning pre-existente y aceptado), `pnpm typecheck`, `pnpm build`, `pnpm check:openapi:sync` (5 gates en verde), `pnpm test` (contrato + suite completa) — todos en verde. Cero cambios de comportamiento runtime; todo el trabajo fue spec + tooling.

**Qué queda para una futura sesión** (fuera del alcance explícito de esta tanda, no una regresión): ~60 operaciones repartidas en dominios no nombrados esta vez (admin-users, admin-orders/payments, admin-notifications/reportes, admin-reviews, admin-audit, checkout, dashboard, popups admin, atributos, delivery-pins, webhooks, calculadora, transferencias) siguen con cuerpos `additionalProperties: true` heredados de la Ronda 4 — mismo patrón de trabajo que este round, dominio por dominio.

### Ronda 6 (misma sesión, continuación tras "continua") — el resto de dominios `additionalProperties: true`

Terminados los 6 dominios explícitos de la Ronda 5, se continuó con el resto de la superficie que aún tenía schemas nombrados pero cuerpos abiertos, dominio por dominio con el mismo método (leer controller → use case → service/adapter → modelo Sequelize real, nunca inferir campos):

1. **admin-users + security (11 operaciones)**: `AdminUser*`, seguridad (`AdminUserSecurityOverviewResponse` con sub-schemas nuevos `AdminSecurityGeoInfo`/`AdminSecurityDeviceOverview`/`AdminSecuritySessionOverview`/`AdminSecurityLoginAttemptOverview`/`AdminSecurityIncident`), denylist de IPs, revocación de sesiones/dispositivos, 2FA — y sus equivalentes de autoservicio (`UserSecurityOverviewResponse`, etc.). Bug real encontrado: `AdminIpDenylistEntry` documentaba el campo como `ip` cuando el modelo real (`DeniedIPEntry`) usa `ipAddress`, y el wrapper real es `{ denylist }`, no `{ entries }` — corregido.
2. **orders/payments/transfers/calculator (12)**: nuevo schema `Transfer` (compartido de verdad entre `/payments/transfers/*` público y `/admin/payments/transfers/*` — mismo controller montado dos veces, igual que promotions en la Ronda 5) y `PricingComputationResult`/`AdminPaymentTransaction` para la calculadora de precios y el historial de pagos.
3. **audit/reports/notifications (6)**: estadísticas de auditoría, `AdminNotification`, y separación de `AdminNotificationAnalyticsResponse` en dos schemas reales (`AdminNotificationAnalyticsResponse` vs `AdminNotificationDeliveryAnalyticsResponse`) porque compartían un solo nombre para dos operaciones con formas distintas — mismo patrón que el `AdminEmailProviderStatusResponse` de la Ronda 5.
4. **reviews (6)**: el schema `Review` estaba vacío (`additionalProperties: true` sin ni un campo) pese a ya estar referenciado por varias operaciones — ahora tiene los campos reales del modelo. Nuevo `ReviewRequest` reusado entre `/reviews/*`, `/review-requests/*` (dos rutas legacy duplicadas para las mismas estadísticas, documentadas con union de formas) y `/admin/review-requests`.
5. **resto disperso (11)**: backups, borrado de variante de producto, estadísticas de atributos y de PINs de entrega, dashboard admin, popups, plantillas de email — y dos **bugs de contrato reales** en el módulo de emails legacy: `POST /email/webhook/inbound`, `POST /email/inbound/raw` y `POST /webhooks/brevo` estaban documentados como `201` devolviendo un envelope `{ data }`, pero los controllers responden `200` con un objeto **plano** (`{ success, action, ticketId }` / `{ success, message }`) sin envolver en `data` — corregido el status code y la forma exacta en los tres.

**Resultado**: de los ~79 schemas `additionalProperties: true` sin campos declarados que quedaban al cierre de la Ronda 5, quedan 14 — y los 14 son casos ya evaluados y dejados abiertos **a propósito**: 5 son falsos positivos del detector (el array interno ya tiene items tipados, solo sobra el flag redundante en el wrapper), y 9 son genuinamente dinámicos con la razón documentada inline (`AdminSettingsResponse`/`GroupResponse`/`UpdateResponse` — diccionarios de configuración con claves variables; `AdminReportResponse` — forma distinta por tipo de reporte; `PaymentGatewayResponse` — payload de gateway externo; `AgentPlatformDataResponse` — puerto tipado `Promise<unknown>`; `AdminUserDetailResponse` — forma variable por caso de uso). No queda ningún schema nombrado con cuerpo abierto sin una razón explícita.

`info.version` subido de `0.2.0` a `0.3.0` (mismo patrón de la Ronda 5: el ratchet de breaking changes detectó correctamente el endurecimiento de tipos y exigió el bump). Verificación: `pnpm lint:openapi`, `pnpm typecheck`, `pnpm build`, `pnpm check:openapi:sync` (5 gates), `pnpm test:ci` (suite completa) — todos en verde. Cero cambios de comportamiento runtime.

### Ronda 7 (misma sesión) — Fase 3 parcial: resuelta la contradicción de `/auth/refresh`

El plan original (Fase 3, punto 2) pedía resolver una contradicción real entre spec y código: el contrato ya documentaba (`ClientTypeHeader` = `X-Client-Type: mobile`, schemas `RefreshTokenData`/`LoginVerifyData` con `token`/`refreshToken` opcionales) un diseño completo de auth móvil — pero `src/modules/auth/auth.controller.ts` nunca lo implementaba: `refresh()` solo leía la cookie (ignorando el body pese a que hasta sus propios logs anticipaban `hasBodyRefreshToken`), y ni `refresh()` ni `loginVerify()` devolvían tokens en el JSON bajo ninguna circunstancia. Cambio de comportamiento real (no solo de spec), hecho con confirmación explícita del usuario dado que toca autenticación en producción:

1. `refresh()` ahora acepta el refresh token desde `req.body.refreshToken` como fallback si no hay cookie (cookie tiene prioridad si ambos están presentes).
2. `refresh()` y `loginVerify()` incluyen `token`/`refreshToken` en el body de la respuesta JSON únicamente cuando el request trae `X-Client-Type: mobile` — son los mismos tokens que ya se emiten en las cookies, no un otorgamiento de acceso nuevo. Sin ese header (o con `X-Client-Type: web`), el comportamiento es idéntico al de antes: nunca se exponen tokens en el body, solo cookies httpOnly.
3. `openapi/openapi.yaml` no necesitó cambios — el contrato ya describía este comportamiento exacto; era el código el que estaba desactualizado.

**Pruebas nuevas** (`tests/auth-http-characterization.test.ts`, 9 casos agregados sobre el arnés HTTP real ya existente — servidor Express real + controller real, no mocks del propio controller): fallback por body sin cookie, prioridad de cookie sobre body, `X-Client-Type: mobile` expone tokens en ambos endpoints, `X-Client-Type: web` y ausencia de header se comportan igual (incluye un caso explícito rotulado "regresión de seguridad" que falla si algún cambio futuro filtra tokens a web por accidente), `refreshToken` no-string en el body se ignora sin romper el request. Las 12 pruebas preexistentes de este archivo y las 6 de `auth-refresh-characterization.test.ts` (capa de servicio: rotación, replay, expiración, revocación) siguen pasando sin modificarse — confirman que el comportamiento web no cambió ni un byte. Verificación: `pnpm typecheck` y `pnpm test:ci` (suite completa) en verde.

**Qué queda de Fase 3, todavía no tocado**: agregar el security scheme `bearerAuth` al spec y expresar las alternativas de seguridad por operación (hoy todo el contrato asume `cookieAuth`), documentar 2FA/dispositivos/revocación end-to-end para móvil, y probar aislamiento de sesiones entre ambos transportes de punta a punta. La contradicción puntual de `/auth/refresh` que motivó esta ronda ya está cerrada.

### Ronda 8 (misma sesión) — Fase 6: contrato AsyncAPI de Socket.IO + push y navegación

1. **Inventario real de Socket.IO** (`src/services/socket.service.ts` + `expastore-frontend/src/services/socket.ts`): la superficie es chica y está completamente cubierta. Servidor → cliente: un solo evento, `notification`, emitido a las salas `user:{userId}` **y** `notifications:{userId}` a la vez. Cliente → servidor: `subscribe:notifications` y `unsubscribe:notifications`, ambos sin payload. Auth del handshake: JWT por `auth.token` → `query.token` → cookie `token`. Hallazgo: `socketService.broadcast(event, data)` existe pero **no tiene ni un solo llamador** — superficie muerta, documentada como tal en vez de inventarle un contrato. Segundo hallazgo, ya asumido por el frontend en comentarios propios (`useOrderConfirmation.ts`, `MyOrdersPage.tsx`): los flujos que necesitan avisos en vivo sin evento propio reusan deliberadamente el canal genérico `notification`.

2. **`expastore-backend/openapi/asyncapi.yaml`** (AsyncAPI 3.1.0, nuevo): canales, operaciones, payload real de `notification` (el subconjunto exacto que arma `deliverRealtime`, sin `userId` ni `updatedAt`), security schemes del handshake con los tres orígenes del token en orden, y secciones de transporte (path `/socket.io`, websocket con fallback a polling, CORS con `credentials`), salas y reconexión (política del cliente: 5 intentos, backoff 1000→5000 ms; corte inmediato ante error de auth; re-`subscribe` tras cada reconexión; y el punto importante para móvil: **las notificaciones emitidas con el socket caído no se reenvían** — Socket.IO es entrega best-effort, la cola no existe, la fuente de verdad es HTTP). Validado con el CLI oficial de AsyncAPI: *"File openapi/asyncapi.yaml is valid"*, sin governance issues. El validador encontró 3 errores reales en el primer borrador (`info.summary` e `info.license.identifier` no existen en AsyncAPI —sí en OpenAPI 3.1—, y la versión 3.0.0 estaba desactualizada); los tres corregidos.

3. **`docs/realtime-and-push.md`** (nuevo): la tabla de los 3 canales de entrega (tiempo real / Web Push / email) con cuál sirve para móvil nativo y cuál no, el payload real de Web Push con su TTL de 24 h y la limpieza de endpoints 404/410, y —lo más importante para no vender humo— **qué NO existe**: no hay FCM ni APNs, ni tabla de device tokens, ni endpoint de registro; un cliente móvil hoy solo recibe avisos con la app abierta vía Socket.IO, más email como respaldo. Se listan los 3 pasos concretos que haría falta implementar. Igual con navegación: no hay deep links ni Universal Links; el contrato de navegación disponible es `actionUrl` como ruta relativa del frontend. Y los callbacks de pago (PayPal `return_url`/`cancel_url`, Payphone `returnUrl`/`cancelUrl`) vuelven al frontend web, no a la app — con la advertencia de que la confirmación real se lee del backend, no de haber aterrizado en la URL de éxito.

4. **Enlazado desde el portal**: `info.description` de `openapi.yaml` ahora apunta a ambos documentos complementarios. Nuevo script `pnpm lint:asyncapi` (usa `npx` bajo demanda; no agrega dependencia al `node_modules` del backend).

Verificación: `pnpm lint:asyncapi` (válido), `pnpm lint:openapi` (mismo warning pre-existente aceptado), `pnpm check:openapi:sync` (5 gates en verde — el cambio a `info.description` no altera la firma del contrato, así que no hizo falta bump de versión ni regenerar baseline).

### Ronda 9 (misma sesión) — Fase 3 completa y Fase 8 en lo que no requiere infraestructura viva

**Hallazgo principal, verificado con prueba antes de documentarlo**: el soporte Bearer del backend es real pero **solo alcanza para lecturas**. `authenticate` acepta `Authorization: Bearer` en toda ruta protegida, pero `app.use(csrfProtection)` es global y no exceptúa credenciales Bearer, así que una mutación autenticada solo con Bearer responde `403 CSRF_TOKEN_REQUIRED` — y en producción además exige `Origin`/`Referer`, que una app nativa no manda. No lo deduje leyendo el código: escribí `tests/csrf-bearer-mutation-characterization.test.ts`, que levanta el middleware real y comprueba los tres casos (lectura con Bearer pasa; mutación con Bearer + Origin de confianza es rechazada; app nativa sin Origin también). De paso, la prueba falló primero por asumir mal el código de error (`CSRF_TOKEN_MISSING` en vez del real `CSRF_TOKEN_REQUIRED`) — otra razón para verificar en vez de suponer.

1. **`bearerAuth` en el spec, aplicado con honestidad (Fase 3, punto 4)**: nuevo security scheme `bearerAuth` (http/bearer/JWT) y descripciones reales para `cookieAuth` y `csrfToken`. Se agregó como alternativa vía script en las **193 operaciones de lectura** protegidas y en **ninguna** de las 259 mutantes, porque ahí no funciona. El contrato describe lo que el runtime permite hoy, no la intención. La limitación y el arreglo posible (exceptuar de CSRF los requests con Bearer **y sin** cookie de sesión — la condición doble evita que un atacante eluda CSRF mandando un Bearer basura junto a la cookie de la víctima) quedan escritos, sin implementarse: tocar un middleware de seguridad global merece decisión explícita.

2. **`docs/mobile-auth-guide.md` (Fase 3, punto 5)**: flujo de punta a punta para un cliente móvil — registro/activación (con la salvedad de que `/auth/activate` todavía no soporta `X-Client-Type: mobile`), login con tokens en el body, 2FA, uso de rutas protegidas, refresh rotatorio con los 4 errores concretos a manejar (incluido `REFRESH_RACE_LOST`, que **no** debe cerrar sesión), logout, y aislamiento de sesiones entre transportes.

3. **SDK generado y cliente de control (Fase 8, parte factible)**: `pnpm generate:sdk` produce tipos TypeScript desde el contrato (25.475 líneas) y `pnpm verify:sdk` los compila junto a `sdk/control-client.ts` en modo `strict` con `skipLibCheck: false`. El cliente de control no es decorativo: expresa el flujo móvil usando *solo* los tipos generados (si el contrato no describiera `X-Client-Type` o los campos opcionales `token`/`refreshToken`, no compilaría) y lee campos que la Ronda 6 tipó de verdad (`Review.status` como enum, `Transfer.attemptsRemaining`, `AdminNotification.isRead`), así que si alguien los devolviera a `additionalProperties: true` sin campos, el build del SDK falla. `info.version` → `0.4.0` y baseline regenerado.

**Lo que sigue sin poder hacerse en una sesión de este tipo** (Fase 8, criterio de cierre): compilar un cliente móvil objetivo y ejecutar los ~15 recorridos certificados (registro/login/2FA, catálogo, carrito, checkout y pago de prueba, retiro/envío, órdenes, perfil, garantía) contra un entorno descartable, verificando expiración, reintentos, pérdida de red e idempotencia. Eso necesita servidor + base de datos + mocks de gateways corriendo; es trabajo de QA/infraestructura, no de contrato. El contrato ya está en condiciones de soportarlo: genera un SDK que compila y describe la auth móvil de punta a punta.

### Ronda 10 (misma sesión) — Fase 3 cerrada: Bearer también sirve para mutaciones

Con el ok explícito del usuario se aplicó el cambio que la Ronda 9 dejó diagnosticado pero sin implementar (la edición de `src/middlewares/csrf.middleware.ts` la hizo el usuario a mano, porque el clasificador del entorno bloquea ese archivo). `csrfProtection` ahora exceptúa las peticiones autenticadas **solo** por `Authorization: Bearer` — es decir, con Bearer y **sin** cookie de sesión.

**El fundamento, explícito en el código**: CSRF protege contra credenciales *ambientales* (la cookie que el navegador adjunta por su cuenta). Un origen atacante no puede setear el header `Authorization` en una petición cross-site: fuerza preflight CORS, que este backend solo concede a sus propios orígenes. La condición doble es lo que sostiene la seguridad: si la petición trae además la cookie, es esa la credencial que `authenticate` va a usar (`cookieToken || bearerToken`), así que sigue siendo ambiental y se exige CSRF igual. Sin esa segunda condición, adjuntar un Bearer cualquiera a la sesión de la víctima saltearía la protección.

**Las pruebas** (`tests/csrf-bearer-mutation-characterization.test.ts`, reescrito de 3 a 13 casos sobre el middleware real). Además de los dos casos que habilitan el flujo móvil, ocho existen para que la excepción no se ensanche por accidente: Bearer + cookie exige CSRF; cookie sola exige CSRF; sin credenciales exige CSRF; y `Basic`, `bearer` en minúscula, `Bearer` sin token, `Bearer` sin espacio y `authorization` vacío no exceptúan nada. Los últimos dos verifican que el camino web no cambió (par CSRF válido pasa; par que no coincide entre cookie y header es rechazado). Un test falló al principio por usar `csrf-token` en vez del nombre real `csrf_token` — corregido, y de paso el caso "cookie CSRF sola" estaba pasando por la razón equivocada.

**Contrato**: `bearerAuth` pasó de 193 a **452 operaciones protegidas** (todas: lecturas y mutaciones); la descripción del scheme documenta la excepción y su límite. `info.version` → `0.5.0`, baseline regenerado, SDK regenerado y compilando.

Con esto la Fase 3 queda cerrada: una app móvil puede registrarse, iniciar sesión, completar 2FA, renovar, **mutar** y cerrar sesión usando solo el contrato publicado y su token, sin cookie jar.

### Cómo continuar

- `pnpm inventory:openapi` — regenerar los 3 reportes tras cualquier cambio de rutas o spec.
- `pnpm lint:asyncapi` — validar el contrato de tiempo real tras tocar eventos Socket.IO.
- `pnpm verify:sdk` — regenerar el SDK desde el contrato y compilar el cliente de control; falla si el contrato deja de ser consumible por un cliente generado.
- `pnpm generate:openapi-allowlist` — correr después de corregir una brecha (la entrada desaparece sola) o para aceptar una nueva conscientemente (nunca para silenciar una regresión sin investigarla).
- `pnpm generate:openapi-baseline` — correr después de subir `info.version` conscientemente tras un cambio de contrato intencional (nunca para silenciar una regresión sin investigarla).
- `pnpm check:openapi:sync` — gate que debe seguir en verde en cada cambio (deriva + metadatos + prohibición de `GenericDataResponse` + breaking changes); ya está encadenado en `pnpm release:check`.
- Los nuevos tags admin (`AdminProducts`, `AdminOperations`, `AdminUsers`, `AdminSecurity`, `AdminOrders`, `AdminPayments`, `AdminAudit`, `AdminNotifications`, `AdminWarranty`, `AdminReviews`) agrupan toda la superficie documentada en la Ronda 3 — útil como punto de partida para navegar el spec.
