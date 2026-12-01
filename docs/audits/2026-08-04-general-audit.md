# Auditoría general de ExpaStore — módulos restantes y estado arquitectónico

> **Fotografía histórica del 2026-08-04.** Este documento registra el estado observado en esa fecha y no reemplaza el código, el contrato OpenAPI, los tests ni el estado vigente de seguridad. Los hallazgos deben revalidarse contra los repositorios propietarios antes de tratarlos como actuales.

## Resumen ejecutivo

La pasada general encontró riesgos reales fuera de checkout/pagos, wizard de productos y gestión de usuarios. Los más urgentes se concentran en cinco invariantes de negocio y operación: cupones/promociones pueden sobrepasar límites concurrentemente; el inventario agregado de productos con variantes ya está desfasado en la BD de desarrollo; garantías permiten abrir un nuevo reclamo cuando el anterior está `approved`; el endpoint legado de PIN puede consumir la prueba de entrega sin completar la entrega; y un restore de backup puede terminar parcialmente y aun reportar éxito.

La arquitectura está más avanzada que lo sugerido por la auditoría de julio: 28 de 36 módulos tienen composition root y 26 muestran las tres carpetas `application/domain/infrastructure`. Sin embargo, la adopción de Ports & Adapters no es todavía una convención operacionalmente uniforme: buena parte de la lógica sigue concentrada en services/adapters de 600–1.700 líneas, el guardrail automatizado solo protege explícitamente una fracción de módulos y existen superficies HTTP reales que `check:openapi:sync` no cubre.

Las seis verificaciones solicitadas pasan. Eso no contradice los hallazgos: los checks actuales validan tipos, reglas estructurales parciales y 627 tests, pero no cubren varias carreras, invariantes ni paridad runtime/OpenAPI descritas abajo.

No se modificó código ni configuración. Las únicas modificaciones de esta pasada son esta fotografía histórica y la sincronización puntual de `SECURITY_STATUS.md`.

## Fecha, alcance y fuentes

- Fecha local de la auditoría: `2026-08-04` (`America/Guayaquil`).
- Repositorio documental: `1cf7331ef0e7e59175f2f0e861c48f40cecf1ce9`.
- Backend: `b1865084d10462a8cf859754417b1fefe75b1577`.
- Frontend: `ab20549016c30c208a43644f190132b5a1697d39`.
- Árboles de trabajo: limpios al inicio de la auditoría.
- Excluido como auditoría profunda: checkout/pagos, wizard de creación/edición de productos y gestión de usuarios, ya cubiertos en las auditorías del 2026-07-28, 2026-07-30 y 2026-08-03.
- Incluido: catálogo/productos fuera del wizard, categorías, inventario, pricing/descuentos, cupones, promociones, reseñas, wishlist, CMS/blog, popups, media, contacto, email/soporte, notificaciones, agentes/copiloto, shipping/pickup, delivery PINs, direcciones, garantías, reportes, backups, health/status y módulos auxiliares.

Metodología:

1. Lectura de código backend, frontend, OpenAPI, migraciones y tests.
2. Exploración paralela por dominios con evidencia `archivo:línea`.
3. Ejecución de checks globales y tests.
4. Consultas de solo lectura a PostgreSQL de desarrollo, sin exponer IDs ni datos personales en este reporte.
5. Smoke test real en Chrome sobre `localhost`, con la sesión de desarrollo existente. No se usó el navegador embebido prohibido.
6. No se ejecutaron reproducciones destructivas o mutantes cuando no había fixtures inequívocamente descartables.

## Verificaciones ejecutadas

| Repositorio | Comando solicitado | Resultado real |
|---|---|---|
| backend | `npm run typecheck` | PASS, exit 0 |
| backend | `npm run check:architecture` | PASS, `Backend architecture guardrails: OK` |
| backend | `npm run check:schema` | PASS, exit 0; ver salvedad de schema health más abajo |
| backend | `npm run check:openapi:sync` | PASS, contrato canónico verificado |
| backend | `npm run test` | PASS, 111 suites / 627 tests / 0 snapshots |
| frontend | `npm run typecheck` | PASS, exit 0 |

Los errores que aparecen en el log de Jest durante algunos casos son salidas esperadas de tests negativos; el resultado final fue completamente verde.

## Mapeo de módulos auditados

