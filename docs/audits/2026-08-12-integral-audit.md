# Auditoría integral de ExpaStore

> **Nota de vigencia (2026-11-15):** este documento es una fotografía
> histórica del 2026-08-12. Sus cifras, rutas y conclusiones no describen
> necesariamente el estado actual. Consultar
> [`SECURITY_STATUS.md`](../../SECURITY_STATUS.md) y las auditorías posteriores
> para conocer el estado vigente.

- **Fecha:** 2026-08-12
- **Alcance:** `expastore-backend`, `expastore-frontend` y
  `C:\dev\app_expastore`, incluidos contratos, migraciones, Docker, Vercel, CI y
  configuración versionada.
- **Método:** análisis estático multiagente, seguido de refutación adversaria
  y revisión transversal del flujo alta → carrito → checkout → pedido →
  pago → comprobante.
- **Fotografía revisada:** backend
  `7932eb2cfedc2f4cfb639a4dd3f0dcbc74676c94`; frontend
  `9b6ca43b694e1c4122ac278435c1e8676cc4c94c`; móvil
  `ef824fd5964f5a27fbea8a1f4373b0c5d72e70fe`, incluyendo los cambios locales
  presentes al iniciar.

## 1. Resumen ejecutivo

El estado general no es apto para producción sin corregir primero el flujo de autenticación: cualquier PIN incorrecto aún crea una sesión válida.
El segundo riesgo prioritario es monetario: los cupones limitados a un producto o categoría descuentan el subtotal completo.
El tercero es de pagos: Payphone interpreta incorrectamente montos en centavos menores a 1000, dejando cobros aprobados sin conciliar en órdenes menores a USD 10.
También hay un bypass parcial del segundo factor administrativo, inconsistencias en contadores de promociones y carreras en carrito, colas y schedulers.
La app móvil tiene una rotura contractual al cancelar órdenes y su artefacto Android `release` se firma con la clave de depuración.
El Dockerfile y el despliegue manual no son reproducibles desde un checkout limpio porque ejecutan `npm ci` sin `package-lock.json`.
No se encontraron secretos copiados en este informe; los archivos de entorno reales y la infraestructura desplegada no fueron inspeccionados.

## 2. Tabla de hallazgos

| ID | Severidad | Dimensión | Repo | Archivo:línea | Resumen |
|---|---|---|---|---|---|
| EXP-001 | Crítica | Seguridad | Backend | `src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:318` | Un PIN de login incorrecto termina creando una sesión válida |
| EXP-002 | Alta | Dinero | Backend | `src/modules/orders/order-checkout.service.ts:675` | Un cupón scoped descuenta el carrito completo |
| EXP-003 | Alta | Dinero | Backend | `src/modules/payments/infrastructure/payphone-payment.processor.ts:80` | Montos Payphone menores a USD 10 se interpretan con una unidad incorrecta |
| EXP-004 | Alta | Seguridad | Backend | `src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:360` | Una sesión admin pendiente de 2FA puede operar fuera de `/admin` |
| EXP-005 | Alta | Integridad | Backend | `src/modules/orders/checkout-draft.service.ts:454` | Reemplazar una orden no revierte contadores de cupón/promoción |
| EXP-006 | Alta | Contrato | Móvil | `lib/features/orders/data/datasources/order_remote_data_source.dart:58` | La app cancela órdenes con POST, pero backend y contrato exigen PATCH |
| EXP-007 | Alta | Operación | Backend | `Dockerfile:7` | Docker y despliegue manual usan npm sin lockfile de npm |
| EXP-008 | Alta | Operación | Móvil | `android/app/build.gradle.kts:34` | El build Android release usa la firma debug |
| EXP-009 | Alta | Integridad | Backend | `src/modules/payments/infrastructure/transfer-management.processor.ts:388` | Comprobantes rechazados después de subirlos quedan huérfanos en Cloudinary |
| EXP-010 | Media | Integridad | Backend | `src/modules/orders/order-checkout.service.ts:399` | El primer envío gratis puede concederse a varias órdenes pendientes |
| EXP-011 | Media | Corrección | Backend | `src/modules/cart/cart.service.ts:254` | Adiciones concurrentes al carrito pierden cantidades |
| EXP-012 | Media | Seguridad | Backend | `src/modules/payments/paypal.routes.ts:6` | Callbacks PayPal públicos y mutantes se exponen mediante GET |
| EXP-013 | Media | Seguridad | Backend | `src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:235` | `/auth/login/request` filtra existencia por tiempo de respuesta |
| EXP-014 | Media | Seguridad | Backend | `src/modules/auth/infrastructure/sequelize-auth-registration.adapter.ts:117` | `/auth/activate` distingue cuentas pendientes |
| EXP-015 | Media | Corrección | Backend | `src/services/abandoned-cart.service.ts:85` | PM2 puede duplicar correos de carrito abandonado |
| EXP-016 | Media | Corrección | Backend | `src/services/deals-campaign.scheduler.ts:117` | PM2 puede duplicar campañas masivas |
| EXP-017 | Media | Operación | Backend | `src/services/notification-queue.service.ts:51` | La cola de notificaciones se pierde y diverge entre workers |
| EXP-018 | Media | Rendimiento | Backend | `src/modules/orders/order-query.service.ts:143` | El historial de órdenes ejecuta un patrón N+1 |
| EXP-019 | Media | Integridad | Backend | `src/services/paypal.service.ts:158` | La idempotencia de creación PayPal cambia en cada intento |
| EXP-020 | Baja | Integridad | Backend | `src/services/attachment.service.ts:76` | Adjuntos locales pueden dejar archivos o filas huérfanas |

