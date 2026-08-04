# Auditoría del Módulo de Gestión de Usuarios — Panel Administrador

NOTA: esta es una fotografía histórica del 3 de agosto de 2026. Los dos bugs críticos documentados aquí (el guardrail de permisos que bloqueaba a cualquier admin delegado no-`super_admin`, y el guard de "último `super_admin`" sin transacción/lock) fueron corregidos el 2026-08-04 — ver [SECURITY_STATUS.md](../../SECURITY_STATUS.md) y commits `d2c2dc1`, `0d68474` (backend) y `4f6f19a` (frontend). El 2026-08-05 se cerró además el resto de hallazgos no críticos: notificación al usuario, `audit_logs` con `targetUserId` indexado y snapshot previo, indicador de "tu propia cuenta", y el self-service de cerrar sesión en otros dispositivos (ver SECURITY_STATUS.md para los commits). Quedaron explícitamente sin tocar, por decisión tomada en esa misma sesión: el reset de 2FA para un admin bloqueado (sección B.3) y las columnas legado `resetToken`/`resetTokenExpiresAt` (por el riesgo ya documentado de desfase de migraciones). No usar este documento como estado actual del código.

Auditoría realizada el 2026-08-03 sobre la administración de usuarios y roles (`/admin/users`), el sistema de permisos granulares (`admin-access.catalog.ts`), y el perfil propio del usuario (`/dashboard/profile`), con lectura completa de código en ambos repos, prueba real en navegador (sesión admin real, mismo patrón que las auditorías anteriores de este proyecto — checkout/pagos y product-wizard) y verificación directa contra la base de datos de desarrollo (`expastore_db`, tabla `users` y `audit_logs`). Diagnóstico únicamente — no se modificó ningún archivo de código.

Metodología: (1) mapeo de código mediante 4 sub-agentes de exploración en paralelo (backend: controller/use-cases/service de `admin-users`, sistema de roles y permisos granulares, módulo `users` de perfil propio/2FA/sesiones; frontend: pantallas admin y perfil propio), cada uno citando `archivo:línea`; (2) verificación cruzada en vivo de los hallazgos más importantes usando **Chrome real** (no el navegador embebido — evita el conflicto ya conocido con el entorno de desarrollo local de este proyecto); (3) ocho acciones administrativas reales sobre tres usuarios de prueba (`hjc.quezada@yavirac.edu.ec` "dos dos", `helton1quezada11@gmail.com` "John Jairo", y un usuario descartable creado y eliminado durante la propia auditoría); (4) interceptación de los payloads reales vía un hook sobre `XMLHttpRequest` inyectado en la página (axios usa XHR, no `fetch`) para contrastarlos contra el validador del backend; (5) verificación directa en PostgreSQL del estado final de `users` y de las entradas generadas en `audit_logs` para cada acción.

**Nota de higiene de datos:** todas las acciones de escritura se probaron sobre cuentas de prueba (`dos dos`, y un usuario descartable creado y eliminado en el acto: `auditoria.test.usuarios@example.com`). El único cambio persistente fue sobre `dos dos`, revertido al final (`role: user`, `isActive: true`) y confirmado por consulta directa a `users`. La cuenta `super_admin` real (Helton Quezada) no fue modificada — se intentó un `PUT` sobre ella deliberadamente para probar el guardrail de auto-gestión (ver Parte B.1), que fue rechazado por el backend (`400`) sin persistir ningún cambio.

---

## PARTE A — Mapeo completo

### A.1 Pantallas de administración de usuarios

| Pantalla | Ruta / Componente | Qué hace |
|---|---|---|
| Gestión de usuarios | `/admin/users` → `pages/admin/AdminUsers.tsx` | Listado único (sin tabs) con búsqueda, filtro por rol/estado, y acciones por fila. |
| Formulario de usuario | Modal `components/admin/UserFormModal.tsx`, usado tanto para **crear** como **editar** | 2 tabs: **General** (email, nombre, apellido, teléfono, tipo de usuario, perfil admin) y **Permisos** (grilla de 24 checkboxes por módulo). |
| Seguridad del usuario | Modal `components/admin/UserSecurityResponseModal.tsx`, abierto desde el ícono de escudo por fila | Sesiones activas (con revocar individual/todas), denylist de IPs, dispositivos (confiar/bloquear/renombrar/revocar), intentos de login recientes, incidentes de seguridad, y el botón Suspender/Reactivar. |
| Reporte de usuarios | `/admin/reports/users` → `AdminUsersReport.tsx` | Solo lectura — KPIs y filtros por fecha, sin acciones sobre usuarios individuales. |
| Perfil propio | `/dashboard/profile` → `MyProfilePage.tsx` | Autoservicio: nombre, apellido, teléfono. Email de solo lectura. |
| Seguridad propia | `/dashboard/security` → `AccountSecurityExperienceV2Page.tsx` | Autoservicio: dispositivos, sesiones, reporte de incidentes propios. |

