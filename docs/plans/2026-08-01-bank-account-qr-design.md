# Diseño: QR asociado a cuenta bancaria — FASE 3

**Fecha**: 2026-08-01
**Estado**: DISEÑO — no implementado. Sujeto a aprobación explícita antes de cualquier código, migración o commit.
**Autor**: Claude (asistente), a partir de inspección directa del código real de `expastore-backend` y `expastore-frontend`.

**Convención de clasificación usada en todo el documento:**
- **CONFIRMADO** — verificado leyendo el código/schema/DB real citado con archivo y línea.
- **INFERIDO** — deducido con alta confianza a partir de evidencia indirecta, sin verificación 1:1.
- **PROPUESTO** — decisión de diseño que este documento recomienda, no implementada.
- **PENDIENTE DE DECISIÓN** — requiere que tú decidas antes de poder diseñar con precisión o implementar.

No se muestran números de cuenta, identificaciones ni URLs completas de recursos reales en este documento.

---

## 1. Resumen ejecutivo

ExpaStore tiene hoy la columna `qr_code_url` en `bank_accounts` (TEXT, nullable) y la plumbing de solo-lectura para exponerla (modelo, DTO, snapshot de auditoría), pero **no existe ningún camino de escritura**: ni el formulario admin, ni el controller, ni el adaptador aceptan `qrCodeUrl` al crear o actualizar una cuenta (**CONFIRMADO**). El comprador tampoco tiene ninguna UI que la muestre. Construir el QR implica: (1) habilitar la escritura de ese campo con un pipeline de carga de imagen real y seguro, (2) proteger esa escritura como cambio financiero sensible (ya decidido: Opción B reforzada), y (3) diseñar un contrato público que no exponga a compradores lo mismo que hoy ve un admin — porque **hoy el DTO es idéntico para ambos** (**CONFIRMADO**, ver §2 y §9). El hallazgo más importante de esta fase es que ExpaStore **no tiene ningún mecanismo real de reautenticación/2FA por acción** — el 2FA es una verificación única por sesión, no por cambio sensible (**CONFIRMADO**, ver §11) — así que "Opción B reforzada" no puede apoyarse en una capacidad que no existe; este documento propone construirla sobre primitivas reales (el mismo mecanismo de código-por-email que ya usa el login) o marcarla como dependencia pendiente.

---

## 2. Estado actual confirmado del pipeline QR

### 2.1 Modelo y migraciones (backend)

- `qr_code_url` existe desde la migración original `20260215100001-bank-transfer-system.js` — `Sequelize.TEXT`, `allowNull: true`, sin longitud máxima explícita (TEXT es ilimitado en Postgres) (**CONFIRMADO**, [bank-account.model.ts:135-139](../../expastore-backend/src/modules/payments/bank-account.model.ts:135)).
- Se incluye en `toPublicJSON()` del modelo, **pero ese método no se invoca en ningún punto del código** — es código muerto (**CONFIRMADO** vía búsqueda global, único otro uso es en `product-attribute-value.model.ts`, no relacionado).
- Se incluye en `BankAccountSnapshot` ([bank-account.types.ts](../../expastore-backend/src/modules/payments/bank-account.types.ts)) y por lo tanto **ya queda capturado en `bank_account_versions.previous_snapshot`/`new_snapshot`** en cualquier cambio futuro, sin necesidad de tocar el schema de versiones (**CONFIRMADO** — esto valida la decisión ya aprobada de diseñar el schema de auditoría para durar).
- Estado actual en BD: las 5 cuentas bancarias existentes tienen `qrCodeUrl: null` (verificado en la limpieza de FASE 1).

### 2.2 Backend — capas

| Capa | ¿Lee `qrCodeUrl`? | ¿Escribe `qrCodeUrl`? |
|---|---|---|
| `bank-account.model.ts` | Sí | Sí (columna existe) |
| `bank-account.service.ts` (`create`/`update`) | Sí (`toSnapshot`) | **Sí, técnicamente** — `CreateBankAccountData`/`UpdateBankAccountData` incluyen `qrCodeUrl?`, y el spread `...data` lo dejaría pasar sin normalizar (**CONFIRMADO**, [bank-account.service.ts:19-34](../../expastore-backend/src/modules/payments/bank-account.service.ts:19)) |
| `bank-account-management.port.ts` (`CreateBankAccountInput`/`UpdateBankAccountInput`) | Solo en `BankAccountDto` (salida) | **No** — `qrCodeUrl` no existe en los tipos de entrada (**CONFIRMADO**, [bank-account-management.port.ts:19-32](../../expastore-backend/src/modules/payments/domain/bank-account-management.port.ts:19)) |
| `bank-account-management.adapter.ts` (`create`/`update`) | Sí, en `toDto()` | **No** — ni `create()` ni `update()` leen `input.qrCodeUrl` de ningún lado (**CONFIRMADO**, [bank-account-management.adapter.ts:57-145](../../expastore-backend/src/modules/payments/infrastructure/bank-account-management.adapter.ts:57)) |
| `bank-account.controller.ts` | Pasa `req.body` completo al use-case | El use-case termina en el adaptador de arriba, que descarta el campo |

**Conclusión de capa backend (CONFIRMADO):** el campo existe de punta a punta en el *modelo de datos y en la serialización de salida*, pero está completamente ausente del *contrato de entrada*. Es un campo "fantasma" — se puede leer, no se puede escribir vía API hoy. Esto es una superficie de ataque **menor** en el sentido de que nadie puede inyectar un QR malicioso todavía (nada que asegurar porque no hay endpoint), pero significa que el 100% del trabajo de escritura está por hacer.

### 2.3 Frontend admin