## 3. Detalle por hallazgo

### EXP-001 — Un PIN incorrecto autentica al usuario

- **Qué está mal** — La rama de PIN inválido registra el fallo pero no detiene la ejecución, que termina creando una sesión activa.
- **Dónde** — `expastore-backend/src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:318`:
  ```ts
  const isPINValid = await comparePIN(pin, loginAttempt.pin);
  if (!isPINValid) {
    await loginAttempt.update({ attempts: loginAttempt.attempts + 1 });
    await this.registerFailedLoginAttempt(user);
  }
  await this.invalidatePendingLoginPins(user.id, user.email);
  await loginAttempt.update({ successful: true, ... });
  ```
  La misma función genera JWT y crea `AuthSession` activa en `:354-382`.
- **Cómo falla** — Se solicita un PIN para un email activo y, antes de que expire, se envía cualquier PIN distinto: aumenta el contador de fallos, pero la llamada continúa y devuelve credenciales válidas.
- **Impacto** — Toma de cualquier cuenta cuyo email se conozca, incluida una cuenta administrativa antes del desafío adicional; exposición de datos, pedidos y acciones autenticadas.
- **Arreglo sugerido** — Tras persistir el intento fallido, lanzar un error de negocio y retornar inmediatamente; agregar una prueba de regresión que afirme que no se invalida como exitoso ni se crea sesión.
- **Confianza** — **confirmado**.

### EXP-002 — El scope del cupón solo se usa como condición de presencia

- **Qué está mal** — Para cupones de producto o categoría se exige una coincidencia, pero el porcentaje se aplica al subtotal de todas las líneas.
- **Dónde** — `expastore-backend/src/modules/orders/order-checkout.service.ts:675-707`:
  ```ts
  const hasMatchingProduct = productSnapshots.some((snap) => snap.productId === coupon.productId);
  ...
  discountAmount = subtotal * (coupon.value / 100);
  ```
- **Cómo falla** — Cupón de 50 % para A; carrito A=USD 10 y B=USD 990: la presencia de A habilita un descuento de USD 500 en vez de USD 5.
- **Impacto** — Pérdida directa de dinero y margen; el límite máximo solo reduce el daño, no corrige la base elegible.
- **Arreglo sugerido** — Calcular un subtotal elegible por líneas y aplicar allí porcentaje/fijo; cubrir carritos mixtos y variantes con pruebas.
- **Confianza** — **confirmado**.

### EXP-003 — Payphone mezcla centavos y dólares para montos bajos