| Grupo | Módulos/backend principales | Superficie frontend/runtime | Estado resumido |
|---|---|---|---|
| Catálogo | `products`, `categories`, `inventory`, `pricing`, `discounts` | tienda, búsqueda, detalle, admin products/categories | Arquitectura mixta; deriva real de stock de variantes |
| Incentivos | `coupons`, `promotions` | cupones en checkout, admin descuentos/promos | Invariantes parciales y carreras de límites |
| Engagement | `reviews`, `wishlist`, `popups`, `notifications` | producto, dashboard, admin reviews/popups/notifications | Funciona en smoke test; métricas/votos no idempotentes |
| Contenido | `settings` (pages/blog), `media` | `/admin/content`, `/blog`, `/p/:slug` | Sanitización previa sigue vigente; falta atomicidad/lifecycle |
| Soporte | `contact`, `email-management`, `support-tickets` | `/contact`, `/admin/emails` | Threading y proveedor activo sin invariantes suficientes |
| Agentes | `agent-platform`, copiloto admin legacy | `/admin/agents` | Aprobaciones y auditoría requieren endurecimiento |
| Logística | `shipping`, `locations`, `addresses`, `delivery-pins` | shipping admin, pickup, entregas | UI de tarifas rota; múltiples guardrails ausentes |
| Garantías | `warranty`, `warranties`, admin warranty | `/admin/warranties`, dashboard cliente | Namespace doble y máquina de estados vulnerable |
| Operación | reports, backups, `health`, `status`, `docs` | `/admin/reports`, `/admin/backups`, health | Falsos éxitos/ceros y exposición del deep health |

Smoke test en Chrome real: cargaron sin error bloqueante `/admin/categories`, `/admin/discounts/coupons`, `/admin/content`, `/admin/popups`, `/admin/reviews`, `/admin/warranties`, `/admin/shipping`, `/admin/reports`, `/admin/notifications`, `/admin/agents`, `/admin/backups` y `/admin/emails`.

## BUGS CRÍTICOS / ALTOS

### C1. `/coupons/apply` confía en datos comerciales del cliente y no serializa límites

**Impacto:** crítico — descuento indebido, sobreuso y deriva de contadores. **Esfuerzo:** M/L.

- El controller recibe `orderId`, `couponCode`, `items` y `subtotal` desde el body y deriva el scope desde esos datos sin cargar la orden ni verificar ownership/importe real (`expastore-backend/src/modules/coupons/coupon.controller.ts:280-293`).
- La elegibilidad se valida antes de la transacción; después se incrementa y crea el uso de forma incondicional (`coupon.service.ts:589-626`).
- `coupon_usages` solo tiene índices no únicos para cupón/usuario y orden (`coupon-usage.model.ts:82-89`). Aplicaciones paralelas o repetidas pueden duplicar uso.
- `/release` elimina duplicados pero decrementa el contador una sola vez (`coupon.service.ts:804-829`).
- La BD de desarrollo no tiene duplicados ni deriva hoy; es una carrera latente, no daño ya observado.

### C2. Updates parciales de promociones corrompen invariantes

**Impacto:** alto — una edición inocente cambia la mecánica de la promoción. **Esfuerzo:** M.

- `promotion.controller.ts:97` normaliza el body parcial como si fuera un estado completo.
- Si `discountType` no viene, el normalizador agrega siempre `freeShipping=false`; un `PUT {name}` desactiva silenciosamente el envío gratis (`promotion.validation.ts:241-274`).
- `discountValue` no se valida contra el tipo persistido y `endsAt` no se compara con `startsAt` persistido (`:243-258`).
- El use case persiste el resultado sin fusionar y revalidar el estado efectivo (`promotion-admin.use-cases.ts:59`).
- Verificación pura con el normalizador real: `{name:'Cambio'}` produjo `freeShipping:false`; `discountValue:500` y una fecha final aislada inválida fueron aceptados.

### C3. El límite de usos de promociones tiene una carrera confirmada por el orden del código

**Impacto:** crítico en campañas limitadas. **Esfuerzo:** M.

- La promoción se evalúa y compara contra `usageCount` antes del lock (`order-checkout.service.ts:586`).
- Después de crear la orden se bloquea la fila, pero se incrementa a ciegas y se crea el uso sin revalidar el límite (`order-creation.service.ts:536-545`).
- Dos checkouts con `usageLimit=1` pueden obtener el beneficio y dejar contador 2.

### C4. Stock agregado de productos con variantes ya está desfasado

**Impacto:** crítico — disponibilidad, búsqueda y alertas pueden usar stock falso. **Esfuerzo:** M.

- Crear/editar variantes sincroniza `Product.stock` (`product-variant.service.ts:219-253`).
- Venta/restauración cambia `ProductVariant.stock` pero no vuelve a sincronizar el producto padre (`order-inventory.service.ts:127-133`, `:289`).
- Consulta real en BD dev: **4 productos** con `products.stock != SUM(stock de variantes activas)`, diferencia absoluta total **654**, máxima **395**.
- Para variantes con backorder, `shouldMutateInventory` devuelve false y la venta salta por completo decremento, movimiento y alerta (`order-inventory.service.ts:56-64`, `:127-128`). Hoy no hay variantes backorder activas en dev.

### C5. Garantías acepta un nuevo reclamo cuando el anterior está aprobado