- [BankAccountsManager.tsx](../../expastore-frontend/src/pages/admin/transfers/BankAccountsManager.tsx): la única referencia a QR es la etiqueta `qrCodeUrl: 'QR'` en `SNAPSHOT_FIELD_LABELS` (línea ~50), usada solo para renderizar el historial de auditoría si algún día ese campo cambia. **No hay campo de formulario, no hay input de archivo, no hay preview.** (**CONFIRMADO**)
- El cliente HTTP (`transfersService`/`transfers.ts`) no tiene ningún método de subida de archivo para cuentas bancarias — sí existe `submitTransfer(orderId, formData)` para comprobantes de transferencia (multipart), que es el patrón a replicar.
- Estado/caché: el historial ya tiene manejo de invalidación (`invalidateHistory`/`reloadHistoryIfExpanded`) que se added durante la feature de auditoría — reutilizable.

### 2.4 Frontend comprador

- [BankTransferInstructions.tsx](../../expastore-frontend/src/components/payment/BankTransferInstructions.tsx): **cero referencias a QR** (**CONFIRMADO** vía grep). Cada cuenta activa se renderiza como card con: nombre de banco, tipo de cuenta, titular, número de cuenta (con botón Copiar), `routingNumber` (mapeado desde `identificationNumber`, mostrado *solo si está presente* — confirma el hallazgo previo de exposición de esa columna a compradores), e instrucciones libres (líneas 376-424).
- El contrato que consume viene de `GET /payments/bank-accounts/active`, que devuelve el **mismo `BankAccountDto` que usa el admin** — no existe hoy ninguna proyección reducida para comprador (**CONFIRMADO**, ver §2.2 y §9).

### 2.5 Infraestructura reutilizable