- **Qué está mal** — La normalización asume que todo valor menor a 1000 está expresado en dólares, aunque el proveedor y la creación usan centavos enteros.
- **Dónde** — `expastore-backend/src/modules/payments/infrastructure/payphone-payment.processor.ts:80-92`:
  ```ts
  return numeric >= 1000 ? Math.round(numeric) : Math.round(numeric * 100);
  ...
  return Math.abs(providerCents - expectedCents) <= 1;
  ```
- **Cómo falla** — Una orden de USD 5,75 produce `amount=575`; se transforma en 57 500 centavos y el pago aprobado se rechaza por monto incompatible.
- **Impacto** — Cliente cobrado con orden no marcada como pagada, conciliación manual y riesgo de cancelación/reversa incorrecta.
- **Arreglo sugerido** — Definir una única unidad contractual (centavos) y eliminar la heurística; comparar enteros exactos.
- **Confianza** — **confirmado**.

### EXP-004 — El desafío 2FA pendiente no bloquea todas las operaciones admin

- **Qué está mal** — El login crea una sesión `ACTIVE` antes del desafío 2FA y el middleware general no rechaza sesiones pendientes.
- **Dónde** — `expastore-backend/src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:360-391`:
  ```ts
  const token = generateJWT(...);
  await AuthSession.create({ ..., status: SessionStatus.ACTIVE });
  ...
  twoFactorChallenge = await this.issueAdminTwoFactorChallenge(user, session);
  ```
  `src/modules/users/user.routes.ts:17-39` solo aplica `authenticate` y expone perfil, dispositivos y revocación de sesiones.
- **Cómo falla** — Quien supera el primer PIN de un admin, sin completar 2FA, usa la cookie/token emitida contra `/users/security/*`, perfil u otras rutas autenticadas no montadas bajo `/admin`.
- **Impacto** — Bypass parcial del segundo factor; manipulación de dispositivos y sesiones. Borrar la cuenta exige además el PIN persistente, por lo que ese subcaso está mitigado.
- **Arreglo sugerido** — Representar la sesión como pendiente/no autorizada y bloquearla globalmente salvo en endpoints explícitos de completar/cancelar 2FA.
- **Confianza** — **confirmado**.

### EXP-005 — El reemplazo de draft no revierte contadores agregados

- **Qué está mal** — El flujo destruye `CouponUsage` y `PromotionUsage`, pero no decrementa los contadores incrementados al crear la orden.
- **Dónde** — `expastore-backend/src/modules/orders/checkout-draft.service.ts:454-488`:
  ```ts
  await CouponUsage.destroy({ where: { orderId: order.id }, transaction });
  await PromotionUsage.destroy({ where: { orderId: order.id }, transaction });
  ```
  La creación incrementa los agregados en `order-creation.service.ts:501-556`; la cancelación normal sí los revierte en `order-cancellation.service.ts:44-124`.
- **Cómo falla** — Se confirma con cupón y luego se cambia la intención/método de pago: se reemplaza la orden, desaparece el uso, pero el contador queda consumido.
- **Impacto** — Cupones y promociones se agotan prematuramente y los reportes divergen de las filas de uso.
- **Arreglo sugerido** — Reutilizar dentro de la transacción el mismo caso de uso de reversión empleado por cancelación/fallo.
- **Confianza** — **confirmado**.

### EXP-006 — Cancelar una orden falla solo en móvil

- **Qué está mal** — El cliente Flutter usa `POST`; OpenAPI, backend y web usan `PATCH`.
- **Dónde** — `app_expastore/lib/features/orders/data/datasources/order_remote_data_source.dart:58-62`:
  ```dart
  await _client.post('/orders/$orderId/cancel');
  ```
  Backend: `expastore-backend/src/modules/orders/order.routes.ts:44-48`; contrato: `openapi/openapi.yaml:1296-1304`; web: `expastore-frontend/src/services/orderService.ts:290`.
- **Cómo falla** — Un usuario pulsa cancelar una orden cancelable desde la app: la petición no coincide con ninguna ruta y recibe 404.
- **Impacto** — Falla funcional del flujo principal de pedidos en móvil; el usuario debe acudir a web o soporte.
- **Arreglo sugerido** — Cambiar el data source móvil a `PATCH` y añadir prueba contractual contra el OpenAPI.
- **Confianza** — **confirmado**.