**Impacto:** crítico — doble reposición/reembolso. **Esfuerzo:** S para el estado; M para concurrencia/BD.

- `ACTIVE_CLAIM_STATUSES` solo incluye `pending` e `in_review` (`warranty.domain.ts:3`).
- La máquina de estados define `approved -> resolved`, por lo que `approved` todavía no es terminal (`:5-11`).
- Elegibilidad usa esa lista incompleta (`warranty.service.ts:481-493`), de modo que un claim aprobado deja de bloquear otro claim para el mismo item.
- Además, elegibilidad y create están separados, sin transacción/lock (`warranty.service.ts:355-386`, `:446-493`) y no existe constraint único parcial en `warranty_claims`; dos POST concurrentes también pueden duplicar.
- BD dev: existe al menos un claim `approved`; no se ejecutó el POST mutante sobre datos posiblemente no descartables.

### C6. Admin warranty puede violar estados terminales y perder carreras

**Impacto:** alto — estados y notificaciones contradictorios. **Esfuerzo:** M.

- `updateClaimStatus` lee sin lock y separa update/auditoría, sin transacción (`admin-warranty.service.ts:208-267`). Dos admins pueden aprobar/rechazar desde el mismo estado; gana el último y ambos notifican.
- `cancelClaim` no usa `canTransitionClaimStatus` y puede convertir incluso `resolved` a `rejected` (`:535-558`).

### C7. `/delivery-pins/verify` consume el PIN sin completar la entrega

**Impacto:** crítico — pedido queda `shipped` con PIN inutilizable. **Esfuerzo:** S/M.

- La ruta admin sigue publicada (`deliveryPin.routes.ts:19`; OpenAPI `openapi.yaml:2954`).
- Controller/servicio verifican y consumen el PIN, marcándolo usado y vaciándolo, pero no actualizan order/shipment (`deliveryPin.controller.ts:25-42`; `deliveryPin.service.ts:205-221`, `:297-316`).
- El flujo correcto sí actualiza orden/historial dentro de transacción (`order-status.service.ts:248-314` y `service-admin-order-management.adapter.ts:1442-1505`).
- El frontend conserva un wrapper legacy a este endpoint (`expastore-frontend/src/services/deliveryPinApi.ts:69-75`), aunque la UI actual usa el flujo admin correcto.
- La verificación legacy tampoco usa transacción/row lock para intentos concurrentes (`deliveryPin.service.ts:245-252`).

### C8. Restore de backup puede ser parcial y reportar éxito

**Impacto:** crítico de integridad/recuperación. **Esfuerzo:** M.

- El restore invoca `psql` sin `-v ON_ERROR_STOP=1` y sin `--single-transaction` (`backup.service.ts:373-383`).
- `runProcess` solo decide por exit code (`:184-192`); `psql` puede continuar tras errores SQL y salir 0.
- El controller no pone la aplicación en mantenimiento ni bloquea escrituras durante el restore (`admin-backup.controller.ts:211-246`).
- No se reprodujo contra la BD compartida; debe probarse en una base desechable con un dump sanitizado y un statement inválido intermedio.

### C9. Aprobaciones de agentes pueden ejecutar dos veces y cerrar con estado falso

**Impacto:** alto — doble side effect administrativo. **Esfuerzo:** M.

- `resolveApproval` lee `pending`, actualiza y ejecuta sin transacción, lock ni compare-and-set (`agent-platform.service.ts:556-658`).
- Dos approvals simultáneos pueden superar el mismo chequeo.
- Marca `approved` antes de ejecutar (`:572-577`); si la ejecución falla, el fallo queda en payload y el run puede terminar `completed` (`:630-675`).
- No hay tests directos del módulo `agent-platform`.

### C10. Proveedores de email pueden quedar todos inactivos

**Impacto:** alto — soporte/notificaciones por correo quedan inoperables. **Esfuerzo:** S/M.

- `deactivate()` no protege al único proveedor activo (`email-provider-config.service.ts:195-199`).
- `activate()` registra en manager, desactiva todos y activa el elegido en pasos sin transacción/lock (`:171-191`). Fallo intermedio o activaciones concurrentes pueden desalinear memoria y BD.
- BD dev tiene 0 proveedores configurados; no había fixtures con los cuales hacer una reproducción segura.

### C11. Threading inbound de soporte no garantiza pertenencia y puede fragmentar hilos

**Impacto:** alto de aislamiento/soporte. **Esfuerzo:** M/L.

- `respondToTicket` envía sin `In-Reply-To`/`References` (`support-ticket.service.ts:426-436`). El ID del proveedor vive en `EmailLog`, no en el ticket (`email-management.service.ts:127-153`).
- Inbound busca `messageId`, `inReplyTo` y `references` únicamente contra `SupportTicket.threadIdentifier`, nunca contra `EmailLog` (`inbound-email.service.ts:78-98`): una respuesta real puede crear otro ticket.
- Si encuentra identificador, adjunta/reabre sin comprobar que el remitente coincida con `customerEmail`/usuario del ticket (`:144-180`). Un header correlacionable puede insertar contenido en otro hilo.

