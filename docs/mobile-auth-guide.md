# Autenticación para clientes móviles

Guía derivada del código real (`src/modules/auth/`, `src/middlewares/auth.middleware.ts`,
`src/middlewares/csrf.middleware.ts`). Complementa `expastore-backend/openapi/openapi.yaml`:
acá va el flujo y las decisiones; los payloads exactos están en el contrato.

Todo lo que dice "no existe" o "no funciona hoy" está verificado con pruebas, no supuesto.

## Los dos transportes

| | Web | Móvil nativo |
| --- | --- | --- |
| Credencial de acceso | Cookie httpOnly `token` | `Authorization: Bearer <token>` |
| Refresh | Cookie httpOnly `refreshToken` | `refreshToken` en el body |
| Protección CSRF | Requerida (cookie + header `X-CSRF-Token`) | No aplica… pero ver la limitación de abajo |
| Cómo pide los tokens | Nada especial | Header `X-Client-Type: mobile` |

El backend acepta ambos en la misma ruta: `authenticate` lee primero `req.cookies.token` y
si no está, cae al header `Authorization: Bearer`.

## Flujo completo

### 1. Registro y activación

`POST /auth/register` → `POST /auth/activate` (email + PIN). La activación ya emite sesión.
**Nota**: `/auth/activate` todavía **no** soporta `X-Client-Type: mobile` — deja los tokens
solo en cookies. Un cliente móvil que registre usuarios debe activar y luego hacer
`login/request` + `login/verify` para obtener tokens propios.

### 2. Login

1. `POST /auth/login/request` con `{ email }` → envía el PIN por email.
2. `POST /auth/login/verify` con `{ email, pin }` **y el header `X-Client-Type: mobile`**.

Con ese header, la respuesta incluye en `data`, además de lo habitual:

```json
{ "token": "<access token>", "refreshToken": "<refresh token>" }
```

Sin el header, esos dos campos **no vienen** (el cliente web se queda solo con las cookies,
para no ampliar la superficie de robo por XSS). Guardá ambos en almacenamiento seguro del
dispositivo (Keychain / Keystore), nunca en almacenamiento plano.

Opcional: enviar `X-Device-Id` con un identificador estable del dispositivo. El backend lo
usa para el registro de dispositivos conocidos y la detección de riesgo.

### 3. 2FA (solo cuentas admin)

Si `data.requiresTwoFactor` es `true`, la sesión ya está creada y los tokens ya son válidos,
pero falta el segundo factor. `data.twoFactor` trae `{ method: 'email', expiresAt, emailHint }`.

- `POST /auth/2fa/verify` con `{ code }` → completa el desafío.
- `POST /auth/2fa/resend` → reenvía el código.

Ambas rutas son **mutaciones**, así que hoy están sujetas a la limitación de CSRF descrita
más abajo.

### 4. Consumir rutas protegidas

`Authorization: Bearer <access token>` en cada request. El backend actualiza
`lastActivityAt` de la sesión en cada llamada autenticada por Bearer.

### 5. Renovar

`POST /auth/refresh` con `X-Client-Type: mobile` y `{ "refreshToken": "<el guardado>" }` en
el body. La respuesta trae el par rotado (`token`, `refreshToken`) en `data`. Reemplazá
**ambos**: el refresh token es rotatorio y el anterior queda inválido de inmediato.

Errores a manejar:

- `401` con `code: REFRESH_TOKEN_REQUIRED` → no mandaste refresh token.
- `401 Refresh token inválido` → ya fue usado (replay) o la sesión fue revocada → hay que
  volver a hacer login.
- `401 Refresh token expirado` → login de nuevo.
- `409` con `code: REFRESH_RACE_LOST` → dos refresh concurrentes; **no cierres la sesión**,
  reintentá una vez con el token que dejó el ganador.

### 6. Cerrar sesión

`POST /auth/logout`. Acepta el token por cookie o por `Authorization: Bearer`, así que el
cliente móvil puede cerrar sesión con su Bearer. Borrá los tokens locales igual, sin esperar
la respuesta.

## CSRF y Bearer: por qué un cliente nativo no necesita cookie jar

**Cubierto por `tests/csrf-bearer-mutation-characterization.test.ts` (13 casos).**

`app.use(csrfProtection)` es global, pero exceptúa las peticiones autenticadas **solo** por
`Authorization: Bearer` (es decir, sin cookie de sesión). Con eso, un cliente nativo puede
leer **y mutar** usando únicamente su token, sin `Origin` ni cookies.

El fundamento: CSRF protege contra credenciales *ambientales* — la cookie que el navegador
adjunta por su cuenta. Un origen atacante **no puede** setear el header `Authorization` en
una petición cross-site: fuerza preflight CORS, que este backend solo concede a sus propios
orígenes.

La excepción es deliberadamente estrecha, y estas son las reglas exactas que los tests
mantienen:

| Situación | Resultado |
| --- | --- |
| `Bearer` sin cookie de sesión | Pasa (lectura y mutación) |
| `Bearer` **+** cookie de sesión | **Exige CSRF igual** |
| Solo cookie de sesión (web) | Exige CSRF (sin cambios) |
| Sin credenciales | Exige CSRF (sin cambios) |
| `Basic ...`, `bearer` minúscula, `Bearer` sin token | No exceptúan nada |

La segunda fila es la que sostiene la seguridad del cambio: si la petición trae la cookie, es
esa la credencial que `authenticate` va a usar (`cookieToken || bearerToken`), así que sigue
siendo ambiental. Sin esa condición, un atacante podría saltear CSRF adjuntando un Bearer
cualquiera a la sesión de la víctima.

Por eso `bearerAuth` figura en el contrato en las **452 operaciones protegidas**, tanto de
lectura como de mutación.

## Aislamiento de sesiones

- Una sesión es un registro `AuthSession`; el JWT lleva su `sessionId`.
- Un usuario puede tener varias sesiones simultáneas (web + móvil + otro dispositivo) sin
  interferencia: revocar una no toca las demás.
- `POST /users/security/sessions/revoke-others` cierra las demás y **nunca** la actual;
  identifica la actual por la cookie o, si no hay, por el Bearer.
- El admin puede revocar sesiones ajenas (`/admin/users/{userId}/sessions/...`) y suspender
  usuarios, lo que revoca todas sus sesiones activas (`meta.revokedCount` en la respuesta).
- Los dispositivos conocidos se listan y gestionan en `/users/security/*` (confiar, bloquear,
  renombrar, revocar las sesiones de un dispositivo).