No existe una pantalla separada de "creación manual" distinta del CRUD normal — el mismo `UserFormModal` sirve para ambos casos (`AdminUsers.tsx:449-456` abre el modal sin `user` para crear).

### A.2 Ocho acciones reales probadas en navegador (Chrome real, sesión `super_admin`)

1. **Promover un usuario a admin con permisos granulares** (`dos dos` → `role: admin`, `adminRole: sales`) — confirmado en vivo que el preset "Vendedor" marca exactamente `orders`, `payments`, `notifications` (coincide con `ADMIN_ROLE_PERMISSION_MAP.sales` en `admin-access.catalog.ts:41-48`). Al des-marcar/marcar un checkbox individual, el perfil cambia automáticamente a "Personalizado" (`UserFormModal.tsx:110-122`), confirmado en vivo.
2. **Revertir a usuario normal** — confirmado que `adminRole`/`adminPermissions` vuelven a `null`/`[]` limpiamente, sin arrastrar datos del estado admin anterior.
3. **Intentar editar la propia cuenta del admin logueado** (Helton Quezada, `super_admin` único del sistema) vía `PUT /admin/users/:userId` sin cambiar nada — **rechazado por el backend con `400`**, confirmado por interceptación de red y por la entrada en `audit_logs` (`action: UPDATE_USER, status: failure, description: "Error actualizando usuario 45eba6c2..."`, `2026-08-04T06:39:35Z`). El frontend **no** impide abrir el modal ni intentar el submit — el guardrail real vive solo en el backend (ver Parte B.1).
4. **Revocar una sesión individual** de `dos dos` desde "Revisar seguridad" → sesión desaparece de la lista, `Sesiones activas: 1 → 0`.
5. **Suspender usuario** (con el `window.confirm()` real del navegador, que Chrome-automation acepta igual que un clic humano) → `Estado: suspended`, sesiones revocadas como efecto colateral.
6. **Reactivar usuario** → `Estado: active`; un toast confirma que las sesiones previas siguen revocadas (reactivar no las restaura).
7. **Crear un usuario descartable** (`auditoria.test.usuarios@example.com`) y **eliminarlo** (con el `window.confirm()` real, texto: *"¿Estás seguro de eliminar a [usuario]? Esta acción no se puede deshacer si el usuario no tiene órdenes."*) → confirmado en BD: no es hard-delete, es anonimización (`email: deleted_<timestamp>_<uuid>@deleted.expastore.local`, `status: deleted`, `is_active: false`).
8. **Toggle activar/desactivar** sobre `dos dos` (distinto de suspender) → instantáneo, **sin** `window.confirm()` (a diferencia de suspender y eliminar, que sí lo tienen — `AdminUsers.tsx:292-298` no llama `confirm()`, mientras que `handleDeleteUser` en la línea 303 sí).

Todas las acciones quedaron registradas en `audit_logs` (verificado por consulta SQL directa, ver Parte B.5) y el estado final de `users` en BD coincide exactamente con lo esperado tras la limpieza.

### A.3 Roles y permisos — modelo híbrido, no un set fijo

No es un enum simple. Hay dos capas:

- **`role`** (`user.model.ts:136-140`): enum de BD fijo, solo `'user' | 'admin'`.
- **Perfiles + permisos granulares por módulo**, solo para `role='admin'`, definidos en `admin-access.catalog.ts` (backend) y su espejo `admin/adminAccess.catalog.ts` (frontend):
  - **24 módulos** granulares (`ADMIN_MODULES`, líneas 1-26): `dashboard, agents, orders, products, checkout, payments, deliveries, users, notifications, categories, content, discounts, popups, reviews, warranties, shipping, reports, calculator, brand, audit_logs, security, backups, settings, emails`.
  - **6 perfiles predefinidos** (`ADMIN_ROLE_PROFILES`): `super_admin` (todos los módulos), `delivery`, `sales`, `store_manager`, `support`, `custom` (permisos 100% manuales).
  - Confirmado en vivo (punto A.2.1): el módulo **`payments`** — el mismo que apareció como permiso relevante en la auditoría de Pagos — es un checkbox asignable/removible como cualquier otro, salvo cuando el perfil es `super_admin` (los checkboxes se deshabilitan, `UserFormModal.tsx:367`).
  - `admin_role` **no es un enum de base de datos** — es `STRING(40)` nullable (`user.model.ts:141-145`); el conjunto válido de valores solo se enforce en código de aplicación (`admin-validations.ts:44-53`), no hay constraint de BD que lo garantice.