### C12. CMS page/revisión/publicación no es atómico

**Impacto:** alto de contenido/gobernanza. **Esfuerzo:** M.

- El siguiente número usa `count + 1` (`sitePage.service.ts:308-333`) y hay unique `(page_id, revision_number)` (`sitePageRevision.model.ts:220`): dos guardados concurrentes pueden colisionar.
- Crear página, crear revisión y mover punteros son escrituras separadas sin transacción (`sitePage.service.ts:336-406`).
- Publicar también separa página y snapshot (`:409-427`). Fallos intermedios dejan estado parcial.

### C13. No hay guardrail de cobertura logística mínima

**Impacto:** alto — checkout físico puede quedarse sin opciones. **Esfuerzo:** M.

- Se puede desactivar el último carrier (`shipping-carriers.service.ts:287-294`).
- Se pueden desactivar/eliminar todas las rates de una zona (`shipping-rates.service.ts:274-300`) y todas las pickup locations (`store-locations.service.ts:359-367`).
- El cálculo termina en 404 sin rate/carrier (`shipping.service.ts:197-223`). No existe operación transaccional de reemplazo de cobertura ni modo mantenimiento explícito.

## Otros bugs confirmados

### Shipping muestra `$N/A` para tarifas reales

**Impacto:** M/Alto visible. **Esfuerzo:** S.

- Sequelize devuelve `DECIMAL` como string, pero el frontend tipa `baseRate/perKgRate` como number y no normaliza (`expastore-frontend/src/services/admin.shipping.ts:244-261`).
- La tabla exige `typeof === 'number'` y de otro modo muestra N/A (`adminShipping.tabs.tsx:373-376`); el modal también rechaza el string con `Number.isFinite` (`adminShipping.modals.tsx:374-415`).
- Chrome real: las **15** filas de tarifas mostraron `$N/A` para base y por kg.
- BD real: las 15 tienen `base_rate` no nulo, entre **3.50 y 6.50**.

### Update parcial de rate permite ventana imposible

- `normalizeRateData` compara min/max solo cuando ambos vienen (`shipping-rates.service.ts:64-72`).
- `updateRate` no combina con valores persistidos (`:253-260`) y el modelo solo valida cada campo `>=1` (`shipping-rate.model.ts:122-144`). Un PUT de `min=10` sobre `max=5` pasa.

### Zonas de shipping pueden solaparse concurrentemente

- La validación de provincia única es read-then-write sin transacción (`shipping-zones.service.ts:121-138`, `:172-200`).
- La BD no tiene exclusión/constraint por provincia; el cálculo toma el primer row (`shipping.service.ts:181-187`).
- La BD sí tiene unique real `(carrier_id, zone_id)` para rates; se descarta como hallazgo actual la sospecha de ausencia de ese constraint.

### Direcciones no serializa “máximo 10” ni “una default”

- Dos creates pueden ver count 0 y crear dos defaults o superar el máximo (`sequelize-address-management.adapter.ts:137-190`).
- `setDefault` concurrente tampoco serializa por usuario (`:307-326`) y la BD no tiene índice único parcial de default.

### Reportes transforma una falla técnica en KPIs de negocio cero

- Si falla la query de rentabilidad, el servicio captura y continúa con `profitabilityRows=[]` (`admin-reports.service.ts:597-714`).
- Luego publica revenue/net profit/márgenes 0 e incluso cobertura 100%, sin `partial`/warning (`:744-773`).
- El test actual consagra este comportamiento (`admin-reports.service.test.ts:118-155`).

### Wishlist “mover al carrito” puede borrar sin agregar

- Backend `MoveToCartUseCase` solo elimina de wishlist (`wishlist.use-cases.ts:52-55`).
- Frontend llama `addToCart` sin await/resultado y luego elimina (`WishlistDrawer.tsx:32-37`); `CartContext` devuelve false en fallos y no lanza (`CartContext.tsx:293-337`).
- OpenAPI promete un movimiento (`openapi.yaml:2925-2948`).

### Helpful de reseñas es inflable

- La ruta exige auth, pero controller/use case descartan user y el adapter incrementa a ciegas (`review.controller.ts:96-98`; `review.use-cases.ts:52`; `sequelize-review.adapter.ts:214-218`).
- El `Set` frontend es solo memoria y se pierde al recargar (`ReviewList.tsx:31`, `:62-77`). Falta voto único `(review_id,user_id)`.

### Endpoint alterno de reseñas no tiene validación equivalente