### EXP-007 — La imagen Docker no se puede construir desde el repositorio

- **Qué está mal** — El proyecto declara pnpm y solo versiona `pnpm-lock.yaml`, pero Docker y el workflow manual ejecutan `npm ci`.
- **Dónde** — `expastore-backend/Dockerfile:7-10,29-32`:
  ```dockerfile
  COPY package*.json ./
  RUN npm ci
  ```
  `expastore-backend/.github/workflows/manual-deploy.yml:36-48` también usa caché npm y `npm ci`; `package.json:6` declara `pnpm@11.4.0`.
- **Cómo falla** — Un checkout limpio ejecuta `docker build` o el despliegue manual: `npm ci` aborta porque no existe `package-lock.json`/`npm-shrinkwrap.json`.
- **Impacto** — Bloqueo de build y despliegue de emergencia; artefactos no reproducibles.
- **Arreglo sugerido** — Usar Corepack+pnpm con `--frozen-lockfile` en todas las etapas y en el workflow.
- **Confianza** — **confirmado**.

### EXP-008 — Android release se firma como desarrollo

- **Qué está mal** — El tipo `release` selecciona explícitamente `signingConfigs.debug`.
- **Dónde** — `app_expastore/android/app/build.gradle.kts:34-39`:
  ```kotlin
  release {
      signingConfig = signingConfigs.getByName("debug")
  }
  ```
- **Cómo falla** — El AAB/APK de producción se genera con identidad de desarrollo; Play rechaza publicación/actualización o se distribuye un artefacto firmado inadecuadamente.
- **Impacto** — Bloqueo del release y riesgo de cadena de suministro si el artefacto se distribuye fuera de Play.
- **Arreglo sugerido** — Configurar firma release por secretos externos y hacer fallar el build productivo si no existe.
- **Confianza** — **confirmado**.

### EXP-009 — Upload previo a validación deja assets huérfanos

- **Qué está mal** — El comprobante se sube a Cloudinary antes de adquirir el lock y validar estado/expiración/intentos; no hay compensación si lo posterior falla.
- **Dónde** — `expastore-backend/src/modules/payments/infrastructure/transfer-management.processor.ts:388-399`:
  ```ts
  const uploaded = await cloudinaryService.uploadImage(...);
  return transferValidationService.submitReceipt({ ..., receiptUrl: uploaded.secure_url });
  ```
  Las validaciones que pueden rechazar están en `transfer-validation.service.ts:174-205`.
- **Cómo falla** — Dos submits concurrentes suben ambos archivos; el primero deja la transferencia `SUBMITTED`, el segundo toma el lock y es rechazado, pero su asset permanece sin referencia.
- **Impacto** — Coste y fuga de almacenamiento; retención innecesaria de comprobantes potencialmente sensibles.
- **Arreglo sugerido** — Validar/claim antes de subir o destruir el asset en un bloque compensatorio cuando falle la operación transaccional.
- **Confianza** — **confirmado**.

### EXP-010 — El beneficio de primer envío no se reclama de forma exclusiva

- **Qué está mal** — Solo cuenta órdenes pagadas y devuelve `paidCount === 0`; no reserva el beneficio para una orden pendiente.
- **Dónde** — `expastore-backend/src/modules/orders/order-checkout.service.ts:399-413`:
  ```ts
  const paidCount = await orderModel.count({
    where: { userId, paymentStatus: 'paid' }, transaction,
  });
  return paidCount === 0;
  ```
- **Cómo falla** — Un usuario nuevo crea dos órdenes con intenciones distintas antes de pagar; ambas reciben envío gratis y luego ambas pueden pagarse.
- **Impacto** — Pérdida repetible de ingresos de envío.
- **Arreglo sugerido** — Persistir un claim único por usuario/promoción o incluir órdenes pendientes elegibles bajo lock/constraint.
- **Confianza** — **confirmado**.

### EXP-011 — Lost update en carrito