Fail-closed confirmado por lectura de código: un admin legacy sin `adminRole`/`adminPermissions` no hereda acceso implícito — `getEffectiveAdminPermissions` (`admin-permissions.ts:89-115`) deniega todo y deja un log `[SECURITY] Admin legacy sin rol/permisos...`.

### A.4 Gestión de administradores — sí existe, pero reutiliza el CRUD de usuarios

**No hay una pantalla separada `/admin/admins`** ni un endpoint dedicado "promote"/"grant-admin" (búsqueda exhaustiva sin resultados). La promoción a admin/`super_admin` se hace con el mismo `UserFormModal` usado para usuarios normales, cambiando "Tipo de usuario" a "Administrador / Staff" — confirmado en vivo en el punto A.2.1.

Validación server-side (`admin-users.use-cases.ts:37-63`): crear o editar un usuario tocando `role`, `adminRole` o `adminPermissions` **exige que el actor ya sea `super_admin`** (`ensureCanCreateUser`/`ensureCanManageTargetUser`). No hay reautenticación específica de ese momento (tipo 2FA extra o el flujo `sensitive_change_authorizations` ya diseñado — no implementado — para bank-accounts) — basta con que la sesión del actor ya tenga el 2FA de admin verificado una vez, sin importar cuánto tiempo lleve activa esa sesión.

Dado que hoy hay un único `super_admin` en el sistema (confirmado en BD, ver tabla en Parte D), este es efectivamente el único flujo disponible para hacer crecer el equipo de administradores — y es el que resultó tener el bug crítico de la Parte D.

---

## PARTE B — Seguridad de la gestión de usuarios

### B.1 Auto-escalación y protección del último `super_admin`

**Protección de auto-gestión — confirmada en código y en vivo.** `ensureCanManageTargetUser` (`admin-users.use-cases.ts:43-63`) compara `actor.id === targetUser.id` **antes** de cualquier otra validación y lanza `Error` si coinciden — aplica a `updateUser`, `toggleUserStatus`, `deleteUser` y `setUserSuspension` (los 4 endpoints que pueden tocar rol/estado). Confirmado en vivo: el intento de `PUT` sobre la propia cuenta del `super_admin` logueado fue rechazado con `400` (punto A.2.3).

**Gap real (no cosmético) — el frontend no sabe cuál fila es "la mía".** Revisado exhaustivamente `AdminUsers.tsx`: no importa `useAuth`/`AuthContext`, no hay ninguna comparación `user.id === currentUser.id`. Un `super_admin` puede abrir sin ninguna advertencia el modal de edición o el de seguridad sobre su propia fila, e intentar suspenderse/eliminarse/degradarse — el único freno es el error `400` del backend tras el submit, sin ninguna señal preventiva en la UI (botón deshabilitado, badge "esta es tu cuenta", etc.).

**Guard contra "sistema sin ningún `super_admin`" — sí existe, implementado de forma duplicada 4 veces.** `countActiveSuperAdmins()` (`admin-users.service.ts:136-145`, cuenta `role='admin' AND admin_role='super_admin' AND is_active=true AND status='active'`) se invoca de forma independiente en:
- `updateUser` (líneas 309-318) — bloquea degradar rol/perfil del último `super_admin` activo.
- `toggleUserStatus` (líneas 352-357) — bloquea desactivarlo.
- `deleteUser` (líneas 381-386) — bloquea eliminarlo.
- `setUserSuspension` (líneas 714-719) — bloquea suspenderlo.

**Hallazgo de diseño (no explotable hoy, pero real):** ninguna de las 4 verificaciones está envuelta en una transacción con lock (`FOR UPDATE`) sobre las filas de `super_admin` — es un `count()` seguido, más tarde, de un `update()` independiente, sin atomicidad entre ambos. Con un único `super_admin` en el sistema hoy esto es inofensivo (cualquier intento de auto-gestión ya se bloquea antes por B.1). Pero el día que existan **exactamente 2** `super_admin` activos, dos requests concurrentes (uno degradando/desactivando a cada uno) podrían pasar ambos el `count() <= 1` (ambos ven `2` en el momento de leer) y dejar el sistema en `0` — mismo patrón de bug de condición de carrera que ya se identificó y se dejó pendiente de blindar con lock en el diseño de `sensitive_change_authorizations` para bank-accounts.