- `/reviews` aplica UUID/rating/comment max 2000; `/review-requests/review` pasa upload al controller y solo valida presencia/rango básico (`review.routes.ts`; `review-request.routes.ts:42-52`; `review-request.controller.ts:42-64`).

### Métrica de conversión de popup equivale a clic

- El CTA llama consecutivamente `trackClick()` y `trackConversion()` (`expastore-frontend/src/components/popups/PopupManager.tsx:216-223`). No hay otro productor de conversiones; CTR y conversión representan casi el mismo evento.

### Lifecycle de media deja archivos remotos huérfanos

- Remove destruye solo la fila (`media.use-cases.ts:33-38`; `sequelize-media.adapter.ts:71-75`) aunque Cloudinary expone delete (`cloudinary.service.ts:140-175`).
- `usageCount` no se incrementa y no protege referencias; un fallo de BD tras upload tampoco compensa el archivo remoto (`media.use-cases.ts:55-66`).

### Admin warranty ofrece configuración placebo

- `warranty_auto_approve_threshold`, `warranty_require_photos` y `warranty_require_receipt` solo se leen/escriben en settings (`admin-warranty.service.ts:572-606`).
- No se consumen en eligibility/create/approval; create acepta imágenes vacías y ni existe receipt en el payload (`warranty.validation.ts:7-20`; `warranty.service.ts:363-386`).

### Delivery admin notifica antes del commit

- El consumo de PIN puede notificar dentro de la transacción antes de completar updates/commit (`service-admin-order-management.adapter.ts:1447-1505`; `deliveryPin.service.ts:305-310`). Un rollback posterior deja una notificación falsa.

## SOBRA

- Dos superficies de copiloto: `/admin/copilot/message` y `/admin/agents/copilot/message`, con auditoría y contrato diferentes. La UI usa la segunda; la primera sí audita (`admin-copilot.controller.ts:18-42` vs `agent-platform.controller.ts:47-61`).
- Rutas admin de popups duplicadas bajo `/admin/popups*` y `/popups*`. No están rotas: `/admin/popups` existe en `admin.routes.ts:55-61`, aplica `authorizeAdminRouteAccess`, y cargó correctamente en Chrome. La superficie externa adicional usa protección equivalente (`requirePrivilegedAdmin + authorizeAdminModules('popups')`, `popup.routes.ts:46-123`), pero recibe `generalLimiter` y no-cache distinto, mientras `/admin` recibe `adminApiLimiter + noCacheHeaders` (`app.ts:443`, `:489`). Un admin puede eludir el límite admin más estricto usando la ruta duplicada. Conviene conservar bajo `/popups` solo lectura/tracking público y hacer canónico el CRUD `/admin/popups`.
- `contact.service.ts` y `media.service.ts` duplican adapters que ya usa el composition root.
- Tipos de popup duplicados entre `popup.types.ts` y `popup-notification.model.ts`.
- Dominio de tickets partido entre `email-management` y `support-tickets`.
- `inventory-reservation.service.ts` implementa reserva/confirmación/timer, pero no tiene consumidores; el flujo real decrementa vía `orderInventoryService`. Tabla/modelo de `stock_reservations` forman un subsistema inerte.
- Coexisten `warranty` y `warranties`; la compatibilidad legacy está documentada, pero sigue generando ownership ambiguo.

## FALTA

- Constraint/serialización para límites de cupón/promoción y votos de reseña.
- Tests de concurrencia para promociones, cupones, garantías, direcciones, zonas, approvals y providers.
- Acción explícita de despublicar CMS pages y separación clara entre guardar y publicar. Hoy guardar una página publicada puede mover directamente `publishedRevisionId` (`sitePage.service.ts:399-402`).
- Lifecycle transaccional/compensable de media.
- Outbox/dedupe para contacto: persiste y luego espera alerta; si alerta falla responde 500 con fila ya creada (`contact.use-cases.ts:26-36`).
- Targeting avanzado de popups en frontend: backend acepta historial de compra; frontend falla cerrado para esos segmentos (`popup.controller.ts:109-132`; `PopupManager.tsx:103-105`).
- Guardrails de paginación en categoría pública (`category.controller.ts:34-37`).
- OpenAPI de `/admin/agents/*`, `/admin/shipping/*`, `/admin/reports/*`, `/admin/backups/*`, `/admin/warranty/*` y `/health/deep`. `check:openapi:sync` pasa pese a estas omisiones.
- Tests reales SMTP/IMAP de threading, restore contra BD desechable y lifecycle Cloudinary.

## FRICCIÓN A REDISEÑAR