- **Qué está mal** — La transacción lee, suma en memoria y escribe una cantidad absoluta sin bloquear la fila ni usar incremento atómico.
- **Dónde** — `expastore-backend/src/modules/cart/cart.service.ts:254-279`:
  ```ts
  const nextQuantity = existingItem.quantity + input.quantity;
  await existingItem.update({ quantity: nextQuantity }, { transaction });
  ```
- **Cómo falla** — Cantidad 1; dos peticiones agregan una unidad simultáneamente; ambas escriben 2 en lugar de 3.
- **Impacto** — El pedido puede contener menos unidades de las elegidas y el usuario ve un carrito inconsistente.
- **Arreglo sugerido** — Bloquear la fila (`FOR UPDATE`) o hacer incremento condicional atómico con validación de stock serializada.
- **Confianza** — **confirmado**.

### EXP-012 — Callbacks PayPal cambian estado mediante GET público

- **Qué está mal** — `return-status` captura/finaliza y `cancel-order` cancela usando un token en query, sin sesión, firma propia ni `state`.
- **Dónde** — `expastore-backend/src/modules/payments/paypal.routes.ts:4-8`:
  ```ts
  router.get('/return-status', paypalController.returnStatus);
  router.get('/cancel-order', paypalController.cancelOrderReturn);
  ```
  Las mutaciones ocurren en `paypal-payment.processor.ts:399-482`.
- **Cómo falla** — Un scanner, prefetcher o tercero que obtenga la URL con token puede disparar captura o cancelación por simple navegación.
- **Impacto** — Cambios de estado sin intención explícita; el token válido limita la explotación y PayPal aún valida identidad/estado/monto.
- **Arreglo sugerido** — Separar lectura de retorno y mutación; usar POST autenticado o un nonce `state` de un solo uso vinculado a sesión/orden.
- **Confianza** — **confirmado** (condicionado a posesión del token callback).

### EXP-013 — Canal temporal de enumeración en login

- **Qué está mal** — Un email inexistente retorna tras una consulta; uno válido ejecuta invalidación, bcrypt, INSERT, actividad de dispositivo y espera SMTP.
- **Dónde** — `expastore-backend/src/modules/auth/infrastructure/sequelize-auth-login.adapter.ts:235-280`:
  ```ts
  if (!user || !user.isActive || user.status === UserStatus.SUSPENDED) return genericResponse;
  ...
  const hashedPin = await hashPIN(pin);
  await LoginAttempt.create(...);
  await emailService.sendLoginPIN(email, pin);
  ```
- **Cómo falla** — Mediciones repetidas distinguen cuentas existentes por una diferencia sustancial de latencia.
- **Impacto** — Inventario de usuarios para phishing/ataques dirigidos. CAPTCHA y rate limiting reducen escala, pero no cierran el canal.
- **Arreglo sugerido** — Igualar trabajo observable, desacoplar el envío en una cola y añadir jitter/padding medido.
- **Confianza** — **plausible**.

### EXP-014 — Activación revela el estado de alta

- **Qué está mal** — Cuenta ausente/activa y cuenta pendiente con PIN incorrecto/expirado reciben mensajes distintos.
- **Dónde** — `expastore-backend/src/modules/auth/infrastructure/sequelize-auth-registration.adapter.ts:117-136` usa `ACTIVATION_GENERIC_ERROR_MESSAGE` en la primera rama y `AUTH_PIN_RETRY_MESSAGE` en la segunda; `tests/auth-http-characterization.test.ts:201-208` conserva esa distinción.
- **Cómo falla** — Con email y PIN arbitrario se identifica si una cuenta está pendiente de activación.
- **Impacto** — Exposición del ciclo de alta y mejor selección de objetivos; rate limit por IP reduce volumen.
- **Arreglo sugerido** — Unificar respuesta externa, código y tiempos para todos los estados; conservar detalle solo en auditoría interna.
- **Confianza** — **confirmado**.

### EXP-015 — Correos duplicados de carrito abandonado