### B.2 Auto-desactivación / auto-eliminación

Cubierto por el mismo guardrail de B.1 (`actor.id === targetUser.id` se verifica antes que cualquier otra cosa en las 4 rutas). No hay ninguna vía adicional para que un admin se desactive/elimine a sí mismo desde este módulo — confirmado por la ausencia total de otra comparación `actorId === targetId` en todo el módulo (`admin-users.controller.ts`, `.service.ts`, `.use-cases.ts`, `admin-validations.ts`, `admin-permissions.ts`, `admin-access.catalog.ts`).

**Gap acotado (no es escalación de privilegio):** `revokeUserSession`, `revokeAllUserSessions`, `revokeSessionsByDevice`, `renameUserDevice`, `setUserDeviceTrust`, `setUserDeviceBlock` (`admin-users.use-cases.ts:95-122`) **no** llaman a `ensureCanManageTargetUser` — un admin podría invocar estos 6 endpoints usando su propio `userId` como `:userId` objetivo (p. ej. revocar sus propias sesiones vía la ruta de "gestión de otro usuario"). No compromete seguridad (solo afecta sus propias sesiones), pero es inconsistente con el resto del módulo, que sí protege el resto de acciones.

### B.3 Usuario que perdió acceso a su 2FA — no hay flujo de reset admin

El sistema no usa contraseñas (login passwordless por PIN de 6 dígitos vía email, `sequelize-auth-management.adapter.ts`). Hay **dos sistemas de "2FA" desconectados**:

- **Sistema A (real, en producción):** 2FA obligatorio solo para sesiones de admin (`requireAdminTwoFactor`, `twoFactor.middleware.ts:19-66`), activado automáticamente por `role==='admin'`, guardado en `AuthSession` (no en el `User`). Solo tiene `resend` (`POST /auth/2fa/resend`) — **no existe ningún endpoint para deshabilitarlo**, ni self-service ni admin-driven, para un admin que perdió acceso a su email.
- **Sistema B (código muerto):** `services/twoFactor.service.ts` implementa `setup/verify/disable/regeneratePin` completos, pero **`twoFactorService` no se importa en ningún controller ni ruta de todo el backend** (grep confirma 0 resultados). Los campos `User.twoFactorSecret/Enabled/Method/BackupCodes` solo se tocan (poniéndolos a `null`) dentro del soft-delete de cuenta (`admin-users.service.ts:406-411`) — es decir, **la única forma de "quitarle" el 2FA (sistema B) a un usuario hoy es eliminando su cuenta**, no hay reset selectivo.

**Conclusión: un admin no tiene ningún camino en el panel para ayudar a otro usuario bloqueado por 2FA**, salvo re-enviar el código (si el problema es solo "no me llegó el email", no "perdí el email").

### B.4 Datos sensibles expuestos

`USER_SENSITIVE_FIELDS` (`user.constants.ts:1-12`) es una **exclude-list**: `pin, activationPin*, resetToken*, twoFactorSecret, twoFactorBackupCodes, twoFactorPin*`. Verificado que se aplica consistentemente en los 5 puntos de salida admin (`getAllUsers`, `getUserById`, `createUser`/`updateUser` vía `sanitizeUserResponse`, `getUserSecurityOverview`) y en los de autoservicio (`getUserProfile`, `updateProfile`, `getSecurityOverview`). **No se encontró ningún endpoint que efectivamente devuelva `pin`, `twoFactorSecret` o `resetToken`** en la respuesta HTTP — cobertura consistente, confirmada por lectura línea por línea, no solo por la existencia de la constante.

Riesgo de **diseño**, no una fuga confirmada: es blacklist (no allowlist), y `sanitizeUserResponse` en `createUser`/`updateUser` (`admin-users.service.ts:814-817`) opera sobre la instancia Sequelize completa en memoria (post-`.update()`), no sobre una re-consulta con `attributes: {exclude:[...]}` — un campo sensible nuevo agregado al modelo a futuro sin actualizar esta constante se filtraría por defecto en esos dos endpoints específicos.

Adicionalmente, el modal "Revisar seguridad" expone en texto plano el `Session ID` completo de cada sesión activa (`UserSecurityResponseModal.tsx:222`, confirmado visualmente en el punto A.2.4) — no es un token de autenticación reutilizable por sí solo, pero es un identificador interno de sesión visible en pantalla.

### B.5 Auditoría de acciones administrativas — confirmado en BD, sin before/after