- CMS mantiene doble fuente transicional (`site_pages` + settings legacy) y hace hidratación con side effects durante lecturas (`sitePage.service.ts:606-615`).
- La cola de agentes usa `LPOP` sin ack; un crash después del pop deja el run pendiente, y el fallback in-memory se pierde al reiniciar (`agent-run-queue.service.ts:13-33`, `:56-70`).
- Tracking público de shipping fabrica eventos y `new Date()` en cada GET para estados en tránsito (`shipping.service.ts:344-410`); la línea de tiempo parece tracking real pero cambia al refrescar.
- Pickup público devuelve el modelo completo, incluyendo contacto, flags, instrucciones, horarios/blackouts y timestamps (`shipping.controller.ts:20-24`; `store-locations.service.ts:296-303`). La API real confirmó el shape; el reporte omite los valores personales.
- Backups usan nombre con resolución de segundos y no tienen mutex entre scheduler/manual (`backup.service.ts:94-100`, `:274-298`).
- `GetContactByIdUseCase` devuelve el DTO previo aunque marque leído después (`contact.use-cases.ts:47-54`).
- `MediaLibraryModal` tiene dos efectos de carga al abrir (`MediaLibraryModal.tsx:57-68`).
- El mensaje de toggle destacado de reseña evalúa el valor ya mutado y queda invertido (`admin-reviews.service.ts:336-348`).

## Estado real de la arquitectura

### Guardrails automatizados: útiles pero incompletos

`check-backend-architecture.ts` sí impone:

- ausencia de Express/ORM/modelos dentro de `application` y `domain` (`:297-340`);
- composition roots para 12 módulos nominados (`:27-40`, `:429-443`);
- imports cross-module de modelos fuera de allowlists (`:46-84`, `:446-475`);
- boundaries de controllers (`:478-505`);
- wiring concreto de 7 routers/controllers (`:90-173`);
- protección privilegiada de 10 routers (`:175-226`);
- un único pipeline de uploads y magic bytes (`:508-555`).

Gaps reales:

- `ALL_MODULES` omite `discounts`, `docs`, `health` y `pricing` (`:46-53`), por lo que futuros imports ORM cruzados relacionados con esos módulos pueden no resolverse.
- Solo 12 de 36 módulos están en `GUARDED_MODULES`, aunque 28 ya tienen composition root.
- Las reglas de wiring controller/router son listas manuales de archivos concretos, no una convención general.
- La detección de modelo usa regex de imports terminados exactamente en `.model` (`:261-266`) y no analiza exports dinámicos/require/aliases alternativos.
- `*.module.ts`, todos los `*.model.ts` e `infrastructure/` están permitidos estructuralmente (`:55-65`); el script no evalúa si un adapter/composition root se convirtió en nuevo monolito.
- No hay validación runtime de paridad entre routers montados y OpenAPI; por eso faltan familias admin completas aunque `check:openapi:sync` pase.

### Ports & Adapters: convención de destino, no uniformidad alcanzada

- Módulos bajo `src/modules`: 36.
- Con `*.module.ts`: 28.
- Con las tres áreas `application/domain/infrastructure`: 26.
- Planos/utilitarios sin las tres áreas: `discounts`, `docs`, `health`, `inventory`, `security`, `sessions`, `support-tickets`; `pricing` solo tiene infraestructura/servicio.

La dirección es clara y la mayoría de features nuevas la sigue. Sin embargo, trasladar lógica a un adapter no solucionó por sí solo el tamaño: `service-admin-order-management.adapter.ts` tiene 1.691 líneas, `service-admin-product-management.adapter.ts` 1.146, `sequelize-auth-management.adapter.ts` 1.128; siguen services de 600–1.056 líneas en productos, órdenes, cupones, reports, support, warranty, agents y shipping. Por tanto, Ports & Adapters es una regla para código nuevo y una migración parcial, no una garantía actual de separación fina por caso de uso.

### Migraciones: el problema real son dos ledgers y dos árboles

Diagnóstico reproducido:

- `npx sequelize-cli db:migrate:status` carga `dist/config/database-cli.js` y `dist/database/migrations` por `.sequelizerc` (`.sequelizerc:3-7`).
- Ese camino consulta la tabla **`"SequelizeMeta"`**, con 110 filas, y reporta 41 migraciones `down`.
- El runtime `src/server.ts:40-42` ejecuta Umzug desde `src/database/migrator.ts` y, por la configuración Sequelize `underscored:true`, consulta **`sequelize_meta`**, con 151 filas y 0 pendientes.
- La diferencia exacta fue 42 nombres solo en el ledger runtime y `helpers.js` solo en el ledger CLI.
- `dist/database/migrations` tiene 151 archivos y `src/database/migrations` 152: falta en dist `20260804000001-add-target-user-id-to-audit-logs.js`. El CLI ni siquiera puede reportar esa migración como pendiente.
- El schema real contiene las columnas esperadas de los cambios modernos y el runtime ledger dice aplicado. El servidor de desarrollo usa migraciones Umzug, no `sequelize.sync`, porque `USE_SYNC_IN_DEV` no está habilitado (`runMigrations`, `migrator.ts:65-110`).