- **Qué está mal** — Cada worker selecciona `notifiedAt: null`, envía y marca después; el guard del scheduler vive solo en memoria.
- **Dónde** — `expastore-backend/src/services/abandoned-cart.service.ts:85-112`; `src/services/abandoned-cart.scheduler.ts:14-23`; `ecosystem.config.js:22-27` configura cluster.
  ```ts
  const abandonedSessions = await CheckoutSession.findAll({ where: { notifiedAt: null, ... } });
  await emailService...;
  await session.update({ notifiedAt: new Date() });
  ```
- **Cómo falla** — Dos workers leen la misma sesión antes de que alguno la marque y ambos envían.
- **Impacto** — Spam, coste y daño reputacional.
- **Arreglo sugerido** — Claim atómico previo al side effect o lock distribuido con estado reintentable.
- **Confianza** — **confirmado** para la configuración PM2 incluida.

### EXP-016 — Campañas duplicadas entre workers

- **Qué está mal** — `isRunning` es local y el flag compartido se persiste después de enviar a toda la audiencia.
- **Dónde** — `expastore-backend/src/services/deals-campaign.scheduler.ts:117-164`; PM2: `ecosystem.config.js:22-27`.
- **Cómo falla** — Dos workers arrancan o cruzan el umbral simultáneamente, ambos leen el flag falso y ambos difunden la campaña.
- **Impacto** — Duplicación masiva de notificaciones y métricas corruptas.
- **Arreglo sugerido** — Adquirir un lease/claim distribuido antes de encolar, con clave de campaña y transición atómica.
- **Confianza** — **confirmado** para PM2; el número real de réplicas Railway no se verificó.

### EXP-017 — Cola de notificaciones no durable

- **Qué está mal** — Cola, batches y estado de procesamiento son estructuras en memoria de cada proceso.
- **Dónde** — `expastore-backend/src/services/notification-queue.service.ts:51-55`:
  ```ts
  private queue: NotificationJob[] = [];
  private batches = new Map<string, NotificationBatch>();
  private processing = false;
  ```
- **Cómo falla** — Se crea un batch en worker A y se consulta en B: aparece inexistente; un reinicio pierde trabajos ya aceptados.
- **Impacto** — Notificaciones omitidas y observabilidad falsa del batch.
- **Arreglo sugerido** — Llevar trabajos/estado a Redis o PostgreSQL con consumidores coordinados y recuperación.
- **Confianza** — **confirmado**.

### EXP-018 — N+1 al listar pedidos

- **Qué está mal** — Después de obtener una página, se consulta acceso digital por cada orden; cada consulta vuelve a cargar orden/items y detalles digitales.
- **Dónde** — `expastore-backend/src/modules/orders/order-query.service.ts:143-153` llama por orden a `listOrderAccess`; `src/modules/products/digital-delivery.service.ts:282-307` realiza las consultas adicionales. El controlador permite hasta 50 en `order.controller.ts:336-348`.
- **Cómo falla** — Una página de 50 órdenes puede generar aproximadamente 101 consultas, aumentando latencia y presión sobre el pool.
- **Impacto** — Degradación del historial de pedidos bajo carga.
- **Arreglo sugerido** — Resolver acceso digital en lote por IDs o incluir asociaciones/proyección en la consulta paginada.
- **Confianza** — **confirmado**.

### EXP-019 — Clave PayPal inestable frente a reintentos

- **Qué está mal** — Cada llamada genera un `PayPal-Request-Id` nuevo con la hora y persiste el ID remoto después del efecto de red.
- **Dónde** — `expastore-backend/src/services/paypal.service.ts:158-168`:
  ```ts
  'PayPal-Request-Id': `order-${Date.now()}`
  ```
  La creación y persistencia separadas están en `service-order-paypal-capture.ts:248-289`.
- **Cómo falla** — PayPal crea la orden, pero se pierde la respuesta o falla la persistencia; el reintento usa otra clave y crea otra orden remota.
- **Impacto** — Órdenes PayPal huérfanas, conciliación ambigua y enlaces distintos; no demuestra por sí solo doble cobro.
- **Arreglo sugerido** — Derivar la clave estable del ID de orden/intento local y persistir un estado de operación antes de llamar al proveedor.
- **Confianza** — **confirmado**.

