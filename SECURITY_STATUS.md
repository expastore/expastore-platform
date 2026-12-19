# Estado de seguridad

Fecha de actualización: 2026-12-19

Este documento resume los hallazgos de seguridad resueltos recientemente y las validaciones que todavía requieren un entorno externo o infraestructura real.

## Resuelto

### Ubicación aproximada en la alerta de inicio de sesión

- Fecha de resolución: 2026-12-06.
- El backend consulta GeoLite2 para resolver la ubicación a partir de la IP
  pública. Puede usar un proveedor opcional cuando la base local carece de
  cobertura y solo guarda en caché las consultas con ubicación.
- El commit [`19f6feb`](https://github.com/expastore/expastore-backend/commit/19f6feb2f83b617782773fc82b24a5bb3fa0f04d)
  aprobó 1.069 pruebas. Se comprobó en Railway staging y producción que el
  backend genera la alerta con ubicación para una IPv4 y una IPv6 públicas
  de ejemplo. Salud y catálogo de producción respondieron con HTTP 200.
  [CI de producción](https://github.com/expastore/expastore-backend/actions/runs/47730080405)
- El usuario confirmó que el correo recibido en producción mostraba su
  ubicación aproximada.
- La alerta usa la hora de Ecuador continental (`America/Guayaquil`).
  En Railway staging y producción se comprobó que el texto de la alerta
  muestra la fecha local aunque el servidor esté en UTC.
  [Corrección `df8fa35`](https://github.com/expastore/expastore-backend/commit/df8fa351477e64d3acf7d3e6ed6fabc6482c0f40)
  · [CI de producción](https://github.com/expastore/expastore-backend/actions/runs/47730821517)

### Toolchain de pruebas del backend sin advisories conocidos

- Fecha: 2026-12-05.
- Jest se actualizó de la línea 29 a `30.5.2`, junto con sus tipos, y las
  dependencias transitivas `glob`/`minimatch` quedaron fijadas en versiones
  corregidas compatibles con la instrumentación de cobertura.
- `pnpm audit --audit-level=moderate` responde `No known vulnerabilities
  found`; el typecheck y las 185 suites con 931 pruebas también aprobaron.
- Referencia backend: `fe9b682`.

### Pirámide de pruebas y cobertura del frontend

- Fecha: 2026-12-05.
- Se incorporaron Vitest, Testing Library, jsdom y cobertura V8 para separar
  pruebas unitarias/de integración de los flujos completos de Playwright.
- El núcleo crítico cubierto incluye checkout, pricing, autorización
  administrativa, guards de rutas, matriz de variantes, sanitización,
  validaciones ecuatorianas, errores HTTP y componentes base.
- 78 pruebas unitarias/de integración aprobaron con 96,32% de statements,
  91,27% de branches, 100% de functions y 97% de lines. CI impide bajar de
  90% en statements/functions/lines y 85% en branches sobre ese núcleo.
- Las 57 pruebas E2E continuaron verdes. Arquitectura FSD, code-health,
  typecheck, lint estricto, build, presupuesto de bundle y audit también
  aprobaron.
- Las pruebas detectaron que `escapeHtml` no escapaba cuatro metacaracteres a
  pesar de su contrato; la implementación y su regresión quedaron corregidas.
- Referencia frontend: `95dce42`. CI `47569805075` y Secret Scan
  `47569805118`, ambos aprobados.

### Preparación local de resiliencia, abuso y recuperación

- Fecha: 2026-12-05.
- El backend expone probes separados de vida y disponibilidad, comprueba
  PostgreSQL y Redis, limita tiempos y reutilización de sockets, y aplica
  límites de profundidad, nodos y tamaño a cuerpos JSON.
- El rate limit distribuido se verificó con dos instancias Express contra el
  mismo Redis: las tres primeras solicitudes fueron aceptadas y la cuarta fue
  bloqueada con `429`.
- Una base PostgreSQL vacía aplicó 166 migraciones; el backup binario se
  restauró en otra base con 80 tablas públicas, 166 entradas del ledger y cero
  migraciones pendientes en ambos lados.
- La imagen Docker vigente alcanzó `healthy`. Tras terminar deliberadamente el
  proceso Node, la política de reinicio elevó el contador de 0 a 1 y el probe
  volvió a `ready`. También se corrigió un handler global que podía conservar
  un proceso zombi ante errores fatales durante el bootstrap.
- La prueba HTTP local completó 1.000 solicitudes con concurrencia 50, cero
  fallos, 2.597,8 solicitudes/s, p95 de 35,8 ms y p99 de 67,3 ms. Estas cifras
  son evidencia funcional local, no una capacidad garantizada de producción.
- Se retiró la ruta administrativa bancaria duplicada y el contrato OpenAPI
  quedó en 513 operaciones sin nuevas discrepancias ni cambios incompatibles.
- Referencias backend: `4542689`, `8b455f4`, `85da5fc` y `874ed60`.
  Referencia frontend: `13cfd43`.
- Validación final: backend con release check, arquitectura, code-health,
  guard SQL, OpenAPI/SDK, build, audit sin hallazgos altos o críticos y 184
  suites/926 pruebas, también bajo cobertura; frontend con arquitectura,
  code-health, typecheck, lint estricto, build, audit sin vulnerabilidades
  conocidas y 57/57 E2E.
- CI final backend: Quality Check `47568661102` y Secret Scan `47568661191`,
  ambos aprobados sobre `874ed60`.
- CI final backend: Quality Check `47568661102` y Secret Scan `47568661191`,
  ambos aprobados sobre `874ed60`.
- Evidencia detallada:
  [auditoría local del 2026-12-05](docs/audits/2026-12-05-local-readiness.md).

### React Router sin advisories conocidos

- Fecha: 2026-12-02.
- El frontend actualizó `react-router-dom` y su dependencia `react-router` de
  `7.18.3` a `7.18.5`, cerrando dos advisories altos y uno moderado reportados
  por `pnpm audit`.
- Referencia frontend: `c422da2`.
- Validación local con Node.js `24.22.3` y pnpm `11.4.0`: audit sin
  vulnerabilidades conocidas, release check, arquitectura, code-health,
  typecheck, lint estricto, build, presupuesto de bundle y 57/57 E2E.

### Minimización de datos personales en logs

- Fecha: 2026-12-02.
- Los dos loggers backend comparten ahora una frontera de redacción que conserva
  la protección de credenciales, claves, tarjetas, CVV y SSN, y añade correo,
  remitente/destinatario, teléfono, documento e IP.
- `requestId` y `userId` permanecen disponibles para correlación operativa.
- Referencia backend: `0fa7e46`.
- Validación local: 14 regresiones focalizadas, typecheck, arquitectura y
  code-health aprobados. La suite completa se repitió al cierre de la auditoría.

### Cupones: minimización, retención y degradación antifraude

- Fecha: 2026-11-30.
- Los eventos nuevos tokenizan IP, documento, correo y teléfono mediante
  HMAC-SHA256 con separación por tipo; no escriben los valores normalizados.
- La migración aditiva conserva los registros históricos hasta su vencimiento,
  pero constraints `NOT VALID` impiden nuevas escrituras en las columnas de
  texto incluso durante un rollback de aplicación.
- La retención es configurable entre 1 y 90 días, con 30 días como valor
  recomendado, y el scheduler purga los eventos vencidos.
- Producción debe declarar una política: `deny_coupon` rechaza únicamente el
  descuento ante degradación; `allow_with_alert` queda como excepción explícita.
- Referencias backend: implementación `bfb215e`, Gitleaks sobre Node 24
  `9618239` y ajuste de aislamiento de la prueba de migración `9bb1cfe`.
- Validación local: release checks, arquitectura, code-health, typecheck, build,
  176 suites y 906 pruebas con Node.js `24.22.3`.
- Validación CI: backend Quality Check `46561049234` y Gitleaks `46561048911`;
  frontend Quality Check `46560294003` y Gitleaks `46560294168`, todos
  aprobados. El frontend adoptó Gitleaks v3 en `d59131c`.

### Auditoría y actualización de dependencias

- Fecha: 2026-11-29.
- Backend y frontend se actualizaron dentro de sus líneas compatibles; se
  aplicaron overrides selectivos para dependencias transitivas con advisories.
- `pnpm audit --audit-level=moderate` responde `No known vulnerabilities
  found` en ambos repositorios con Node.js `24.22.3` y pnpm `11.4.0`.
- Referencias de dependencias: backend `52e742b`; frontend `e358278`.
- Los workflows dejaron las acciones con runtime Node 20 y adoptaron
  `actions/checkout@v7`, `actions/setup-node@v7` y `pnpm/action-setup@v6` en
  backend `244b2ba` y frontend `b87c729`.
- Validación backend: release check, arquitectura, code-health, OpenAPI/SDK y
  175 suites con 902 pruebas aprobadas.
- Validación frontend: instalación congelada y verificación del commit en clon
  limpio, release check, arquitectura, code-health, build y 57/57 E2E.
- Validación CI final: backend Quality Check `46316015291` y Gitleaks
  `46316015285`; frontend Quality Check `46316024181` y Gitleaks `46316024170`,
  todos aprobados sin la advertencia anterior de runtime Node 20.

### Cloudinary con recurso descartable

- Fecha: 2026-11-29.
- El harness opt-in subió una imagen PNG de un píxel, verificó URL HTTPS y
  `publicId`, y eliminó el recurso en la misma ejecución.
- La ejecución usó la carpeta reservada `verification-disposable`; no quedó un
  artefacto intencionalmente persistido.

### Adopción de Node.js 24.22.3 LTS

- Fecha: 2026-11-29.
- Backend y frontend quedaron alineados con Node.js `24.22.3` como versión
  mínima y único major admitido (`>=24.22.3 <25`).
- La configuración incluye `engines`, `.nvmrc`, CI, release checks y las
  imágenes Docker del backend; Dependabot también vigila la imagen base.
- Referencias: backend `283ba4b`; frontend `0b0bdeb` y `360e448`.
- Validación local: instalación congelada, release checks, builds, 902 pruebas
  backend y 57/57 E2E frontend.
- Validación CI: backend Quality Check `46311712035` y Gitleaks `46311712083`;
  frontend Quality Check `46311708769` y Gitleaks `46311708722`, todos
  aprobados.
- El preview frontend de Vercel no se generó porque el autor Git no tiene acceso
  al proyecto de Vercel; es un pendiente operativo de permisos, no un fallo del
  runtime ni de los gates de seguridad.

### Cupones: autorización granular, límites y contratos de error

- Fecha: 2026-11-14.
- Todas las rutas administrativas de cupones exigen ahora autenticación y permiso de módulo `discounts`; las rutas de preview y disponibilidad para compradores permanecen antes de esa frontera.
- Se limitaron las superficies masivas a 50 líneas de carrito, 50 identificadores por query y 100 destinatarios explícitos. También se validan UUID, rangos monetarios, cantidades y filtros administrativos antes de consultar PostgreSQL.
- Los updates parciales preservan targets compatibles y eliminan los incompatibles al cambiar de alcance. Los recursos inexistentes responden `404`, y las carreras de código único responden `409` en lugar de `500`.
- La expiración automática ya no modifica el toggle manual `isActive`; solo cambia el estado temporal a `expired`.
- Referencias backend: commits `90ddd4c`, `95819ce`, `0d45712`, `063341e`, `c377549`, `8fa82b7`, `19a5167` y `65d3ea4`. Documentación y auditoría: `c53aa44`.
- Validado con arquitectura, typecheck, gate y lint OpenAPI, regresiones específicas y suite completa: 171 suites, 883 tests.
- El cálculo monetario y el consumo canónicos continúan dentro de la transacción de `orders`; `/coupons/validate` es únicamente una previsualización.

### Carrito persistido: serialización y límites de entrada

- Fecha: 2026-11-14.
- La auditoría modular confirmó que dos mutaciones concurrentes del mismo carrito podían leer la misma cantidad y perder un incremento. La creación paralela del carrito activo también dependía de que el índice único rechazara una de las solicitudes.
- Todas las lecturas creadoras y mutaciones quedaron serializadas por usuario mediante `pg_advisory_xact_lock` dentro de la transacción. Los índices únicos parciales continúan como segunda barrera de integridad.
- También se cerraron dos superficies de abuso de recursos: la cantidad acumulada por línea ahora respeta el máximo canónico de 50 y la fusión de carrito invitado procesa como máximo 50 líneas.
- Referencias backend: commits `bc12322`, `6e21ffe` y `5fb3e4e`. Contrato y documentación: `f8d436f` y `c4156dd`.
- Validado con arquitectura, typecheck, gate y lint OpenAPI, pruebas específicas de límites/concurrencia/contrato y suite completa: 164 suites, 865 tests.
- Riesgo transversal pendiente para la fase `orders`: la confirmación de una orden todavía no convierte o vacía el carrito de forma atómica en backend; el frontend invoca la limpieza sin esperar su resultado.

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

### Cierre de hallazgos de seguridad y concurrencia de la auditoría general

- Fecha: 2026-08-05.
- El diagnóstico profundo dejó de ser público: la superficie detallada está protegida bajo administración y su estado agregado refleja correctamente los checks degradados. Referencia backend: commit `655cb1f`.
- El soporte inbound ahora correlaciona contra mensajes salientes, valida pertenencia del remitente y el outbound emite headers de respuesta. Referencia backend: commit `21d0808`.
- También se cerraron las carreras de promociones, aprobaciones, proveedores de email, CMS, shipping, direcciones, backups y votos útiles, junto con el ciclo de vida de media y los fallos engañosos de reportes. La suite completa aprobó 135 suites y 685 tests.
- La lógica de threading está cubierta por pruebas. La validación SMTP/IMAP de extremo a extremo continúa pendiente porque requiere un relay y buzones descartables reales.

### Consolidación de sanitización y mecanismo de migraciones

- Fecha: 2026-08-05.
- Las rutas de popups, métodos de pago, moderación de reseñas y settings con normalizador de dominio dejaron de recibir la reescritura global del body. La idempotencia y las fronteras están cubiertas por regresiones.
- Umzug y `sequelize_meta` son el único mecanismo y ledger soportados. Se retiraron `sequelize-cli`, `.sequelizerc` y la configuración CLI; la reconciliación copió el historial faltante y archivó `"SequelizeMeta"` como `sequelize_meta_legacy_archive_20260805`.
- Antes de migrar se creó un dump SQL de desarrollo de 11.805.280 bytes con SHA-256 `b368e3e7d8ffa8c4ffe379582697a07be500c98779848caf240c6b5b29664db6`. La verificación posterior confirmó 160 registros canónicos y 110 archivados.
- Referencia backend: commit `03fb92f`.
- Validado con 140 suites y 700 tests, arquitectura, typecheck, schema, OpenAPI y build; las superficies afectadas cargaron en Google Chrome sin errores de consola.

### Hardening técnico verificable para SGSI/PIMS

- Fecha de resolución técnica: 2026-12-19.
- El backend ejecuta la imagen como usuario `node`, limita las rutas mutables,
  excluye archivos sensibles del contexto Docker, audita dependencias en CI,
  fija las Actions a hashes y genera un SBOM CycloneDX. El cambio propietario
  se integró mediante el [PR backend 47](https://github.com/expastore/expastore-backend/pull/47)
  en [`ab7fcc3`](https://github.com/expastore/expastore-backend/commit/ab7fcc3a0107140cecc18ce9016414feac92ec7f).
- Backend CI aprobó checks estáticos, 212 suites con 1.137 pruebas, cobertura y
  quality gate. Gitleaks y el workflow SBOM también aprobaron:
  [CI](https://github.com/expastore/expastore-backend/actions/runs/50503543962),
  [Gitleaks](https://github.com/expastore/expastore-backend/actions/runs/50503543918)
  y [SBOM](https://github.com/expastore/expastore-backend/actions/runs/50503544023).
- El frontend incorpora auditoría de dependencias en CI, validador de
  baseline, Actions fijadas, Dependabot semanal, HSTS, referrer policy y SBOM.
  Vite se actualizó preventivamente de `8.4.0` a `8.4.4`; la versión anterior
  no pertenecía a los rangos publicados de `CVE-2026-140097`.
- El cambio frontend se integró mediante el
  [PR frontend 26](https://github.com/expastore/expastore-frontend/pull/26)
  en [`a40c5c3`](https://github.com/expastore/expastore-frontend/commit/a40c5c3e605485ae1f6d31deff76f47b912b051c).
  Aprobaron arquitectura, lint, baseline, build, cobertura, 144 pruebas
  unitarias, 108 E2E con una opt-in omitida, Gitleaks, SBOM y el preview de
  Vercel: [CI](https://github.com/expastore/expastore-frontend/actions/runs/50503609444),
  [Gitleaks](https://github.com/expastore/expastore-frontend/actions/runs/50503609374)
  y [SBOM](https://github.com/expastore/expastore-frontend/actions/runs/50503609375).
- La imagen backend local se ejecutó con UID 1000, permitió escritura en
  `uploads`, `logs` y `backups` y rechazó escritura en `/app`. Esta evidencia
  local no sustituye la validación de la imagen desplegada.

## Pendiente

### Programa SGSI/PIMS

- Fecha de revisión local: 2026-12-19.
- Se evaluaron frontend, backend, CI y documentación frente a ISO/IEC
  27001:2022/Amd 1:2024, ISO/IEC 27701:2025 y los Trust Services Criteria
  vigentes de SOC 2. La [evaluación de brecha](docs/audits/2026-12-19-sgsi-gap-assessment.md)
  no constituye certificación ni atestación.
- SAST especializado sigue abierto. GitHub confirmó por API que ambos
  repositorios son privados y que code scanning no está habilitado. Los
  intentos autorizados de activar Code Security y Advanced Security devolvieron
  `422`: la organización no ha adquirido la licencia requerida. Se probó
  Semgrep CE `1.189.0`, fijado al
  digest oficial y con métricas deshabilitadas, pero los rulesets comunitarios
  no terminaron dentro de una ventana local razonable ni produjeron evidencia
  utilizable. No se añadió un gate inestable y se eliminaron las salidas
  temporales antes de detener Docker Desktop.
- La fase técnica versionable está resuelta como se registra arriba. Siguen
  pendientes la comprobación del backend desplegado y las evidencias de
  gobierno, riesgo, privacidad, proveedores, auditoría interna y revisión de
  dirección enumeradas en el
  [plan](docs/plans/2026-12-19-sgsi-hardening-plan.md).
- El procedimiento reproducible está en el
  [runbook de evidencia](docs/operations/SGSI_EVIDENCE_RUNBOOK.md).
- El [registro inicial de riesgos](docs/operations/SGSI_RISK_REGISTER.md)
  conserva propietarios y valoración como “por designar/por evaluar” hasta que
  dirección apruebe alcance, metodología y criterios de aceptación.

### Despliegue de controles antifraude de cupones

La migración quedó aplicada en Railway staging con el backend `f60ebf1`
el 2026-12-06. Se verificaron las tres columnas HMAC y las tres restricciones
de texto. CPN-09 y CPN-10 siguen pendientes de verificar escrituras nuevas,
observar una purga real y probar la entrega de alertas.
[Evidencia de recuperación](docs/audits/2026-12-06-railway-staging-recovery.md)

### Release readiness contra producción real

`release-readiness-check.ts` valida condiciones locales y estructurales, pero no ejecuta una comprobación completa contra el despliegue productivo real. Mantener una validación post-deploy autenticada y separada.

### Integración SMTP real

La integración dispone ahora de un harness opt-in con TLS estricto, envío único y comprobación IMAP por asunto. Sigue pendiente ejecutar STARTTLS, autenticación y round-trip contra un relay y buzón descartables reales antes de considerarla validada externamente. Cloudinary ya fue validado con upload/delete descartable; restore y tracking continúan pendientes de recursos descartables reales.

### Staging, migraciones, restore y smoke autenticado

El acceso por CLI quedó verificado el 2026-11-30. Railway contiene entornos
separados `production` y `staging`, pero no permite iniciar PostgreSQL, Redis ni
backend porque el trial del workspace expiró y exige seleccionar un plan. Los
dominios backend responden actualmente con `404` del fallback de Railway; no se
aplicaron migraciones ni se modificaron volúmenes.

El 2026-12-06 el panel de Railway mostró backend, PostgreSQL y Redis fuera de
servicio en producción. El dominio público de la API devolvió `404` de fallback.
En staging, el intento con `22a5be4` quedó en `Crashed`. PostgreSQL y Redis
figuraban offline y sus nombres privados no resolvían durante el arranque.
[Evidencia del sprint final](docs/audits/2026-12-06-final-production-validation.md)

Vercel sí aprobó un preview aislado del frontend `d59131c` con Node.js 24.x,
pnpm `11.4.0` y URLs explícitas hacia el backend de staging: deployment
`dpl_HaMPcpRrA5iCVsMhkHev8UeRzZLi`. En aquella revisión el preview respondió
`200` con las cabeceras esperadas. La indisponibilidad del backend impidió
completar el smoke funcional.

Más tarde el 2026-12-06 se recuperaron PostgreSQL y Redis de staging, se
restauró un respaldo lógico en una instancia aislada y se desplegó
`f60ebf1`. Readiness y las comprobaciones públicas aprobaron. Siguen
pendientes la purga y las alertas.
[Evidencia de recuperación](docs/audits/2026-12-06-railway-staging-recovery.md)

El preview protegido de `b56be5b` se conectó a Railway staging mediante
un alias dedicado, un origen exacto en CORS y CSRF y un widget Turnstile
independiente de producción. Se comprobó el inicio de sesión administrativo
con PIN. La prueba autenticada cubrió catálogo, carrito, checkout, pago
ficticio y entrega propia con PIN en un pedido de QA. El backend `03a832a`
incorporó la corrección de `shipments` y `delivery_pins` al historial de
migraciones. Ambas quedaron aplicadas y verificadas en staging el 2026-12-06.
[Evidencia del preview](docs/audits/2026-12-06-vercel-staging-preview.md)

El 2026-12-06 una credencial de PostgreSQL de staging apareció en la salida
de una comprobación de consola. Ese mismo día se rotó en Railway staging.
El nuevo despliegue del backend quedó activo y su arranque registró la
conexión a PostgreSQL y la finalización de las migraciones. `/health/ready`
respondió `200` con `ready` y el catálogo devolvió `200` con datos.
[Despliegue verificado en Railway](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=61b1438c-2b61-4695-8dc7-9afc38323331#deploy)

Más tarde el 2026-12-06 se recuperaron PostgreSQL y Redis de producción y
se verificó un respaldo con una restauración aislada. El backend `03a832a`
y el frontend `6d1864e` quedaron activos. Salud y catálogo respondieron
desde la API pública y se verificó el origen web con credenciales. El proxy
de Vercel sigue recibiendo el desafío de Cloudflare y el flujo autenticado
de producción queda pendiente. [Registro de producción](docs/audits/2026-12-06-final-production-validation.md#recuperación-autorizada-de-producción)