Riesgo concreto:

1. El mecanismo real de deploy (`pnpm build && pnpm start`) usa runtime Umzug y el ledger lowercase, por lo que no depende de `sequelize-cli`.
2. Cualquier operador que siga usando `sequelize-cli db:migrate` contra esta BD intentará reaplicar 41 migraciones ya registradas en el otro ledger; algunas son idempotentes, otras no, y existe antecedente de una migración operativa destructiva dentro del glob (`run-shipping-migration.js`).
3. Ejecutar CLI sin build previo tampoco ve migraciones nuevas.
4. Los dos comandos pueden afirmar estados incompatibles sobre la misma BD. Debe declararse uno canónico y bloquear/documentar el otro; no se resuelve en esta pasada.

### Convenciones de columnas

La sospecha histórica cambió:

- En la BD actual, `users`, `bank_accounts`, `trusted_devices`, `sensitive_change_authorizations`, `products`, `shipments`, `notifications`, `site_pages` y `blog_posts` usan snake_case.
- Consulta global de `information_schema`: **solo `audit_logs`** conserva columnas camelCase (8 de 14), incluidas `userId`, `createdAt` y `targetUserId`.
- Las migraciones de `audit_logs` declaran esa convención explícitamente, y la migración más nueva preserva la tabla específica (`20260804000001-add-target-user-id-to-audit-logs.js:5-12`). El servicio usa SQL citado y el modelo/fixtures la conocen.

Conclusión: no hay inconsistencia generalizada entre tablas nuevas/viejas; hay una excepción legacy aislada y consciente. No es bug runtime hoy, pero eleva el costo de SQL raw y debe permanecer documentada hasta una migración deliberada.

### Schema health y health público

- `npm run check:schema` pasa porque los dos faltantes detectados (`checkout_sessions.items`, `checkout_sessions.expires_at`) tienen severidad warning.
- `/health/deep` respondió `status:degraded` pero `schema.ok:true`, mientras su propio detalle contenía esos dos checks `fail`; además expuso nombres de tablas/columnas, migraciones pendientes y qué integraciones están configuradas (`deep-health.service.ts:64-108`; `app.ts:499-513`).
- La ruta es pública y no tiene rate limiter, aunque hace queries de DB/migraciones/schema por request.

Esto amerita separar health público mínimo de diagnóstico profundo autenticado/interno, con cache/rate limit, y hacer coherente el agregado `ok/status/failed`.

## Priorización

| Prioridad | Hallazgo | Impacto | Esfuerzo |
|---|---|---:|---:|
| P0 | `/coupons/apply`: confianza en payload + carrera/idempotencia | Crítico | M/L |
| P0 | Stock padre/variantes desfasado y backorder inconsistente | Crítico, daño real en dev | M |
| P0 | Warranty permite otro claim después de `approved` y concurrente | Crítico | M |
| P0 | Delivery PIN legacy consume sin completar entrega | Crítico | S/M |
| P0 | Restore puede ser parcial y reportar éxito | Crítico operacional | M |
| P1 | Límite de promociones se sobrepasa concurrentemente | Alto | M |
| P1 | Update parcial de promociones rompe invariantes | Alto | M |
| P1 | Approval de agentes ejecutable dos veces/estado falso | Alto | M |
| P1 | Threading soporte sin correlación/pertenencia robusta | Alto/seguridad | M/L |
| P1 | Providers email sin guardrail/transacción | Alto | S/M |
| P1 | Máquina de estados admin warranty sin lock/guard | Alto | M |
| P1 | CMS revisiones/publicación sin transacción | Alto | M |
| P1 | Cobertura mínima shipping sin guardrail | Alto | M |
| P1 | `/health/deep` público y diagnóstico inconsistente | Medio/alto seguridad | S/M |
| P1 | Shipping UI muestra N/A con valores reales | Medio/alto visible | S |
| P2 | Reportes convierte fallo en KPIs cero/100% | Medio/alto | S/M |
| P2 | Wishlist move puede perder el favorito | Medio/alto | S |
| P2 | Helpful reviews no es por usuario | Medio | M |
| P2 | Media remote lifecycle/usageCount incompleto | Medio/alto | M |
| P2 | Rate window, zonas y defaults de direcciones concurrentes | Medio | S/M |
| P3 | Duplicados/legacy y fricciones de UX/contrato | Bajo/medio | XS/M |

## Validación pendiente segura

Las siguientes reproducciones requieren fixtures descartables o BD efímera y no se ejecutaron sobre datos compartidos:

1. Dos checkouts simultáneos para promotion/coupon con límite 1.
2. Claim aprobado + nuevo claim, y dos claims simultáneos sobre el mismo order item.
3. Restore con SQL inválido intermedio en PostgreSQL desechable.
4. Dos approvals simultáneos con ejecutor sin side effects externos.
5. Round-trip SMTP/IMAP con ticket y remitente alterno de prueba.
6. Dos saves concurrentes de una CMS page descartable.
7. Provider activations concurrentes sobre configs de prueba.