Las 8 acciones probadas en vivo (Parte A.2) generaron exactamente 8 filas correspondientes en `audit_logs` (consulta SQL directa, `WHERE module = 'users' ORDER BY created_at DESC`), con `action` (`ACTIVATE_USER`, `DEACTIVATE_USER`, `SUSPEND_USER`, `REACTIVATE_USER`, `REVOKE_SESSION`, `CREATE_USER`, `DELETE_USER`, `UPDATE_USER_PERMISSIONS`, y el intento fallido `UPDATE_USER` con `status: failure`), `userId`/`userName` del **actor**, y `metadata` (JSONB).

**Confirmado en BD — no se guarda snapshot antes/después.** El campo `metadata.changedFields` de las entradas `UPDATE_USER_PERMISSIONS` contiene exactamente el **payload enviado** por el formulario (incluye siempre `role`, `email`, `phone`, `lastName`, `adminRole`, `firstName`, `adminPermissions` — el estado *deseado*, no el estado *previo* del usuario ni un diff real). Ejemplo real capturado: la entrada de las 06:36:06 muestra `adminPermissions: ["orders","payments","notifications","users"]` (el momento en que promoví a `dos dos`), y la siguiente de las 06:37:22 solo muestra `adminPermissions: []` — para reconstruir "qué cambió" hay que comparar manualmente dos filas consecutivas, el sistema no lo hace por uno.

`targetUserId` **no es una columna indexada** de `audit_logs` (la tabla solo tiene `userId` = actor) — vive dentro del JSONB `metadata`, así que no hay forma de pedir "todo lo que le pasó al usuario X" con una query indexada; hay que escanear y filtrar por contenido JSON. Confirmado también que las operaciones de solo lectura (`getAllUsers`, `getUserById`, `getUserSecurityOverview`, `getUserStats`, `searchUsers`) no generan ninguna entrada de auditoría.

---

## PARTE C — Vista desde el usuario común

### C.1 Qué puede editar un usuario sobre su propio perfil

Confirmado en vivo en `/dashboard/profile`: **nombre, apellido, teléfono** — editables. **Email**: bloque de solo lectura explícito ("no editable desde esta pantalla... se administra desde la sección de autenticación"). No hay contraseña que cambiar (passwordless). No hay autogestión de 2FA visible para el usuario común (el 2FA solo aplica a sesiones de admin). Dirección se gestiona en una página aparte (`/dashboard/addresses`).

Backend (`sanitizeAndValidateProfileUpdate`, `user.validation.ts:79-167`): el DTO real solo acepta `firstName/lastName/phone/identificationType/identificationNumber` — un intento de enviar `role`/`isActive`/`adminRole` en el body de `PUT /users/profile` se ignora silenciosamente (el controller desestructura campos explícitos del `req.body`, no hay mass-assignment posible).

### C.2 ¿El usuario se entera si un admin cambia su cuenta?

**No, salvo por revocación de sesión (que sí ocurre en 2 de 4 acciones).**

| Acción admin | ¿Revoca sesión (logout forzado)? | ¿Notifica (email/in-app)? |
|---|---|---|
| Editar datos/rol (`updateUser`) | No | **No** — `admin-users.service.ts` no importa `notification.service` en absoluto |
| Activar/desactivar (`toggleUserStatus`) | No explícitamente (el middleware bloquea el próximo request, pero la sesión no se marca `REVOKED`) | No |
| Suspender/reactivar (`setUserSuspension`) | **Sí** (confirmado en vivo, punto A.2.5) | No |
| Eliminar (`deleteUser`) | **Sí** (confirmado en vivo) | No |

**Hallazgo confirmado por grep:** `notification.service.ts:251-257` define `notifyPasswordChanged` y `notifyEmailChanged`, pero **ninguna de las dos se invoca en ningún lugar del backend**. Comparar con el flujo de autoservicio (`user.service.ts:187-196`), que sí llama `notificationService.notifyAccountUpdated(...)` cuando el propio usuario edita su perfil — la asimetría es real: si tú editas tu email, te enteras; si un admin te lo cambia, no.

**Mitigante real, confirmado en código:** el middleware `authenticate` (`middlewares/auth.middleware.ts:155,191-198`) relee `role`/`adminRole`/`isActive` desde la BD en **cada** request, sin confiar en el JWT para esos campos — un cambio de rol o una desactivación surte efecto en la próxima petición del usuario afectado, aunque nunca se le avise activamente ni se le fuerce un logout inmediato (su sesión del navegador simplemente empieza a fallar en la siguiente llamada).

---

## PARTE D — Comparación código vs. tráfico real