### EXP-020 — Archivo y fila de adjunto no se compensan

- **Qué está mal** — En creación se escribe antes del INSERT; en borrado se elimina el archivo antes de destruir la fila y se ignora el fallo de `unlink`.
- **Dónde** — `expastore-backend/src/services/attachment.service.ts:76-90,122-139`:
  ```ts
  writeFileSync(filePath, file.buffer);
  return TicketAttachment.create(...);
  ...
  unlinkSync(attachment.filePath);
  await attachment.destroy();
  ```
- **Cómo falla** — Falla el INSERT: archivo huérfano; falla DELETE tras unlink: fila rota; falla unlink y se destruye la fila: archivo sin referencia.
- **Impacto** — Fuga de disco y descargas 404 en tickets.
- **Arreglo sugerido** — Usar staging temporal y compensación explícita; registrar y reintentar reconciliación de archivos.
- **Confianza** — **confirmado**.

## 4. Deriva de contrato

| Operación | Contrato dice | Backend hace | Cliente espera | Resultado |
|---|---|---|---|---|
| Cancelar orden | `PATCH /orders/{id}/cancel` (`openapi.yaml:1296-1304`) | Registra PATCH (`order.routes.ts:44-48`) | Web usa PATCH; móvil usa POST (`order_remote_data_source.dart:58-62`) | Rotura funcional móvil, EXP-006 |
| CSRF con bearer | La introducción afirma que bearer es solo lectura (`openapi.yaml:20-22`) | Exime mutaciones Bearer-only sin cookie (`csrf.middleware.ts:174-197`) | Las operaciones mutantes declaran bearer, p. ej. cancelación | Contradicción interna que induce integraciones erróneas |
| Administración de promociones | `GET /promotions` solo declara cookie/bearer, sin rol ni 403 (`openapi.yaml:2554-2562`) | Exige `requirePrivilegedAdmin` (`promotion.routes.ts:49-56`) | Un SDK/cliente guiado por spec desconoce el requisito | 403 no documentado; se repite en CRUD/toggle/duplicate |
| Actualizar cantidad de carrito | PATCH (`openapi.yaml:3757` y siguientes) | PATCH (`cart.routes.ts:23` y siguientes) | Móvil usa PATCH (`cart_remote_data_source.dart:59-66`) | Alineado |
| Marcar todas las notificaciones leídas | No se detectó divergencia material | PUT (`notification.routes.ts:45-49`) | Móvil usa PUT (`notification_data.dart:115`) | Alineado |

El comparador automático versionado (`pnpm run inventory:openapi`) no pudo ejecutarse: la instalación local no resolvió `typescript` desde `node_modules` y el runtime disponible era Node 24, mientras el repositorio declara Node >=22.12 y CI usa 22.13. No se instalaron ni repararon dependencias para mantener la auditoría en modo no invasivo. AsyncAPI se revisó puntualmente sin encontrar una divergencia suficientemente sustentada para elevarla.

## 5. Observaciones de arquitectura y operación

- **Dinero aún usa `number`/DECIMAL en gran parte del backend.** Existen helpers (`src/utils/money.ts:1-18`) y redondeos dispersos. No se elevó como defecto sistémico sin escenario adicional, pero contradice la decisión de centavos enteros y hace más probable repetir EXP-003.
- **Tolerancia de un centavo.** Payphone acepta `<= 1` centavo (`payphone-payment.processor.ts:89-92`) y PayPal acepta diferencia `<= 0.01` (`service-order-paypal-capture.ts:153-160`). Se verificó que es comportamiento real; no se incluyó en la tabla principal porque el impacto unitario es bajo y podría ser una política deliberada no documentada. Debe decidirse explícitamente.
- **Migración fiscal condicionada.** `src/database/migrations/20260318000008-add-order-fiscal-breakdown.js:97-119` reconstruye todas las líneas históricas con `/1.15` y `tax_rate=0.15`. Es una sospecha: solo corrompe datos si existían órdenes de otra tasa/exentas, algo no demostrable sin datos reales.
- **Observabilidad móvil insuficiente.** En producción `lib/core/logging/app_logger.dart:48-65` usa `SilentLogger`, que descarta error y stack; no se encontró Crashlytics/Sentry ni handler global. Un fallo real de checkout/deep link queda sin rastro diagnóstico.
- **Sin gate móvil automatizado.** `app_expastore/.github` no contiene workflows, no existe `integration_test/` y `ios/RunnerTests/RunnerTests.swift:5-10` es una plantilla sin aserciones. Es riesgo de calidad, no defecto funcional confirmado.
- **Migración arquitectónica web incompleta.** FSD y legacy conviven de forma intencional; no se reportó como defecto. La mayor concentración sigue en `src/pages`, `src/components` y `src/services`.
- **Código peligroso pero no alcanzable.** Las carreras en `inventory-reservation.service.ts:211-317,505-515` fueron refutadas como hallazgo actual: no se encontraron callers y el checkout productivo usa locks y `stockDeductedAt` en `order-inventory.service.ts:74-232`.