La ausencia de estas reproducciones mutantes está indicada explícitamente para no convertir datos de desarrollo potencialmente reales en fixtures sin autorización.

## Remediación P0 ejecutada — 2026-08-04

Los cinco hallazgos P0 quedaron corregidos y cubiertos por pruebas de regresión:

1. Inventario de variantes y stock padre sincronizados transaccionalmente; backorder registra stock negativo en lugar de omitir el consumo.
2. Garantías serializadas bajo lock, con `approved` considerado activo e índice parcial único por item comprado.
3. Eliminado el endpoint legacy de Delivery PIN; la entrega solo se confirma mediante el caso de uso atómico que actualiza PIN, orden e historial.
4. Eliminados los writers duplicados de cupones; checkout conserva autoridad sobre el cálculo y la cancelación libera el uso exacto, con unicidad `(coupon_id, order_id)`.
5. Restore de backups configurado fail-closed, con una sola transacción, mutex, mantenimiento HTTP y verificación post-restore.

Evidencia de cierre:

- Backend `8843e1a`: 118 suites y 644 tests aprobados; arquitectura, typecheck, schema, OpenAPI y build aprobados.
- Frontend `1834ba5`: typecheck, arquitectura, lint estricto y build aprobados.
- Migraciones P0 aplicadas en desarrollo mediante el mecanismo runtime Umzug (`sequelize_meta`); 0 derivas de stock y de contador de cupones, con índices únicos presentes.
- Chrome real sin errores visibles en productos, garantías, entregas, cupones y backups. La restauración destructiva no se ejecutó sobre la base compartida.

Riesgo residual deliberado: falta ejecutar un restore con SQL inválido sobre PostgreSQL desechable. La semántica fail-closed está cubierta por pruebas automatizadas, pero no se simuló una restauración destructiva sobre la BD compartida.

## Remediación de hallazgos restantes ejecutada — 2026-08-05

Los hallazgos P1, P2 y P3 confirmados en esta auditoría quedaron remediados en backend y frontend. El ciclo cubrió integridad concurrente de promociones y operaciones administrativas, aislamiento de hilos de soporte, atomicidad CMS, cobertura mínima de logística, protección del diagnóstico profundo, fallos honestos de reportes, conservación de wishlist, voto útil por usuario, ciclo seguro de media, semántica de conversiones, defaults de direcciones, colisiones de backups y eliminación de superficies duplicadas.

Evidencia de cierre:

- Backend: commits `0bf31a7` a `f9b0ea9`; arquitectura, typecheck, schema, OpenAPI y build aprobados; **135 suites y 685 tests aprobados**.
- Frontend: commits `38a372c`, `25c90ff`, `a398bcf` y `018b9f7`; arquitectura, typecheck, lint estricto y build aprobados.
- Migraciones runtime `20260804000001` a `20260804000008` aplicadas y verificadas en el ledger canónico lowercase `sequelize_meta`.
- Google Chrome real: superficies administrativas afectadas accesibles y funcionales; las 15 tarifas visibles mostraron valores monetarios numéricos, sin `$N/A`.

Riesgos residuales reales, fuera de este ciclo: reconciliar los dos mecanismos/ledgers de migración; validar SMTP/IMAP y Cloudinary contra servicios descartables; ejecutar restore fail-closed sobre PostgreSQL desechable; y decidir por separado refactors estructurales mayores como cola durable de agentes, doble fuente CMS, tracking simulado y contrato de pickup. No se hizo push ni se actuó sobre producción.

## Nota de estado posterior — 2026-08-05

Esta auditoría conserva la fotografía y los riesgos que existían el 2026-08-04. El estado vigente cambió después de su cierre: el commit backend `03fb92f` unificó el ledger de migraciones con respaldo previo, convirtió PostgreSQL en fuente durable de la cola de agentes, dejó `site_pages` como fuente CMS canónica, separó las fronteras restantes de doble sanitización y normalizó el contrato de pickup; el commit frontend `404ba7f` adoptó ese contrato.

Las verificaciones externas de SMTP/IMAP, Cloudinary, restore y tracking no se declaran ejecutadas: quedaron preparadas mediante harnesses opt-in y continúan pendientes de recursos descartables reales. Véanse el [estado de seguridad vigente](../../SECURITY_STATUS.md), el [plan de consolidación histórico conservado en Git](https://github.com/expastore/expastore-platform/blob/e095719635866f6e0203fda440fa676c13da8efe/docs/plans/2026-08-05-platform-consolidation-batch.md) y el [runbook de integraciones externas](../operations/external-integration-verification.md).