- **Cloudinary** (`src/services/cloudinary.service.ts`, **CONFIRMADO** leído completo): `uploadImage(buffer, folder, mimeType)` sube con `resource_type: 'image'`, aplica transformación `{width:1000, height:1000, crop:'limit'}` + `quality:auto:good` + `fetch_format:auto`, devuelve `{url, publicId, width, height, bytes, format}`. `deleteImage(publicId)` / `deleteImageByUrl(url)` existen para limpieza. `extractPublicId()` usa una regex sobre el patrón de URL de Cloudinary (`/v\d+\/(.+)\.\w+$/`) — es **frágil**: si la URL tiene query params o el folder tiene puntos, puede fallar en extraer el `public_id` (riesgo real para limpieza, ver amenaza #10).
- **Middleware de subida** (`src/middlewares/upload.middleware.ts`, **CONFIRMADO** leído completo): `createMemoryUpload({allowedMimeTypes, fileSize, files})` + `createUploadValidationMiddleware({allowedMimeTypes})` ya implementan **decodificación real por magic bytes** (`detectMimeFromMagicBytes`), no solo extensión/Content-Type — detecta JPEG/PNG/GIF/WEBP/PDF/ZIP/MP4/ICO/SVG por firma binaria, rechaza si el MIME declarado no coincide con el contenido real, y **ya tiene sanitización específica de SVG** (rechaza `<script>` y atributos `on*=`) para el caso en que se decida permitirlo. Esta es exactamente la pieza que Parte C pedía verificar "no confiar solo en extensión/Content-Type" — **ya existe y es reutilizable sin duplicar nada**.
- **Precedente de integración Cloudinary + DB** (`transfer-management.processor.ts:381-392`, **CONFIRMADO**): sube primero a Cloudinary (`uploadImage`/`uploadDocument`), luego escribe en BD. **Importante**: si la escritura en BD falla después de una subida exitosa, **no hay ningún cleanup del archivo subido** — es un recurso huérfano ya existente como patrón en producción, no solo un riesgo teórico (ver amenaza #9/#10). El diseño de QR **no debe repetir este patrón** sin la limpieza explícita.
- **Auditoría administrativa genérica**: `logAdminAction()` ([admin-audit-log.helper.ts](../../expastore-backend/src/modules/admin/services/admin-audit-log.helper.ts)) ya se invoca en cada mutación de `bank-account.controller.ts` — es un log de texto libre en `admin_audit_logs`, **independiente** de `bank_account_versions` (que guarda snapshots estructurados). Ambos mecanismos ya existen y deben usarse juntos para el QR, no hay que crear un tercero.

---

## 3. Flujo actual (sin QR)

```
Admin crea/edita cuenta → bankAccountService.create()/update() → version row (before/after) → logAdminAction()
Comprador en checkout → GET /payments/bank-accounts/active (requiere sesión) → mismo DTO que admin, sin QR (campo vacío/ausente hoy)
```

No hay flujo de QR que documentar porque no existe.

---

## 4. Modelo de amenazas (17 riesgos)

| # | Riesgo | Vector de ataque | Impacto | Probabilidad | Control existente | Control faltante | Mitigación recomendada | Riesgo residual |
|---|---|---|---|---|---|---|---|---|
| 1 | Admin comprometido sube QR de otra cuenta | Sesión admin robada/phishing sube imagen QR que en realidad apunta a una cuenta bancaria distinta a la mostrada en texto | Alto — desvío directo de fondos de compradores | Media (depende de higiene de credenciales, 1 solo admin hoy) | `requirePrivilegedAdmin` (rol+2FA de sesión), `bank_account_versions` registra el cambio después del hecho | Ninguna verificación *previa* de que el QR corresponde a la cuenta declarada (no es técnicamente posible verificar automáticamente, ver §5 principio 3) | Confirmación explícita con preview del QR + resumen textual antes de aplicar (Opción B reforzada, §11); alerta visual permanente al comprador de "verifica banco y titular antes de transferir" | Medio-alto — mitigación es de proceso/UX, no técnica, porque no hay forma de validar el contenido del QR automáticamente |
| 2 | Reemplazo de QR en cuenta activa | Admin (comprometido o por error) reemplaza el QR de una cuenta ya en uso activo | Alto — compradores en medio de un pago ven instrucciones inconsistentes o el QR nuevo antes de que el admin confirme que es correcto | Media | Ninguno hoy (no existe el flujo) | Gate de confirmación específico para reemplazo (no solo creación); invalidación de caché de comprador | Tratar "reemplazar QR en cuenta activa" como el mismo nivel de sensibilidad que cambiar `accountNumber` (ya decidido) — pasa por Opción B reforzada | Bajo si se implementa el gate |
| 3 | Diferencia entre número visible y destino real del QR | El texto muestra cuenta X pero el QR (que el usuario no puede leer a simple vista) codifica cuenta Y | Alto — el comprador confía visualmente en el QR sin verificar | Baja-media (requiere que sea deliberado o un error de carga) | Ninguno — **no existe validación automática posible**, confirmado como principio ya aprobado (no se puede decodificar de forma confiable formatos QR bancarios) | Verificación automática (inviable, ver §5) | El QR **nunca es la única fuente de verdad** (ya aprobado): mostrar siempre los datos textuales junto al QR y advertir explícitamente "verifica que el banco y titular coincidan antes de transferir" | Medio — depende de que el comprador lea la advertencia |
| 4 | Archivo que no es realmente una imagen | Subir un `.png` que en realidad es un ejecutable, script, o archivo corrupto | Medio — podría intentar explotar un parser de imagen en el pipeline de Cloudinary o en el navegador del comprador | Baja (Cloudinary decodifica server-side; navegadores modernos sandboxean `<img>`) | `detectMimeFromMagicBytes()` ya existe y detecta por firma binaria, no por extensión (**reutilizable**) | Nada específico para QR todavía (el middleware existe pero no está cableado a esta ruta) | Reutilizar `createMemoryUpload` + `createUploadValidationMiddleware` con allowlist `['image/png','image/jpeg','image/webp']` (sin SVG, ver amenaza #6) | Bajo — la infraestructura ya cubre esto bien |
| 5 | QR malicioso con URL de phishing | El QR en sí (como imagen) es válido, pero al escanearlo codifica una URL de phishing en vez de datos bancarios | Alto para el comprador final (fuera del control de ExpaStore una vez escaneado) | Baja (requiere que el admin suba deliberadamente un QR ajeno, o que la cuenta esté comprometida) | Ninguno — ExpaStore no decodifica el contenido del QR | Decodificación y validación del contenido del QR en el momento de la carga (ver PROPUESTO en §6) | **PROPUESTO**: decodificar el QR subido (librería server-side) únicamente para *mostrarlo al admin como parte de la confirmación* ("esto es lo que codifica tu QR") — no para bloquear formatos no reconocidos, solo para transparencia informativa | Medio — ayuda a que el propio admin detecte un QR incorrecto antes de confirmar, no elimina el riesgo si el admin está comprometido |
| 6 | SVG / contenido ejecutable | Subir SVG con `<script>` embebido | Alto si se renderiza inline en un navegador sin sandboxing | N/A si se excluye SVG del allowlist | El middleware ya sanitiza SVG (rechaza `<script>`/`on*=`) **si se permitiera** | Decisión de no incluir `image/svg+xml` en el allowlist de QR | **PROPUESTO**: excluir SVG completamente del allowlist de QR (no hay necesidad funcional — un QR es una imagen rasterizada) | Ninguno si se excluye |
| 7 | Archivo de descompresión costosa (image bomb) | Imagen con dimensiones de pixel enormes disfrazada de archivo pequeño (bomb de descompresión) | Medio — DoS en el proceso de transformación de Cloudinary o en el navegador del comprador | Baja | Límite de tamaño de archivo (`fileSize` en multer, default 5MB) ya existe a nivel de middleware | No hay límite de *dimensiones* de imagen antes de enviar a Cloudinary | Cloudinary ya aplica `crop:'limit'` a 1000x1000 en su transformación — pero eso ocurre *después* de que Cloudinary ya decodificó el archivo. **PROPUESTO**: mantener el límite de 5MB (ya suficiente para descartar la mayoría de bombs prácticos) y confiar en que el procesamiento ocurre en la infraestructura de Cloudinary, no en el servidor de ExpaStore | Bajo — el costo de procesamiento recae en Cloudinary, no en el backend propio |
| 8 | Reutilización/acceso público a imágenes antiguas | La URL de Cloudinary del QR anterior sigue siendo válida y pública después de un reemplazo | Medio — un comprador con el enlace viejo (guardado, cacheado) sigue viendo el QR desactualizado | Media-alta si no se borra explícitamente | Ninguno hoy (no existe el flujo) | Borrado explícito del recurso anterior tras confirmar el reemplazo | **PROPUESTO**: llamar `deleteImageByUrl()` sobre el QR anterior *después* de confirmar exitosamente la transacción de reemplazo (no antes — ver amenaza #9) | Bajo-medio — depende de la fragilidad de `extractPublicId()` (ver hallazgo en §2.5) |
| 9 | Fallo entre carga a Cloudinary y transacción BD | Sube exitosamente a Cloudinary, pero la transacción de BD que asocia la versión pendiente falla | Medio — inconsistencia de estado, o peor, el nuevo QR queda "colgado" sin ser referenciado por ninguna cuenta | Media (ya ocurre estructuralmente en el precedente de `transfer-management.processor.ts`, sin cleanup) | Transacciones Sequelize ya se usan en `update()`/`delete()`/`setDefault()` para las filas de BD | No hay lógica de compensación (cleanup de Cloudinary) si la transacción de BD falla después de una subida exitosa | **PROPUESTO** (detallado en §6): si `BankAccount.update()`/version-write fallan tras un upload exitoso, capturar el error, intentar `deleteImage(publicId)` en un `catch`, y solo si el borrado también falla, loguear el recurso huérfano con su `publicId` para limpieza manual | Bajo-medio — mejor que el precedente actual, pero el `catch` de compensación puede fallar también (ver #10) |
| 10 | Recursos huérfanos tras rollback | El intento de compensación del punto 9 también falla (Cloudinary no responde) | Bajo-medio — costo de almacenamiento + superficie de auditoría incompleta | Baja | Ninguno | Registro explícito de huérfanos | **PROPUESTO**: loguear con `logError` el `publicId` huérfano junto al `bankAccountId` y `actorAdminId` cuando la compensación falla, para revisión manual periódica — no se puede garantizar consistencia distribuida perfecta sin un mecanismo de saga/outbox, que es sobre-ingeniería para el volumen actual (1 admin, cuentas bancarias de bajo volumen de cambio) | Bajo — aceptado como riesgo residual documentado, no bloqueante |
| 11 | Exposición de IDs/datos internos en API pública | El DTO que ve el comprador incluye campos internos (`requestedByAdminId`, `public_id` de Cloudinary, timestamps de auditoría) | Medio — fuga de información interna/estructura de admins | Alta si no se corrige — **ya es el estado actual real**: el DTO de comprador y de admin son el mismo objeto (**CONFIRMADO**, §2.4/§9) | Ninguno | DTO específico para comprador | **PROPUESTO** (detallado en §9): proyección explícita `PublicBankAccountDto` que excluye todo lo que no sea necesario para pagar | Bajo si se implementa |
| 12 | Caché del comprador tras reemplazo/desactivación | El navegador o un CDN cachea la imagen del QR viejo | Medio — comprador ve un QR desactualizado en una sesión de checkout larga | Media | Ninguno específico (ya documentado como backlog: `BankTransferInstructions.tsx` hace fetch-once por mount, sin polling) | Invalidación de caché de imagen | **PROPUESTO, alcance limitado**: si Cloudinary sirve la misma URL para el reemplazo, usar un `public_id` *nuevo* en cada reemplazo (no sobrescribir el mismo) para que la URL cambie y el navegador no sirva la versión cacheada. No se propone (por instrucción explícita) implementar polling/WebSockets/React Query para refrescar la lista de cuentas en vivo — eso queda fuera de alcance, ya documentado como mejora futura separada | Bajo con `public_id` nuevo por versión; el resto queda como limitación conocida ya documentada |
| 13 | Cuenta inactiva/eliminada cuyo QR sigue accesible | Se desactiva una cuenta pero su QR en Cloudinary sigue siendo un recurso público accesible por URL directa | Bajo-medio — no hay datos bancarios *nuevos* expuestos (el QR ya fue público mientras la cuenta estaba activa), pero el recurso persiste indefinidamente | Alta (ocurre siempre que se desactiva una cuenta con QR) | Ninguno | Decisión explícita de política de retención | **PENDIENTE DE DECISIÓN**: ¿se borra el QR de Cloudinary al desactivar/soft-delete una cuenta, o se conserva por razones de auditoría (igual que se conserva `bank_account_versions`)? Recomendación: conservarlo mientras exista la fila de `bank_account_versions` que lo referencia en su snapshot (igual criterio que ya se aplicó al historial), y no borrarlo automáticamente al desactivar — solo borrar el recurso *anterior* en un reemplazo explícito (amenaza #8) | Bajo si se documenta la política, sea cual sea |
| 14 | Logs con datos sensibles completos | Logs de error/info del pipeline de carga capturan URLs firmadas, `public_id`, o metadatos bancarios en texto plano | Medio | Media si no se es explícito | `logInfo`/`logError` ya se usan en todo `bank-account.service.ts` sin incluir el número de cuenta completo hoy (solo `id`, `name`, `bankName`) — buen precedente | Ninguna regla explícita para no loguear `qrCodeUrl` completo o snapshots completos de `previousSnapshot`/`newSnapshot` | **PROPUESTO**: seguir el mismo patrón ya usado (loguear solo IDs y nombres, nunca el snapshot completo ni la URL del QR) en cualquier log nuevo del flujo de carga | Bajo si se mantiene la disciplina ya existente |
| 15 | Pérdida de trazabilidad al reemplazar/retirar QR | Un reemplazo o retiro de QR no queda registrado con el detalle suficiente para auditoría | Alto para investigaciones futuras | Baja — `bank_account_versions` ya captura `qrCodeUrl` dentro de cada snapshot automáticamente porque es parte de `BankAccountSnapshot` (**CONFIRMADO**, §2.1) | Ya cubierto en gran parte por el trabajo de FASE anterior | Ninguno adicional identificado, salvo el `public_id` de Cloudinary no queda en el snapshot (solo la URL) | **PROPUESTO**: opcionalmente registrar el `public_id` en `changeNote` del version row para facilitar limpieza manual futura si `extractPublicId()` falla sobre la URL guardada | Bajo — ya bien cubierto por diseño existente |
| 16 | Condición de carrera en cambios sensibles concurrentes (TOCTOU) | Dos solicitudes de cambio sensible a la misma cuenta casi simultáneas (mismo admin en dos pestañas, o futuro segundo admin) | Bajo hoy (1 solo admin activo), medio si se habilita Opción A en el futuro | Baja hoy | Transacciones Sequelize por operación individual | No hay bloqueo optimista/versión de fila (`updatedAt`/`version` check) que impida que un "before" mostrado en el modal de confirmación ya esté desactualizado al momento de aplicar el cambio | **PROPUESTO**: al aplicar el cambio confirmado, releer la cuenta dentro de la misma transacción y comparar su estado actual contra el "before" que el admin confirmó; si difiere, rechazar con un error explícito ("el estado cambió desde que revisaste este cambio, vuelve a intentarlo") en vez de sobrescribir ciegamente | Bajo si se implementa; aceptable como riesgo residual documentado si no, dado que hoy solo hay 1 admin |
| 17 | URL externa arbitraria en vez de archivo subido | Si en algún momento se permitiera pasar `qrCodeUrl` como texto libre (URL) en vez de forzar upload de archivo | Alto — un admin comprometido podría apuntar el QR a cualquier imagen/servicio externo sin pasar por ninguna validación de tipo/contenido | N/A si se bloquea por diseño | El precedente de comprobantes de transferencia ya bloquea esto explícitamente (`transfer-management.processor.ts:372-374`: rechaza `transferReceiptUrl` como string, exige archivo) | Nada específico para QR todavía porque no existe el endpoint | **PROPUESTO**: replicar exactamente el mismo bloqueo — `qrCodeUrl` nunca se acepta como string libre en el input del admin; solo se deriva internamente del resultado de `cloudinaryService.uploadImage()` | Ninguno si se sigue el precedente ya validado en el propio código |

---

## 5. Diseño propuesto — principios rectores (ya aprobados, reafirmados aquí)

1. El QR nunca es la única fuente de información — siempre acompañado de banco, tipo de cuenta, titular, número de cuenta e instrucciones en texto.
2. No se asume que se puede verificar automáticamente que el QR corresponde a la cuenta declarada — no hay forma pública confiable de decodificar y validar formatos QR bancarios ecuatorianos/regionales de forma universal. Si en una fase posterior se investigan formatos específicos (p. ej. QR interbancario), deberá hacerse citando fuentes oficiales y fecha, separando hechos de inferencias — **no se ha hecho esa investigación en esta fase** (PENDIENTE DE DECISIÓN si se quiere abordar a futuro, fuera de alcance de esta fase).
3. Cambios sensibles = `accountNumber`, `identificationNumber`, `qrCodeUrl` → Opción B reforzada.
4. El schema (`bank_account_versions` con `requested_by_admin_id`/`resolved_by_admin_id`) ya soporta Opción A sin nueva migración — reafirmado en §2.1.

---

## 6. Cambios de schema (si hacen falta)

**Ninguna migración estructural nueva es necesaria** (**CONFIRMADO** por diseño ya vigente): `qr_code_url` ya existe en `bank_accounts`, y `bank_account_versions` ya captura el campo dentro de sus snapshots JSONB. Lo único **PROPUESTO** y opcional:

- Añadir un índice o no — no aplica, es un campo de bajo volumen de consulta directa.
- Opcional: aprovechar la columna `change_note` (ya existe en `bank_account_versions`, ver [migración](../../expastore-backend/src/database/migrations/20260801000001-create-bank-account-versions.js)) para guardar el `public_id` de Cloudinary del QR nuevo/anterior en cada versión relacionada con QR, facilitando limpieza manual si `extractPublicId()` falla. Esto es un uso del campo existente, no una migración nueva.

---

## 7. Cambios de backend por capa (diseño, no implementado)

- **`domain/bank-account-management.port.ts`**: añadir `qrCodeUrl?: unknown` a `UpdateBankAccountInput` (nunca a `CreateBankAccountInput` directamente como string — ver amenaza #17; en `create()` tampoco se acepta hoy y no se propone habilitarlo ahí, el QR se asocia siempre como un paso posterior de "editar cuenta", nunca en el alta inicial, para mantener el flujo de confirmación simple).
- **`infrastructure/bank-account-management.adapter.ts`**: el `update()` seguiría *sin* aceptar `qrCodeUrl` como parte del body JSON — en su lugar, un endpoint dedicado (ver abajo) recibe el archivo, lo sube, y pasa la URL resultante internamente al servicio.
- **`bank-account.service.ts`**: nuevo método explícito, p. ej. `replaceQrCode(id, qrCodeUrl, actorAdminId)`, que reutiliza el mismo patrón transaccional que `update()` (snapshot antes/después, `recordVersion` con `changeType` — **PROPUESTO**: añadir un nuevo valor de enum `BankAccountVersionChangeType.QR_UPDATE` o reutilizar `UPDATE`; se recomienda un valor específico para que el historial sea legible sin inspeccionar el diff de snapshots).
- **Controller/rutas nuevas** (PROPUESTO):
  - `POST /admin/payments/bank-accounts/:id/qr-code` (multipart, campo `qrCode`) — sube y **propone** el cambio (no lo aplica todavía si se implementa el flujo de confirmación de dos pasos de §11).
  - `DELETE /admin/payments/bank-accounts/:id/qr-code` — retira el QR (pone `qrCodeUrl: null`), mismo nivel de sensibilidad.
  - Ambas protegidas con `requirePrivilegedAdmin` + el guard de Opción B reforzada descrito en §11.
- **Middleware de subida**: instancia dedicada vía `createMemoryUpload({allowedMimeTypes: ['image/png','image/jpeg','image/webp'], fileSize: 2*1024*1024, files: 1})` + `createUploadValidationMiddleware({allowedMimeTypes: ['image/png','image/jpeg','image/webp']})` — límite de 2MB propuesto (más ajustado que el default de 5MB, un QR no necesita más).

---

## 8. Cambios de frontend (diseño, no implementado)

- **Admin** ([BankAccountsManager.tsx](../../expastore-frontend/src/pages/admin/transfers/BankAccountsManager.tsx)): nueva sección "Código QR" dentro de la tarjeta de cada cuenta (junto al historial ya existente) con: preview de imagen si existe, botón "Subir/Reemplazar QR", botón "Retirar QR", y el modal de confirmación reforzada de §11 antes de aplicar.
- **Comprador** ([BankTransferInstructions.tsx](../../expastore-frontend/src/components/payment/BankTransferInstructions.tsx)): renderizar la imagen del QR **solo si `qrCodeUrl` está presente** en el DTO público (§9), con fallback explícito si la imagen falla en cargar (`onError`), y sin bloquear el flujo de pago si no hay QR — el comprador siempre puede seguir con los datos de texto.

---

## 9. Contratos de API propuestos

**Hallazgo base (CONFIRMADO, ya citado en §2.4):** hoy `GET /payments/bank-accounts/active` devuelve el mismo `BankAccountDto` completo que usa el admin — sin distinción de audiencia.

**PROPUESTO — `PublicBankAccountDto`** (nuevo, solo para el endpoint de comprador):

```ts
interface PublicBankAccountDto {
  id: string;
  bankName: string;
  accountType: 'savings' | 'checking';
  accountNumber: string;       // el checkout actual ya expone el numero completo al comprador autenticado (precedente existente, no se cambia aqui)
  holderName: string;
  instructions?: string;
  qrCodeUrl?: string;           // nuevo
  isDefault: boolean;
}
```

Excluye explícitamente: `identificationNumber`/`routingNumber` (salvo que confirmes una necesidad legal/funcional — hoy se expone y es un hallazgo ya documentado como backlog separado, no se resuelve en esta fase salvo que lo pidas), `requestedByAdminId`/`resolvedByAdminId`, historial de versiones, `public_id`/metadata de Cloudinary, timestamps internos, cuentas inactivas (ya excluidas por el filtro `isActive` existente), y cualquier cuenta con `status` de versión distinto de `confirmed` si se implementa Opción A en el futuro.

**Sobre la URL del QR en sí (PENDIENTE DE DECISIÓN, con recomendación):**
- Opción 1 — URL pública transformada de Cloudinary directa: más simple, sin costo de mantenimiento, pero el recurso queda accesible indefinidamente por cualquiera con el link (mismo nivel de exposición que ya tienen las imágenes de producto hoy).
- Opción 2 — URL firmada con expiración: más segura, pero requiere regenerar el link cada vez que expira y complica el cacheo del comprador.
- Opción 3 — endpoint proxy controlado: máximo control, pero es la opción más compleja de implementar y mantener.
- **Recomendación**: Opción 1 (URL pública directa de Cloudinary), igual que ya se hace con imágenes de producto (`uploadImage` para catálogo) — es el patrón ya validado en el resto del sistema, y el QR en sí no es más sensible que la imagen de un producto una vez que la cuenta está activa y visible en checkout (la sensibilidad real está en *quién puede reemplazarlo*, no en que la imagen sea pública). La firma/expiración tiene sentido para documentos privados (como ya se hace con `uploadPrivateDocument` para productos digitales), no para un QR de pago que es inherentemente público mientras la cuenta esté activa.

---

## 10. Estados y transiciones de `bank_account_versions` (relevante para QR)

Sin cambios al enum de `status` (`pending`/`confirmed`/`rejected`/`superseded`) — ya soporta Opción A. Para QR específicamente, **PROPUESTO**:
- Alta de QR nuevo → version row con `changeType` dedicado (ver §7), `status: confirmed` (Opción B reforzada resuelve en el mismo paso, igual que hoy).
- Reemplazo → mismo patrón, `previousSnapshot.qrCodeUrl` queda como evidencia del QR anterior incluso después de borrarlo de Cloudinary (la URL queda en el historial aunque el recurso ya no exista — es evidencia de auditoría, no un link funcional garantizado a futuro).
- Retiro (`qrCodeUrl: null`) → mismo patrón que un `update()` normal.

---

## 11. Flujo de reautenticación/2FA — inspección real y diseño

### 11.1 Lo que existe realmente (CONFIRMADO, inspeccionado línea por línea)

- **2FA real**: [twoFactor.middleware.ts](../../expastore-backend/src/middlewares/twoFactor.middleware.ts) — `requireAdminTwoFactor` verifica `authSession.twoFactorVerifiedAt`. Es un **flag booleano por sesión**, seteado una vez cuando el admin completa el challenge de código-por-email al iniciar sesión (`twoFactorMethod: 'email'` es el único método soportado hoy, según [authSession.model.ts:17](../../expastore-backend/src/modules/sessions/authSession.model.ts:17)). Una vez `twoFactorVerifiedAt` tiene valor, **queda verificado para el resto de la sesión** — no hay expiración ni re-chequeo por acción.
- **`requireSuperAdmin`** ([authorization.middleware.ts:40-55](../../expastore-backend/src/middlewares/authorization.middleware.ts:40)): es un **chequeo de rol estático** (`role === 'admin' && adminRole === 'super_admin'`), no una prueba de autenticación reciente. Es el mismo mecanismo ya usado en `confirm-payment` ([admin-orders.routes.ts:33](../../expastore-backend/src/modules/admin/routes/admin-orders.routes.ts:33)), confirmado como el único precedente de "doble confirmación" existente en el código — y ese precedente **tampoco tiene reautenticación real**, solo el gate de rol.
- **Timeout de sesión** (`authenticateAdminWithTimeout`, [auth.middleware.ts:355](../../expastore-backend/src/middlewares/auth.middleware.ts:355)): sesión admin expira tras 15 minutos de inactividad — esto es un control de *duración de sesión*, no de *frescura de autenticación por acción*.

**Conclusión (CONFIRMADO): ExpaStore no tiene ningún mecanismo de reautenticación o step-up por acción.** No existe reingreso de contraseña, no existe un segundo código 2FA por transacción sensible, no existe "prueba reciente de autenticación" con ventana de tiempo. Lo que existe es: (a) rol super_admin estático, (b) 2FA verificado una vez por sesión, (c) sesión de vida corta (15 min de inactividad).

### 11.2 Diseño de Opción B reforzada — construido sobre primitivas reales

Dado que no existe step-up real, hay dos caminos honestos, y la elección es **PENDIENTE DE DECISIÓN**:

**Camino A — PROPUESTO (recomendado): reutilizar el mecanismo de código-por-email ya existente, aplicado por acción.**
El sistema ya sabe generar, hashear, expirar y verificar un código de un solo uso enviado por email (`twoFactorCodeHash`, `twoFactorCodeExpiresAt`, `twoFactorAttempts` en `AuthSession`). Se propone un mecanismo **paralelo y específico** (no reutilizar literalmente esas columnas de sesión, para no interferir con el login) que:
1. Al confirmar un cambio sensible en el modal admin, el backend genera un código de un solo uso, lo envía al email del admin autenticado (el mismo `user.email` ya verificado), y lo asocia al cambio propuesto (nueva tabla mínima o campo en el flujo pendiente de `bank_account_versions` con `status: pending`).
2. El admin debe ingresar ese código en la misma pantalla para que el backend aplique el cambio.
3. El backend valida el código igual que ya valida el 2FA de login (hash + expiración + intentos), y **solo entonces** ejecuta la transacción real.

Esto es una **dependencia nueva a implementar antes o junto con el QR** — no existe hoy, aunque reutiliza patrones (hash de código, expiración, límite de intentos) ya probados en `twoFactor.service.ts`.

**Camino B — PROPUESTO (alternativa más simple, menor garantía): confirmación de dos pasos sin reautenticación criptográfica.**
1. Modal 1: resumen before/after + preview del QR + advertencia explícita.
2. El admin escribe una frase de confirmación literal (p. ej. el nombre del banco) para habilitar el botón — patrón ya común en UIs destructivas (similar a "type DELETE to confirm").
3. Backend aplica el cambio protegido únicamente por `requireSuperAdmin` (rol) — **sin verificación criptográfica adicional**, apoyado en que hoy solo hay 1 admin real y el gate de rol ya es efectivo para ese caso.

**Recomendación explícita**: Camino A si quieres que "Opción B reforzada" sea una garantía real de backend (no solo UX); Camino B si aceptas que, con un solo admin activo, el rol+sesión+2FA-de-login ya presente es suficiente y prefieres no construir infraestructura nueva de códigos por email todavía. **Esta es tu decisión, no la tomo por ti.**

### 11.3 Pasos del flujo (aplica a ambos caminos, difiere el paso 4)

1. Admin propone el cambio (sube QR / edita campo sensible).
2. Backend valida el archivo (magic bytes, tamaño, tipo) y lo sube a Cloudinary — **todavía no toca `bank_accounts`**.
3. Frontend muestra: cuenta afectada, datos anteriores vs. nuevos, preview del QR, advertencia de "esto es una cuenta bancaria activa. Verifica cuidadosamente antes de confirmar."
4. Admin confirma → (Camino A: ingresa código enviado por email) / (Camino B: escribe frase de confirmación).
5. Backend re-verifica `requireSuperAdmin` + (Camino A: valida el código) en el propio endpoint de aplicación — **nunca confiar solo en que el frontend mostró el modal**; el backend debe exigir el mismo nivel de prueba, no solo aceptar un POST directo sin el paso 4 completado.
6. Se aplica el cambio transaccionalmente: `BankAccount.update()` + `recordVersion()` con `requestedByAdminId`/`resolvedByAdminId` (mismo admin hoy, campos ya listos para Opción A a futuro).
7. `logAdminAction()` registra la acción en el log administrativo genérico (ya existente, reutilizado).
8. Si hubo reemplazo de QR, se intenta borrar el recurso anterior de Cloudinary (best-effort, con log de huérfano si falla — §4 amenaza #9/#10).
9. Se informa el resultado al admin (éxito/error específico, nunca un genérico "algo salió mal").

---

## 12. Estrategia de almacenamiento y limpieza

- Carpeta Cloudinary dedicada `expastore/bank-account-qr` (sigue el patrón `expastore/{folder}` ya usado, ver [cloudinary.service.ts:38](../../expastore-backend/src/services/cloudinary.service.ts:38)).
- `public_id` nuevo en cada reemplazo (no reutilizar el mismo `public_id`) — necesario tanto para evitar el problema de caché (amenaza #12) como para conservar el recurso anterior como evidencia hasta que se borre explícitamente.
- Borrado del recurso anterior: **best-effort, después de confirmar la transacción de BD**, nunca antes (si se borra antes y la transacción falla, se pierde el QR válido sin necesidad).
- Recursos huérfanos (upload exitoso + fallo de transacción): logueados con `publicId` + `bankAccountId` + `actorAdminId` para revisión manual — no se propone un job de limpieza automática en esta fase (bajo volumen esperado).

---

## 13. Estrategia de auditoría

Dos mecanismos ya existentes, ambos reutilizados sin cambios estructurales:
1. `bank_account_versions` — snapshot completo antes/después, incluye `qrCodeUrl` automáticamente por ser parte de `BankAccountSnapshot`.
2. `admin_audit_logs` vía `logAdminAction()` — entrada de texto libre por acción, ya se invoca en el controller actual para el resto de mutaciones de cuenta bancaria; se propone extenderlo de la misma forma para las nuevas rutas de QR.

No se propone un tercer mecanismo de auditoría.

---

## 14. Plan de pruebas (diseño, no implementado)

- **Unitarias**: normalización/validación del servicio (`replaceQrCode` — antes/después de snapshot, rollback si falla la escritura de versión, igual patrón que los 8 tests ya existentes en `bank-account-versioning.test.ts`).
- **Integración**: endpoint de subida con archivo válido/ inválido (extensión-MIME inconsistente, archivo vacío, tamaño excedido, SVG rechazado).
- **Arquitectura**: verificar que el nuevo endpoint no rompe las reglas de `check-backend-architecture.ts` (dominio no importa `.model.ts`, etc. — mismo patrón ya seguido en el trabajo de auditoría previo).
- **Seguridad**: intento de aplicar el cambio sin completar el paso de confirmación (Camino A: sin código válido; ambos: sin rol `super_admin`) debe rechazarse en el backend, no solo ocultarse en el frontend.
- **Navegador**: subir QR, ver preview, confirmar, verificar que aparece en checkout del comprador (cuenta de prueba, no en cuentas reales) — **usar navegador externo**, no el navegador integrado (ver nota de esta sesión).
- **Rollback y fallos parciales**: simular fallo de Cloudinary tras validación exitosa (debe no tocar BD); simular fallo de escritura de versión tras upload exitoso (debe intentar compensar, y loguear si la compensación falla).

---

## 15. Plan de implementación por commits pequeños (propuesto, no ejecutado)

1. `feat(bank-accounts): add QR upload endpoint (file validation + Cloudinary, no sensitive-change gate yet)` — backend únicamente, sin exponer en frontend todavía.
2. `feat(bank-accounts): wire reinforced confirmation flow for sensitive field changes` — el mecanismo elegido en §11.2 (Camino A o B), aplicado a `accountNumber`/`identificationNumber`/`qrCodeUrl` juntos (ya que los 3 comparten el mismo nivel de sensibilidad, según decisión previa).
3. `feat(bank-accounts): admin QR upload/replace/remove UI` — frontend admin.
4. `feat(bank-accounts): public DTO for buyer-facing bank account endpoint` — separar `PublicBankAccountDto` del DTO admin.
5. `feat(bank-accounts): display QR in checkout bank transfer step` — frontend comprador.
6. Commit(s) de tests + verificaciones, como se hizo en la feature de historial before/after.

Cada commit debe pasar typecheck + `check:architecture` + suite completa antes de avanzar al siguiente, siguiendo el mismo estándar ya aplicado en esta sesión.

---

## 16. Criterios de aceptación

- Un admin puede subir/reemplazar/retirar un QR únicamente completando el flujo de confirmación reforzada elegido; el backend rechaza cualquier intento de aplicar el cambio sin ese paso, incluso si se llama al endpoint directamente.
- El comprador solo ve el QR (si existe) junto a los datos textuales completos, con advertencia de verificación, y el flujo de pago nunca depende de escanear el QR.
- El DTO público no expone `requestedByAdminId`/`resolvedByAdminId`/historial/metadata de Cloudinary.
- Todo cambio de QR queda en `bank_account_versions` con snapshot completo y actor real.
- Ningún archivo no-imagen (validado por magic bytes) puede subirse como QR.
- Un fallo de Cloudinary tras validación no dejar la cuenta en un estado a medio actualizar en BD.

---

## 17. Preguntas / decisiones pendientes

> **NOTA (2026-08-01, posterior): las 6 preguntas de esta sección ya fueron resueltas** en [2026-08-01-sensitive-change-authorization-final-design.md](2026-08-01-sensitive-change-authorization-final-design.md) (Camino A elegido, gate genérico desde el mismo commit para los tres campos, retención documentada, DTO público por allowlist excluyendo `identificationNumber`/`routingNumber`, sin decodificación del QR). Este documento (§1-16, modelo de amenazas, Cloudinary, frontend) **sigue vigente como referencia** — el documento final lo extiende, no lo reemplaza. Solo esta sección de preguntas quedó superada.

1. **PENDIENTE**: ¿Camino A (código por email por acción, mayor garantía, requiere construir algo nuevo) o Camino B (frase de confirmación, menor garantía, no requiere infraestructura nueva) para Opción B reforzada? Aplica no solo al QR sino a `accountNumber`/`identificationNumber` también, ya decidido como incluidos en el mismo gate.
2. **PENDIENTE**: ¿se aplica el gate reforzado retroactivamente a `accountNumber`/`identificationNumber` en el mismo commit que el QR, o el QR se implementa primero de forma aislada y el gate se generaliza después? (Recomendación: implementarlo genérico desde el inicio — es el mismo costo de diseño y evita un segundo commit de migración de flujo.)
3. **PENDIENTE**: ¿se corrige el gap de FASE 2 (desactivar la cuenta predeterminada sin protección) antes del QR, junto con él, o después? (Recomendación en FASE 2: antes, por ser una corrección acotada que el QR reutilizará indirectamente vía `update()`.)
4. **PENDIENTE**: política de retención del QR de una cuenta desactivada/eliminada (§4 amenaza #13) — ¿se conserva indefinidamente en Cloudinary o se define un borrado diferido?
5. **PENDIENTE**: ¿el DTO público (§9) se limita a esta fase del QR, o se aprovecha el mismo commit para retirar `identificationNumber`/`routingNumber` de la vista de comprador (hallazgo ya documentado en la auditoría de checkout, hasta ahora sin resolver por decisión explícita tuya de mantenerlo fuera de alcance)?
6. **PENDIENTE, menor**: ¿se decodifica el QR en el servidor solo para mostrárselo al propio admin como parte de la confirmación (amenaza #5, mitigación propuesta), o se considera innecesario dado que el admin ya vio la imagen que subió?

---

**No se ha implementado ningún código, migración, ni contrato público como parte de este documento.** Este archivo no está commiteado — queda en el working tree para tu revisión.
