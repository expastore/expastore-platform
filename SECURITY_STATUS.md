# Estado de seguridad

Fecha de actualización: 2026-08-04

Este documento resume los hallazgos de seguridad resueltos recientemente y las validaciones que todavía requieren un entorno externo o infraestructura real.

## Resuelto

### Flujos críticos de comercio y restauración endurecidos

- Fecha: 2026-08-04.
- Cierra los cinco hallazgos P0 de la [auditoría general 2026-08-04](docs/audits/2026-08-04-general-audit.md): consistencia de inventario con variantes/backorder, carreras del ciclo de garantías, Delivery PIN legacy, writer duplicado de cupones y restore parcial de backups.
- Inventario, garantía, entrega y cupón ahora preservan sus invariantes en transacciones y locks; las invariantes de garantía activa y uso único por cupón/orden tienen además índices únicos en PostgreSQL.
- Restore ejecuta `psql` con stop-on-error y transacción única, bloquea tráfico nuevo mientras está activo, rechaza concurrencia y verifica tablas críticas antes de reportar éxito.
- Referencia backend: commit `8843e1a`. Referencia frontend: commit `1834ba5`.
- Validado con suite backend completa (118 suites, 644 tests), checks de arquitectura/tipado/schema/OpenAPI/build, checks completos de frontend y smoke test en Chrome real.

### Gestión de usuarios: guardrail de permisos roto para admins delegados + guard de último super_admin sin lock

- Fecha: 2026-08-04.
- Hallazgos de [docs/audits/2026-08-03-user-management-audit.md](docs/audits/2026-08-03-user-management-audit.md).
- **Bug 1**: el formulario admin de usuarios siempre enviaba `adminRole`/`adminPermissions` explícitos (`null`/`[]`) incluso para usuarios comunes, y el backend interpretaba la sola presencia de esas claves (aunque fuera `null`) como "esta request toca el límite administrativo" — bloqueando a cualquier admin delegado (no `super_admin`) de crear o editar cualquier usuario, incluso cambiar un teléfono. Corregido comparando el cambio real contra el estado en BD en vez de la forma del payload (`admin-users.use-cases.ts`), con limpieza de payload en frontend como defensa adicional.
  - Referencia backend: commits `d2c2dc1`, `0d68474`.
  - Referencia frontend: commit `4f6f19a`.
  - Validado con 14 tests nuevos (backend) y verificación en vivo contra el dev backend real: un admin delegado real (`role=admin`, `adminRole=custom`, módulo `users` asignado, no `super_admin`) puede editar un usuario común de punta a punta; intentos de promover a admin o colar cambios de permisos siguen bloqueados.
- **Bug 2**: el guard de "no dejar el sistema sin ningún `super_admin` activo" (en `updateUser`, `toggleUserStatus`, `deleteUser`, `setUserSuspension`) hacía `count()` + `update()` sin transacción ni lock — condición de carrera latente entre dos operaciones concurrentes sobre dos `super_admin` distintos. Corregido envolviendo cada operación en una transacción con `SELECT ... FOR UPDATE` sobre las filas de `super_admin` activo antes de decidir, mismo patrón que `transfer-validation.service.ts`.
  - Referencia backend: commit `0d68474`.
  - Validado con tests que simulan la condición de carrera (llamadas secuenciales con conteo bloqueado decreciente) y confirman que como máximo una de dos operaciones concurrentes puede completarse.
### Gestión de usuarios: resto de hallazgos de la auditoría 2026-08-03

- Fecha: 2026-08-05.
- Cierra el resto de hallazgos no críticos de [docs/audits/2026-08-03-user-management-audit.md](docs/audits/2026-08-03-user-management-audit.md), dejados pendientes tras resolver los dos bugs críticos (ver entrada de arriba).
- **Notificación al usuario**: ningún cambio admin-driven (email, nombre, teléfono, rol, activar/desactivar, suspender/reactivar) notificaba al usuario afectado — `notifyEmailChanged`/`notifyPasswordChanged` existían sin usarse. Ahora `updateUser` captura el estado previo dentro de la transacción y notifica después de confirmar (nunca dentro de la transacción); `toggleUserStatus`/`setUserSuspension` notifican el cambio de estado. `deleteUser` no notifica a propósito — el email ya quedó anonimizado para ese momento.
  - Referencia backend: commit `9355384`.
  - Validado con 6 tests nuevos y verificación en vivo: editar el nombre de un usuario de prueba desde el panel generó una fila real en `notifications` para ese usuario dentro del mismo request.