**Hallazgo principal — confirmado por interceptación de tráfico real + lectura de código, mismo tipo de bug (aunque no es Zod) que el patrón `.partial()` de otras auditorías: `undefined` vs. `null` explícito rompe la detección de "qué campo realmente cambió".**

El módulo `admin-users` **no usa Zod** (confirmado por grep de `z.object|.partial()|.superRefine(` en todo `modules/users` y `modules/admin` — solo aparece en `product.validation.ts`, ya corregido en otra auditoría). Usa validación manual imperativa. Pero tiene un bug estructuralmente equivalente:

1. El frontend (`AdminUsers.tsx:351-352`) siempre construye el payload con `adminRole: data.role === 'admin' ? data.adminRole : null` y `adminPermissions: data.role === 'admin' ? data.adminPermissions : []` — **nunca `undefined`**, sin importar qué campo editó realmente el admin. Confirmado por interceptación real de red (payload capturado en vivo al editar solo el teléfono de `dos dos`): `{"email":"...","firstName":"dos","lastName":"dos","role":"user","phone":"0991234567","adminRole":null,"adminPermissions":[]}`.
2. El backend (`admin-users.use-cases.ts:29-31`) decide si la request "toca el límite administrativo" con: `body.role === 'admin' || body.adminRole !== undefined || body.adminPermissions !== undefined`.
3. Como el frontend **siempre** envía `adminRole` (aunque sea `null`) y `adminPermissions` (aunque sea `[]`), y `null !== undefined` es `true` en JavaScript, **`requestTouchesAdminAccess` es `true` en el 100% de los envíos de este formulario**, sin importar si el admin solo quería cambiar un teléfono.
4. Consecuencia real: `ensureCanManageTargetUser`/`ensureCanCreateUser` fuerzan la verificación de `super_admin` en **cada** creación o edición de usuario hecha desde `UserFormModal` — incluida la de un usuario común sin ningún dato administrativo de por medio.

**Impacto concreto:** con la matriz de permisos de la Parte A.3 (`sales`, `store_manager`, `support`, o cualquier `custom` con el módulo `users` marcado, pero sin ser `super_admin`), un admin delegado **no puede crear ni editar ningún usuario desde el panel** — ni siquiera cambiarle el teléfono a un usuario común — porque cada submit dispara `'Solo un super administrador puede crear administradores o asignar permisos'` / `'...gestionar cuentas administrativas o permisos'`. Solo `toggleUserStatus`, `deleteUser` y `setUserSuspension` (que no envían ese payload) funcionan correctamente para un admin delegado no-`super_admin`. Esto significa que, tal como está hoy el código, **otorgar el módulo `users` a cualquier perfil que no sea `super_admin` es funcionalmente inútil para las dos operaciones más básicas del CRUD** — justo el escenario que motiva esta auditoría (crecer el equipo de administradores más allá del único `super_admin` actual).

**Rutas duplicadas:** no se encontraron (a diferencia de bank-accounts en la auditoría de Pagos). Solo `admin-users-security.routes.ts` registra `/users*` hacia `adminUsersController`. Sí hay una **superposición funcional** ya señalada en B.1: `toggle-status` y `suspend` son dos flujos de código completamente separados que mutan el mismo `isActive`/`status`, cada uno con su propio guard de "último `super_admin`" duplicado de forma independiente.

**Binding de controllers:** sin riesgo. `AdminUsersController` se auto-bindea sus métodos en el constructor (`admin-users.controller.ts:11-19`, itera el prototype y hace `.bind(this)` de cada método), por eso las rutas lo registran sin `.bind()` explícito — a diferencia de otros controllers del mismo módulo (`admin-checkout.controller.ts`, por ejemplo) que sí lo requieren manualmente en `admin.routes.ts`.

---

## Hallazgos organizados

### BUGS CRÍTICOS

**#1 — Un admin delegado (no `super_admin`) con el módulo `users` no puede crear ni editar ningún usuario, ni siquiera uno común, desde el panel.** El frontend siempre envía `adminRole`/`adminPermissions` explícitos (`null`/`[]`) en vez de omitirlos, y el backend interpreta la sola presencia de esas claves (aunque sean `null`) como "esta request toca el límite administrativo" (`admin-users.use-cases.ts:29-31`), exigiendo `super_admin` incluso para cambiar un teléfono. Confirmado por interceptación real de tráfico + lectura de código (Parte D).
- **Impacto: alto** — invalida en la práctica el sistema de permisos granulares para el módulo `users`: hoy solo el único `super_admin` existente puede usar el CRUD de usuarios completo, justo el escenario de "crecer el equipo admin" que motivó esta auditoría.
- **Esfuerzo: bajo** — en el frontend, omitir `adminRole`/`adminPermissions` del payload cuando `role !== 'admin'` en vez de enviarlos como `null`/`[]` (o, más robusto, ajustar la condición del backend para no confundir "presente pero sin cambio real" con "se solicita un cambio administrativo").

