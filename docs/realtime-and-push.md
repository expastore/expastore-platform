# Tiempo real, push y navegación fuera del contrato HTTP

Complemento de `expastore-backend/openapi/openapi.yaml` (HTTP) y
`expastore-backend/openapi/asyncapi.yaml` (Socket.IO). Cubre lo que la Fase 6 del plan
`2026-08-05-openapi-complete-contract-plan.md` pide documentar y que no encaja en
ninguno de los dos contratos formales: los canales de push, la separación entre web y
móvil nativo, y la navegación que dispara cada uno.

Todo lo de aquí sale de leer el código real, no de un diseño propuesto. Donde algo **no
existe todavía**, se dice explícitamente en vez de documentar una intención.

## Los tres canales de entrega, y cuál sirve para móvil

Una notificación de ExpaStore se persiste siempre en la tabla `notifications` y luego se
intenta entregar por hasta tres canales independientes
(`NotificationInfrastructureDeliveryChannels`):

| Canal | Implementación | Sirve para web | Sirve para móvil nativo |
| --- | --- | --- | --- |
| Tiempo real | Socket.IO, evento `notification` | Sí | Sí (con token en el handshake) |
| Push | Web Push / VAPID | Sí | **No** |
| Email | `emailManagementService` | Sí | Sí (es email) |

Ningún canal es garantía de entrega: los tres son best-effort sobre un registro que ya
quedó persistido. La fuente de verdad para "qué notificaciones tengo" es siempre
`GET /api/v1/notifications`, no el socket ni el push.

### 1. Tiempo real (Socket.IO)

Contrato completo en `openapi/asyncapi.yaml`. Resumen: un único evento
servidor → cliente (`notification`), dos comandos cliente → servidor
(`subscribe:notifications` / `unsubscribe:notifications`), autenticación por JWT en el
handshake (payload `auth`, query `token`, o cookie `token`).

Un cliente móvil puede usar este canal tal cual: debe pasar el JWT en
`io(url, { auth: { token } })` porque no tiene cookie jar. Esto se apoya en el soporte
móvil de `/auth/login/verify` y `/auth/refresh` (ver `X-Client-Type: mobile` en el
contrato HTTP), que es lo que le permite tener un token propio que guardar.

### 2. Web Push (VAPID) — solo navegador

Endpoints en el contrato HTTP, bajo `/api/v1/notifications/push/*`:

- `GET /push/key` — clave pública VAPID.
- `POST /push/subscribe` — registra una `PushSubscription` del navegador
  (`{ endpoint, keys: { p256dh, auth } }`).
- `DELETE /push/unsubscribe` — baja por `endpoint`.
- `GET /push/subscriptions` — suscripciones activas del usuario.

Payload que emite el backend (`webPushService.sendToUser`), con TTL de 24 h:

```json
{
  "title": "...",
  "body": "...",
  "icon": "/favicon-black.svg",
  "badge": "/favicon-black.svg",
  "url": "<actionUrl de la notificación, o '/'>",
  "tag": "<tipo de notificación>",
  "data": { "notificationId": "..." }
}
```

Si el proveedor responde 404 o 410, el backend marca esa suscripción como inactiva
(`isActive: false`) — es la limpieza normal de endpoints expirados, no un error.

**Por qué no sirve para móvil nativo**: este canal depende de un `endpoint` emitido por
el push service del navegador (FCM Web, Mozilla autopush, WNS…) y de las claves
`p256dh`/`auth` que genera el Service Worker vía `PushManager.subscribe()`. Una app iOS
o Android nativa no tiene ninguna de las dos cosas.

### 3. Push móvil nativo — no implementado

Hoy **no existe** integración con FCM ni con APNs: no hay credenciales de servidor, ni
tabla de device tokens, ni endpoint para registrarlos. Un cliente móvil que quiera avisos
con la app cerrada necesitaría trabajo nuevo, no configuración:

1. Un endpoint de registro de device token (equivalente a `/push/subscribe`, pero
   guardando `{ platform: 'ios' | 'android', deviceToken }` en vez de
   `{ endpoint, p256dh, auth }`).
2. Credenciales de servidor: service account de FCM y/o clave `.p8` de APNs, con su
   manejo de secretos.
3. Un cuarto canal de entrega en `NotificationDeliveryChannels` que despache al
   proveedor correspondiente y desactive tokens rechazados, igual que hace hoy Web Push
   con los endpoints 404/410.

Mientras eso no exista, un cliente móvil solo recibe avisos **con la app abierta**, vía
Socket.IO, más el email como respaldo asíncrono.

## Navegación: qué abre cada notificación

No hay un esquema de deep links propio (`expastore://…`) ni Universal Links / App Links
configurados. La navegación se expresa siempre como **ruta relativa del frontend web**:

- En el registro persistido y en el evento Socket.IO: campo `actionUrl`
  (por ejemplo `/orders/123`, `/warranty/claims/456`). Puede ser `null`.
- En Web Push: el mismo valor viaja como `url`, con fallback a `/` cuando la
  notificación no tiene `actionUrl`.

Para una app nativa, esas rutas relativas son el contrato de navegación disponible: hay
que mapearlas a pantallas del cliente. Si en el futuro se agregan deep links reales, el
lugar natural es mantener `actionUrl` como ruta canónica y resolverla en el cliente, en
vez de emitir URLs absolutas distintas por plataforma.

## Callbacks de pago

Los gateways vuelven al **frontend web**, no a la app:

- PayPal: `return_url` por defecto `${FRONTEND_URL}/order-success`, `cancel_url`
  `${FRONTEND_URL}/checkout` (`src/services/paypal.service.ts`).
- Payphone: `returnUrl` / `cancelUrl` opcionales por transacción
  (`src/services/payphone.service.ts`).

Además hay webhooks servidor a servidor documentados en el contrato HTTP
(`/payments/payphone/*`, `/payments/paypal/webhook`, `/webhooks/brevo`) que no dependen
del cliente y son la vía confiable de confirmación.

Un cliente móvil que abra el pago en un navegador embebido tiene que interceptar esas
URLs de retorno para saber cuándo cerrarlo; no hay un callback nativo definido. La
confirmación real del pedido debe leerse del backend (`GET /api/v1/orders/{id}`), no
inferirse de haber vuelto a la URL de éxito.

## Estado de la Fase 6

Cubierto: inventario de eventos Socket.IO y su contrato AsyncAPI validado, separación
web/móvil de los canales de push, navegación y callbacks de pago.

Pendiente consciente: el push móvil nativo (FCM/APNs) y los deep links no se documentan
como si existieran porque **no existen**; arriba queda escrito qué haría falta para
agregarlos.