- **`audit_logs` sin trazabilidad indexada ni snapshot previo**: `targetUserId` vivía solo dentro de `metadata` (JSONB), y las entradas `UPDATE_USER_PERMISSIONS` solo guardaban el payload enviado, nunca el estado previo. Se agregó una migración con columna `targetUserId` indexada (aplicada directamente contra la BD real, no vía `sequelize-cli`, por el desfase de migraciones ya documentado más abajo) y `metadata.previousValues` capturado antes de aplicar el cambio.
  - Referencia backend: commit `00262eb`.
  - Validado con tests nuevos y verificación en vivo contra la BD real: la fila de auditoría de una edición real trae `targetUserId` como columna consultable y `previousValues.firstName` con el nombre anterior junto a `changedFields.firstName` con el nuevo.
- **Indicador de "esta es tu propia cuenta"**: `/admin/users` no distinguía visualmente la fila del propio admin — el único freno a intentar auto-gestionarse era un toast de error del backend tras el submit. Ahora se muestra un badge "Tú" y se deshabilitan editar/eliminar/cambiar estado/suspender/revocar-todas-las-sesiones sobre la propia fila, con tooltips explicando por qué.
  - Referencia frontend: commit `f172eb4`.
  - Validado en vivo: el árbol de accesibilidad confirma los botones realmente deshabilitados (no solo bloqueados por un toast) con el tooltip esperado.
- **Self-service "cerrar sesión en otros dispositivos"**: `authService.revokeOtherSessions` existía completo sin ninguna ruta que lo expusiera. Ahora `POST /users/security/sessions/revoke-others` lo conecta, con botón en `/dashboard/security`.
  - Referencia backend: commit `9b0452b`. Referencia frontend: commit `2e153d9`.
  - Validado en vivo contra la BD real: con 21 sesiones activas acumuladas en la cuenta de prueba, el botón revocó todas menos la actual (activas 21 → 1) sin cerrar la sesión usada para hacer clic.
- **Componente huérfano eliminado**: `UserSecurityModal.tsx` (wrapper sin uso real, confirmado por grep) — commit frontend `690060c`.
- Pendiente, no resuelto y sin decisión tomada en esta sesión: reset de 2FA para un admin bloqueado (se dejó explícitamente sin tocar — ver auditoría, sección B.3) y las columnas legado `resetToken`/`resetTokenExpiresAt` (se decidió no tocar el schema por el mismo riesgo de desfase de migraciones).

### Rotación atómica de refresh tokens

- Fecha: 2026-07-13.
- Se implementó rotación atómica con semántica compare-and-swap para impedir reutilización concurrente.
- Referencia backend: commit `c7df430`.

### Endurecimiento CORS y CSRF para previews

- Fecha: 2026-07-13.
- Los previews de Vercel dejaron de considerarse orígenes confiables automáticamente.
- Referencia backend: commit `85a83ea`.

### Sanitización de URLs protocol-relative

- Fecha: 2026-07-13 (backend), extendido 2026-07-28 (frontend).
- Se rechazan URLs que comienzan con `//` para evitar redirecciones abiertas.
- Referencia backend: commit `9140b7e`.
- 2026-07-28: el mismo rechazo se extendió al frontend: `useSanitizedHTML.ts` (atributos `href`/`src` dentro de HTML sanitizado en CMS/blog), `PopupManager.tsx` (URL del botón CTA de popups, que antes también aceptaba cualquier esquema no-`http`, incluido `javascript:`, vía `window.location.href`), y `notificationNavigation.ts` (normalización de `actionUrl`, que además ahora preserva query string y hash al convertir una URL absoluta a ruta relativa).
- Referencia frontend: commit `60e8b1b`.

### Sanitización acumulativa de texto plano en CMS pages

- Fecha: 2026-07-25.
- `sanitizeString` no era idempotente: aplicarlo dos veces sobre el mismo valor producía crecimiento acumulativo de entidades HTML, causando corrupción visible desde el primer guardado y truncamiento o pérdida de datos desde el segundo guardado de una página CMS.
- Se corrigió `sanitizeString` para ser realmente idempotente mediante decodificación antes de escapar, como red de seguridad global.
- Se rediseñó la sanitización de `POST /api/v1/admin/settings/pages`: el servicio de dominio (`SitePageService`) es ahora la única frontera de sanitización, con texto plano almacenado canónico, sin escape HTML, y escape aplicado solo en el punto de salida correspondiente.
- Referencia backend: commits `564a4a8` (idempotencia global) y `8ee8f5b` (rediseño de settings/pages).

### Sanitización acumulativa de texto plano en blog-posts