## 6. Cobertura y límites

### Cobertura realizada

| Área | Backend | Web | Móvil |
|---|---|---|---|
| Stack, entradas, módulos y estado | Revisado | Revisado | Revisado |
| Alta/login/PIN/2FA/sesión | Profundo | Consumo y guards | Consumo, storage y refresh |
| Carrito | Servicio, modelos y migraciones | Flujo/estado | Data source, DTO y UI |
| Checkout y creación de orden | Profundo, incluida idempotencia | Handlers y persistencia | Controller/data source |
| Payphone/PayPal | Creación, retorno, webhook y conciliación | Callbacks/bridge | Retornos/deep links |
| Transferencia/comprobante | Rutas, upload, validación y estado | Submit | Picker/submit |
| Contratos | OpenAPI/AsyncAPI y rutas | Llamadas API | Llamadas API |
| Infraestructura | Docker, Railway, PM2, workflows y env examples | Vercel/workflows/env example | Android/iOS/deep links/config |
| Pruebas existentes | Inventario y lectura focalizada | E2E focalizado | Unit/widget focalizado |

### Elementos expresamente limitados o fuera

- No se ejecutaron peticiones, correos, pagos, migraciones, builds, suites ni acciones contra producción.
- No se inspeccionaron variables desplegadas, secretos reales, bases de datos, Redis, Cloudinary, PayPal/Payphone, logs ni número real de réplicas Railway.
- No se ejecutó el inventario OpenAPI por la instalación local incompleta descrita arriba.
- Los módulos periféricos CMS, agent-platform, reviews y warranties recibieron inventario y búsquedas dirigidas, pero no una revisión línea por línea equivalente a auth/checkout/pagos.
- El análisis de dependencias fue estático sobre manifests/locks; no se consultó una base CVE en red.
- No se demostró explotación dinámica. Los escenarios confirmados se derivan de caminos de código alcanzables y fueron sometidos a una lectura adversaria independiente.
- Había cambios locales previos y se auditó el árbol tal como estaba. Backend: `order-confirm-checkout-idempotent.use-case.ts`, procesadores/validación de transferencias, `idempotency.service.ts` y dos tests nuevos; frontend: GatewayBridge y diccionarios i18n; móvil: checkout e i18n. No se modificó ninguno.

### Hallazgos descartados en la refutación

- URLs de pago arbitrarias en móvil: el cliente no valida localmente, pero el backend solo devuelve HTTPS del dominio Payphone y existen pruebas contra HTTP/lookalikes (`payphone.service.ts:278-302`; `tests/payphone-redirect-payment.test.ts:143-162`). Queda como defensa en profundidad.
- Carreras de `StockReservation`: implementación vulnerable si se cableara, pero sin callers actuales; el flujo real de inventario usa locks y marcadores idempotentes.
- “Acceso passwordless”, backend productivo apagado, pagos/push pendientes y firma de commits se trataron como decisiones conocidas, no defectos.

---

Este informe es una fotografía del árbol de trabajo del 2026-08-12. No sustituye verificación en staging ni evidencia del entorno desplegado.