**#2 — Guard de "último `super_admin`" sin atomicidad (condición de carrera latente, no explotable hoy con un solo `super_admin`).** Las 4 verificaciones (`updateUser`, `toggleUserStatus`, `deleteUser`, `setUserSuspension` en `admin-users.service.ts`) hacen `count()` y luego `update()` sin transacción ni lock — dos requests concurrentes contra dos `super_admin` distintos (el día que existan) podrían ambos leer un conteo seguro y dejar el sistema en cero.
- **Impacto: medio** (hoy bajo, porque solo hay 1 `super_admin` y el guard de auto-gestión ya bloquea la única vía de explotación individual; sube a alto el día que haya 2+ `super_admin`, que es justo el objetivo declarado de crecer el equipo).
- **Esfuerzo: bajo-medio** — envolver `count()` + `update()` en una transacción con `SELECT ... FOR UPDATE` sobre las filas `super_admin`, mismo patrón ya diseñado (no implementado) para `sensitive_change_authorizations` en Pagos.

### PASOS/CAMPOS QUE SOBRAN

- **`services/twoFactor.service.ts`** (setup/verify/disable/regeneratePin) — no se importa en ningún controller ni ruta de todo el backend. Código muerto que aparenta una funcionalidad de 2FA self-service que no existe realmente.
  - **Impacto: bajo** (confusión para quien lea el código, no un riesgo de seguridad activo). **Esfuerzo: bajo** (eliminar o conectarlo si se decide implementar 2FA real para usuarios).
- **`components/admin/UserSecurityModal.tsx`** — wrapper huérfano que solo reexporta `UserSecurityResponseModal`, no importado por ningún otro archivo.
  - **Impacto: bajo. Esfuerzo: bajo** (eliminar el archivo).
- **`resetToken`/`resetTokenExpiresAt`** en `User` — columnas que se limpian en soft-delete pero nunca se escriben con un valor real en ningún flujo activo (el sistema real de recuperación es `POST /auth/recovery/request`, que genera un PIN, no un token).
  - **Impacto: bajo. Esfuerzo: bajo** (eliminar las columnas en una migración futura, o documentar que son legado).
- **`revokeAllSessions`/`revokeOtherSessions`** en el port de auth (self-service) — implementados pero no expuestos por ninguna ruta.
  - **Impacto: bajo. Esfuerzo: bajo** (conectar una ruta real, ya que sería una función de autoservicio razonable — "cerrar sesión en todos mis dispositivos" — o eliminarlos).

### PASOS/CAMPOS QUE FALTAN

1. **No hay ningún camino admin para ayudar a un usuario bloqueado por 2FA de forma selectiva** (solo se puede "reenviar" el código de sesión de admin, o eliminar por completo la cuenta del usuario para limpiar el sistema B muerto de 2FA).
   - **Impacto: medio** (soporte real a usuarios bloqueados depende hoy de un camino destructivo). **Esfuerzo: medio** (si el sistema B de 2FA se decide mantener, exponer un endpoint admin `disable-2fa` sobre él; si se decide descartar, es un no-problema y el hallazgo pasa a "sobra").
2. **Sin snapshot antes/después en `audit_logs`**, y `targetUserId` no es una columna indexada — reconstruir "qué le pasó a este usuario" exige comparar manualmente filas consecutivas de `metadata` JSONB en vez de una query directa. Confirmado en BD con datos reales de esta misma auditoría (Parte B.5).
   - **Impacto: medio** (trazabilidad forense limitada — mismo tipo de brecha que ya se señaló en la auditoría de checkout para el antes/después de métodos de pago). **Esfuerzo: medio** (agregar columna `target_user_id` indexada + capturar el estado previo del `User` antes de aplicar `update()`, similar al patrón `bank_account_versions`).
3. **Ningún admin-driven change notifica al usuario afectado** (`notifyPasswordChanged`/`notifyEmailChanged` existen pero nunca se llaman) — asimetría real frente al autoservicio, que sí notifica.
   - **Impacto: medio** (un usuario cuyo email fue cambiado por un admin no se entera por ningún canal, aunque su sesión sí deje de funcionar en la siguiente petición gracias a la relectura de rol/estado desde BD). **Esfuerzo: bajo** (invocar las funciones ya existentes desde `updateUser` cuando cambien `email`/campos sensibles).

### FRICCIÓN A REDISEÑAR