- Fecha: 2026-07-28.
- Mismo patrón y mismo rediseño que CMS pages (ver arriba), aplicado a `POST /api/v1/admin/settings/blog-posts`. El middleware global reescribía el body completo con `sanitizeString`, que elimina TODO tag HTML: el contenido enriquecido del editor (Tiptap `RichTextEditor` → `SafeRichHTML`) perdía su formato en cada guardado, no solo sufría escalado de entidades.
- La ruta queda excluida de la reescritura global del body; `blogPost.service.ts` expone una función pura `normalizeBlogPostPayload` como única frontera de sanitización: `normalizePlainText` para texto plano (título, slug, excerpt, autor, categoría, tags, SEO), `sanitizeHtml` para el contenido enriquecido y `sanitizeUrl` para `coverImage`/`ogImage`.
- Validado con invariantes de idempotencia, un test HTTP de tres guardados consecutivos, un script contra la base de datos real de desarrollo (tres ciclos de guardado + lectura directa a `blog_posts`), y una prueba manual en el navegador (sesión admin real, tres guardados vía UI) confirmando que texto con `&`/`"`/`24/7` y contenido `<strong>` se preservan sin degradación.
- Referencia backend: commit `aa63830`.

### Atributos HTML con espacios y "/" innecesariamente escapado en sanitizeHtml

- Fecha: 2026-07-28.
- El regex de atributos de `sanitizeHtml` (backend) vaciaba valores con espacios internos (`alt="imagen de prueba"` quedaba en `alt=""`, cortado en el primer espacio) porque compartía una sola clase de caracteres sin espacios para atributos con y sin comillas. Además `escapeHtml` se aplicaba a TODOS los atributos permitidos, incluidos `href`/`src`, escapando `/` a `&#47;` sin necesidad: dentro de un valor ya entre comillas dobles, `/` no rompe nada y no aporta protección contra XSS.
- Fix: el regex captura el valor completo según el tipo de comilla (doble, simple, sin comillas). `href`/`src` ya no pasan por `escapeHtml` completo: solo se neutralizan `&` y `"` (necesarios para no romper el atributo), preservando `/`. El resto de atributos sigue usando `escapeHtml` sin cambios.
- Validado con tests nuevos (espacios en comillas dobles/simples, múltiples `/` en href/src, `&`/`"` siguen neutralizados) y con un guardado real contra `sitePage.service.ts` releído desde la base de datos de desarrollo.
- Referencia backend: commit `72e8a5c`.

### DOMPurify ignoraba allowlists por nivel (USE_PROFILES)

- Fecha: 2026-07-28.
- `USE_PROFILES` en `useSanitizedHTML.ts` sobrescribía silenciosamente `ALLOWED_TAGS`/`ALLOWED_ATTR` de cualquier nivel (`RICH_TEXT`, `BASIC_HTML`, `stripAllHTML`/`SafeText`), usando el perfil completo `"html"` en su lugar. `FORBID_TAGS`/`FORBID_ATTR` nunca estuvieron comprometidos (`script`, `iframe`, `onerror` seguían bloqueados), pero las allowlists positivas eran decorativas — afectaba contenido público (blog, páginas CMS, reseñas de clientes).
- Fix: `USE_PROFILES` se desactiva cuando la llamada trae su propio `ALLOWED_TAGS`/`ALLOWED_ATTR` explícito; `SafeAdminHTML` (`FULL_HTML`, sin allowlist propia) no cambia de comportamiento.
- Validado en el navegador contra el código real (no solo instrumentación temporal): los casos que antes sobrevivían indebidamente bajo `BASIC_HTML` (`img`, `table`, `div` con `class`, atributos `class`/`title` fuera de la allowlist) ahora se eliminan; el caso `SafeText` (el más severo, pensado para no permitir ningún HTML) ahora sí elimina todo el HTML; contenido legítimo (negrita, cursiva, enlaces, encabezados, listas) se sigue mostrando igual en consumidores reales (BlogPostPage, editor de páginas CMS, reseñas).
- Referencia frontend: commit `2a2e167`.

### TLS estricto de PostgreSQL en producción

- Fecha: 2026-07-13.
- La configuración productiva exige verificación TLS estricta para PostgreSQL.
- Referencia backend: commit `6835939`.

## Pendiente

### Auditoría externa de dependencias backend

El backend no ha sido validado contra el servicio externo de auditoría npm en este entorno. Ejecutar `pnpm audit --audit-level=moderate` en un entorno confiable antes del siguiente rollout productivo y documentar el resultado.

### Release readiness contra producción real

`release-readiness-check.ts` valida condiciones locales y estructurales, pero no ejecuta una comprobación completa contra el despliegue productivo real. Mantener una validación post-deploy autenticada y separada.

### Mismo patrón de doble sanitización en otros módulos

El patrón de “middleware global reescribe texto, luego el servicio de dominio vuelve a procesarlo” también afecta, con distinto grado de severidad, a:

- popups (`title`, `message`, `buttonText`);
- payment-methods (descripción e instrucciones);
- moderación de reseñas (respuestas y motivos);
- admin/settings legado (`update-settings.use-case`).

blog-posts recibió el rediseño completo el 2026-07-28 (ver “Resuelto” arriba, commit `aa63830`) y sale de esta lista.

La idempotencia global de `sanitizeString` (`564a4a8`) actúa como red de seguridad para todos los módulos restantes: detiene el crecimiento de entidades si se guarda repetidamente. Sin embargo, ninguno recibió todavía el rediseño completo —separación de normalización de almacenamiento y escape de salida— aplicado a settings/pages y blog-posts. Queda pendiente revisar módulo por módulo, priorizando por riesgo de negocio.

### Integración SMTP real

La integración usa `nodemailer` v9 en runtime mientras `@types/nodemailer` permanece en v6 y el paquete se carga con `require()`. Falta validar STARTTLS y autenticación contra un relay SMTP real antes de considerar cerrada esta verificación.

### Deep health público expone diagnóstico interno

- Fecha: 2026-08-04.
- `GET /health/deep` está expuesto sin autenticación ni rate limiter específico y ejecuta consultas de base, migraciones, schema e integraciones por request.
- Verificación en vivo contra desarrollo: la respuesta reveló nombres de tablas/columnas y qué integraciones estaban o no configuradas. También devolvió `schema.ok: true` aunque el detalle contenía dos checks fallidos de severidad warning, por lo que el agregado puede inducir a error.
- Riesgo: facilita reconocimiento de infraestructura y ofrece un vector de carga sobre PostgreSQL; además un monitor puede interpretar como sano un diagnóstico internamente degradado.
- Pendiente: dejar el health público en una respuesta mínima y mover el diagnóstico profundo a una superficie autenticada/interna con cache y límite de frecuencia. Ver [auditoría general 2026-08-04](docs/audits/2026-08-04-general-audit.md).

### Correlación y pertenencia de respuestas inbound de soporte

- Fecha: 2026-08-04.
- El correo saliente de `respondToTicket` no envía `In-Reply-To`/`References`; el identificador del proveedor se guarda en `EmailLog`, pero el inbound busca solo contra `SupportTicket.threadIdentifier`.
- Si inbound encuentra un identificador correlacionable, adjunta/reabre el ticket sin comprobar que el remitente coincida con el cliente/usuario propietario del hilo.
- Riesgo: respuestas legítimas pueden fragmentarse en tickets nuevos y un remitente con headers correlacionables puede insertar contenido o cambiar el estado de un ticket ajeno.
- Pendiente: correlación canónica contra mensajes salientes, verificación de pertenencia del remitente y prueba SMTP/IMAP de extremo a extremo con cuentas descartables. Ver [auditoría general 2026-08-04](docs/audits/2026-08-04-general-audit.md).

### Desfase entre migraciones aplicadas y estado real de schema

- Descubierto el 2026-07-30; diagnosticado a fondo el 2026-08-04. Sigue pendiente de corrección.
- Existen **dos ledgers distintos en la misma BD**: `sequelize-cli` consulta `"SequelizeMeta"` (110 filas) y el runtime Umzug consulta `sequelize_meta` (151 filas). El primero reporta 41 migraciones `down`; el segundo reporta 0 pendientes.
- También existen dos árboles: `.sequelizerc` apunta a `dist/database/migrations`, mientras el servidor ejecuta desde `src/database/migrations`. En la verificación, `dist` tenía 151 archivos y `src` 152; la migración más nueva de `audit_logs` ni siquiera era visible para el CLI.
- El mecanismo real del servidor es Umzug en startup (`src/server.ts` → `runMigrations`) y usa el ledger lowercase. En desarrollo, `USE_SYNC_IN_DEV` no estaba habilitado; no se estaba usando `sequelize.sync` como mecanismo efectivo.
- Riesgo concreto: ejecutar `sequelize-cli db:migrate` contra esta BD intentaría reaplicar 41 migraciones ya registradas por el runtime en el otro ledger. Varias no son universalmente idempotentes y el glob incluye el antecedente operativo destructivo `run-shipping-migration.js`. Ejecutar el CLI sin build previo también omite migraciones nuevas.
- Pendiente: declarar un solo mecanismo/ledger canónico, bloquear o retirar el camino alterno, reconciliar ambos metadatos de forma auditada y exigir build antes de cualquier operación basada en `dist`. No ejecutar una migración automática para “arreglar” esto sin plan de recuperación. Evidencia completa en [auditoría general 2026-08-04](docs/audits/2026-08-04-general-audit.md).