**#1 — El listado de usuarios no distingue visualmente "esta es tu propia cuenta".** Un `super_admin` puede abrir sin ninguna advertencia previa el formulario de edición o el panel de seguridad sobre su propia fila e intentar auto-gestionarse; el único freno es un toast de error del backend tras el submit (Parte B.1).
- **Impacto: bajo-medio** (el backend ya protege el dato, esto es puramente de UX/previsibilidad). **Esfuerzo: bajo** (comparar `user.id` contra el usuario autenticado del `AuthContext`, ya disponible en el resto del panel, y deshabilitar/advertir en esa fila).

**#2 — `toggle-status` y `suspend` son dos flujos paralelos que hacen algo muy similar** (mutar `isActive`/`status` del mismo usuario) con protecciones de "último `super_admin`" duplicadas de forma independiente en 2 lugares distintos del servicio.
- **Impacto: bajo-medio** (riesgo de que a futuro se corrija una regla de negocio en un lugar y se olvide el otro — mismo patrón de riesgo ya señalado en la auditoría de checkout para los 2 endpoints paralelos de activar métodos de pago). **Esfuerzo: medio** (unificar en un único método de dominio "cambiar estado de cuenta" con una sola verificación compartida).

**#3 — Botón "Estado" (toggle activo/inactivo) sin confirmación, a diferencia de suspender y eliminar, que sí la tienen.** No es un bug (el toggle es reversible con un segundo clic, a diferencia de suspender que revoca sesiones y eliminar que anonimiza), pero es una inconsistencia de patrón dentro de la misma pantalla.
- **Impacto: bajo** (el toggle es la acción menos destructiva de las tres, así que la ausencia de confirmación es defendible, pero vale la pena una decisión explícita de producto). **Esfuerzo: bajo** (agregar `confirm()` si se decide, o documentar que es intencional).

---

## Resumen para priorizar

| # | Hallazgo | Categoría | Impacto | Esfuerzo |
|---|---|---|---|---|
| 1 | Admin delegado no-`super_admin` no puede crear/editar ningún usuario (bug de `null` vs `undefined` en el payload) | Bug crítico | Alto | Bajo |
| 2 | Guard de "último super_admin" sin transacción/lock (condición de carrera latente) | Bug crítico | Medio (sube a alto con 2+ super_admin) | Bajo-medio |
| — | Sin camino admin para 2FA de un usuario bloqueado (más allá de eliminar su cuenta) | Falta | Medio | Medio |
| — | `audit_logs` sin snapshot antes/después ni `targetUserId` indexado | Falta | Medio | Medio |
| — | Ningún admin-driven change notifica al usuario afectado | Falta | Medio | Bajo |
| — | Listado sin indicador visual de "esta es tu propia cuenta" | Fricción | Bajo-medio | Bajo |
| — | `toggle-status` y `suspend` duplican lógica y guardrails | Fricción | Bajo-medio | Medio |
| — | Toggle de estado sin confirmación (a diferencia de suspender/eliminar) | Fricción | Bajo | Bajo |
| — | `twoFactorService` completo sin usar en ningún endpoint | Sobra | Bajo | Bajo |
| — | `UserSecurityModal.tsx` huérfano, `resetToken`/`revokeAllSessions` sin conectar | Sobra | Bajo | Bajo |

**Comparación con las auditorías anteriores:** el patrón de riesgo aquí no fue Zod (`admin-users` no lo usa en absoluto) ni rutas duplicadas (no existen en este módulo) — fue el equivalente conceptual: **el frontend envía `null` donde el backend espera `undefined` para decir "no toqué este campo"**, y esa confusión hace que el sistema de permisos granulares recién construido (perfiles + 24 módulos, incluido `payments`) sea, en la práctica, inutilizable para delegar el módulo `users` a nadie que no sea ya `super_admin`. A diferencia del hallazgo de pagos (ausencia total de guardrail), aquí el guardrail de "último super_admin" sí existe y es correcto en su lógica — el problema real está un nivel más arriba, en el propio flujo que permitiría usarlo con más de una persona.

**Recomendación de orden de ataque:** #1 primero — es la barrera real que hoy impide delegar cualquier gestión de usuarios sin ser el único `super_admin` existente, y es una corrección de una línea en el frontend. #2 es barato de blindar ahora mismo aunque no sea explotable todavía, precisamente porque el negocio quiere pasar de 1 a 2+ `super_admin` pronto. El resto (notificación al usuario, auditoría con antes/después, indicador de "tu propia cuenta") puede esperar a un sprint de seguimiento sin bloquear nada urgente.
