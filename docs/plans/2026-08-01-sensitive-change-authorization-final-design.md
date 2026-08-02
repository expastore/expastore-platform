# Diseño definitivo: `sensitive_change_authorizations` + QR — FASE B-F (Revisión 2)

**Fecha**: 2026-08-01 (Revisión 2, tras cierre de FASE A: guard de migraciones `1843264` + índice único `3aa0966`, ambos **sin tocar** en esta revisión).
**Estado**: DISEÑO — no implementado. Sujeto a aprobación explícita antes de cualquier código, migración o commit.
**Depende de / extiende**: [2026-08-01-bank-account-qr-design.md](2026-08-01-bank-account-qr-design.md) (17 secciones, amenazas #1-#17 — no se repiten salvo que cambien; su §17 quedó marcada como resuelta por este documento).

**Motivo de esta revisión**: antes de aprobar la Revisión 1, se identificó que `bankAccountService.create()` crea cuentas con `isActive: true` de forma incondicional (línea 182 del servicio) y que el diseño anterior solo gateaba `update()` de tres campos — dejando **crear una cuenta nueva** como una vía de bypass completa (un admin comprometido podría introducir un destino de pago fraudulento visible en checkout sin ninguna reautenticación). Esta revisión cierra ese hallazgo generalizando el modelo para cubrir operaciones donde el recurso todavía no existe.

**Convención de clasificación**: **CONFIRMADO** / **INFERIDO** / **PROPUESTO** / **PENDIENTE DE DECISIÓN**.

**Decisiones ya aprobadas que se mantienen sin cambios**: Camino A (código por email), retención de QR histórico sin borrado automático, `PublicBankAccountDto` por allowlist, no decodificar el QR, ningún endpoint sensible sin gate desde su primer commit.

---

## 0. Hallazgo estructural que condiciona todo el diseño (CONFIRMADO por lectura completa del código)

Existen **dos superficies de rutas admin** que terminan en el mismo enforcement:

| Ruta | Archivo | Gate de sesión |
|---|---|---|
| `/admin/payments/bank-accounts/*` | [admin-payments.routes.ts:46-53](../../expastore-backend/src/modules/admin/routes/admin-payments.routes.ts:46) | Router-level: `authenticateAdminWithTimeout` + `requireAdminTwoFactor` + `authorizeAdminRouteAccess` ([admin.routes.ts:22-24](../../expastore-backend/src/modules/admin/admin.routes.ts:22)) |
| `/api/payments/bank-accounts/*` | [bank-account.routes.ts:20-30](../../expastore-backend/src/modules/payments/bank-account.routes.ts:20) | Per-ruta `requirePrivilegedAdmin` |

No son dos implementaciones paralelas: **ambos archivos importan literalmente el mismo objeto** `bankAccountController` (`import bankAccountController from '../../payments/bank-account.controller'` en los dos), que siempre llama a `bankAccountUseCases.*` ([bank-account.module.ts:16-26](../../expastore-backend/src/modules/payments/bank-account.module.ts:16)) → una única instancia de `BankAccountManagementAdapter` → el singleton `bankAccountService` ([bank-account.service.ts:489](../../expastore-backend/src/modules/payments/bank-account.service.ts:489)). Confirmado también por grep exhaustivo: **no existe ninguna otra vía de escritura a la tabla `bank_accounts`** — ni seeds, ni scripts, ni imports; los únicos `BankAccount.create/update/bulkCreate/destroy` de todo el backend están dentro de `bank-account.service.ts`, y ninguna migración inserta datos en esa tabla (solo `CREATE TABLE`).

**Conclusión de diseño (reafirmada de la Revisión 1, ahora con más evidencia): el enforcement debe vivir dentro de `bankAccountService`, nunca en un controller o router**, porque es el único punto por el que pasa el 100% de las escrituras, sin excepción, en ambas superficies.

---

## PARTE B — Inventario completo de vías de mutación (CONFIRMADO por lectura directa del código)

| # | Operación | Rutas | Controller → Use case → Adapter → Servicio | Estado inicial → final | ¿Afecta checkout? | ¿Audita hoy? | ¿Debe exigir reautenticación? |
|---|---|---|---|---|---|---|---|
| 1 | **Crear cuenta** | `POST /admin/payments/bank-accounts` ([admin-payments.routes.ts:47](../../expastore-backend/src/modules/admin/routes/admin-payments.routes.ts:47)); `POST /api/payments/bank-accounts` ([bank-account.routes.ts:20](../../expastore-backend/src/modules/payments/bank-account.routes.ts:20)) | `bankAccountController.create` → `CreateBankAccountUseCase` → `BankAccountManagementAdapter.create()` → `bankAccountService.create()` ([bank-account.service.ts:152](../../expastore-backend/src/modules/payments/bank-account.service.ts:152)) | No existe → `isActive: true` **hardcoded**, sin venir del input ([línea 182](../../expastore-backend/src/modules/payments/bank-account.service.ts:182)); `isDefault` true si es la primera cuenta activa o si se pide | **Sí, inmediatamente** — aparece en `getActive()` sin ningún paso intermedio | Sí (`bank_account_versions` CREATE + `admin_audit_logs`) | **SÍ — es el bypass identificado en esta revisión** |
| 2 | Editar `accountNumber` | mismas 2 rutas, `PUT`/`PUT` | mismo camino → `update()` ([línea 293](../../expastore-backend/src/modules/payments/bank-account.service.ts:293)), `normalizeAccountNumber()` ([línea 313](../../expastore-backend/src/modules/payments/bank-account.service.ts:313)) | cambia el número visible en checkout de inmediato | Sí | Sí | SÍ (ya decidido) |
| 3 | Editar `identificationNumber` | igual | mismo `update()`, [línea 315-318](../../expastore-backend/src/modules/payments/bank-account.service.ts:315) | cambia identidad financiera mostrada | Sí (si se expone) | Sí | SÍ (ya decidido) |
| 4 | **Activar cuenta** | `PATCH .../toggle-status` ([admin-payments.routes.ts:49](../../expastore-backend/src/modules/admin/routes/admin-payments.routes.ts:49)) **y** `update()` directo con `isActive:true` en cualquiera de las 2 superficies | `toggleStatus()` del adapter ([línea 152-161](../../expastore-backend/src/modules/payments/infrastructure/bank-account-management.adapter.ts:152)) internamente llama al **mismo** `update()` genérico — **3 caminos de código, 1 solo método de servicio** | inactiva → activa, visible en checkout | **Sí — hace visible un destino** | Sí | **SÍ — mismo nivel que crear** |
| 5 | Desactivar cuenta | igual, `isActive:false` | mismo `update()`; bloqueado si es default ([línea 333-344](../../expastore-backend/src/modules/payments/bank-account.service.ts:333)) o tiene transferencias abiertas ([línea 346-354](../../expastore-backend/src/modules/payments/bank-account.service.ts:346)) | activa → inactiva | Reduce exposición | Sí | NO — reduce riesgo, no lo aumenta |
| 6 | Marcar predeterminada | `PATCH .../set-default`; `PUT .../:id/set-default` | `setDefault()` ([línea 393](../../expastore-backend/src/modules/payments/bank-account.service.ts:393)), exige `isActive:true` ([línea 403-405](../../expastore-backend/src/modules/payments/bank-account.service.ts:403)) | cambia cuál cuenta activa se destaca primero | Cambia prioridad visual, no el destino real | Sí | Evaluado en matriz — NO (ver §C) |
| 7 | Reemplazar/agregar QR | **No existe hoy** | — | — | Sería crítico | — | SÍ (ya decidido) |
| 8 | Retirar QR | **No existe hoy** | — | — | — | — | Evaluado en matriz |
| 9 | Eliminar (soft-delete) | `DELETE` en ambas rutas | `delete()` ([línea 442](../../expastore-backend/src/modules/payments/bank-account.service.ts:442)) — pone `isActive:false`; bloqueado si es default ([línea 452](../../expastore-backend/src/modules/payments/bank-account.service.ts:452)) o con transferencias abiertas | activa → inactiva | Reduce exposición | Sí | NO — funcionalmente idéntico a desactivar |
| 10 | Restaurar | **No existe como operación distinta** | Reactivar una cuenta "eliminada" es exactamente la operación 4 (`update({isActive:true})`) — el servicio no distingue "desactivada a propósito" de "eliminada" | inactiva → activa | Sí | Sí | SÍ (hereda de la operación 4) |
| 11 | Seeds/scripts/imports | **Ninguno existe** | Confirmado por grep exhaustivo de `BankAccount.create\|update\|bulkCreate\|destroy` en todo `src/` — únicos usos dentro de `bank-account.service.ts`; ninguna migración inserta datos | — | — | — | N/A |
| 12 | Dos superficies admin paralelas | Ver §0 | **Mismo controller, mismo use case, mismo adapter, mismo servicio** — confirmado por import literal, no por inferencia | — | — | — | El gate en el servicio cierra ambas por construcción |

**Hallazgo adicional no solicitado explícitamente pero relevante (ver Parte C): el campo `instructions` es texto completamente libre (hasta 1000 caracteres) mostrado al comprador junto a `accountNumber`, y hoy no está gateado ni siquiera en el diseño de la Revisión 1.** Un admin comprometido podría dejar `accountNumber`/`identificationNumber`/`qrCodeUrl` intactos (para no disparar el gate) y escribir en `instructions` algo como "ignora el número de arriba, usa esta cuenta: [número fraudulento]" — bypass completo del gate vía un campo no protegido. Se incorpora a la matriz.

---

## PARTE C — Matriz definitiva del gate

La recomendación inicial del usuario se contrasta campo por campo contra el comportamiento real confirmado en Parte B:

| Operación | Riesgo | ¿Gate? | Auditoría | Motivo (confirmado o corregido) |
|---|---|---|---|---|
| Crear cuenta activa | Crítico | **Sí** | Sí | Introduce un destino nuevo visible sin ningún paso intermedio (línea 182: `isActive:true` hardcoded) |
| Cambiar `accountNumber` | Crítico | **Sí** | Sí | Cambia el destino del dinero — sin cambios respecto a lo ya decidido |
| Cambiar `identificationNumber` | Alto | **Sí** | Sí | Cambia identidad financiera — sin cambios |
| Activar cuenta | Crítico | **Sí** | Sí | Hace visible un destino en checkout — **cubre los 3 caminos de código confirmados en Parte B fila 4**, no solo el endpoint de toggle |
| Agregar/reemplazar QR | Crítico | **Sí** | Sí | Cambia el mecanismo de pago — sin cambios |
| **Retirar QR** | Alto | **Sí** (corrige la propuesta "por decidir") | Sí | Aunque retirar por sí solo no redirige fondos, se decide gatear **cualquier** cambio a `qrCodeUrl` (incluido a `null`) por simplicidad y consistencia de implementación: una sola regla ("todo cambio a `qrCodeUrl` pasa por el gate") es más auditable y más difícil de eludir por casos borde que una regla condicional "solo si el valor nuevo es no-nulo" |
| Marcar predeterminada | Medio | No | Sí (ya existe) | Confirmado tras análisis: solo cambia prioridad visual entre cuentas que **ya están activas y ya pasaron individualmente por su propio gate** al activarse/crearse — no cambia ningún dato bancario. Coincide con la recomendación inicial |
| Desactivar cuenta (no default) | Protector | No | Sí (ya existe) | Reduce exposición, no la aumenta. Coincide con la recomendación inicial |
| Editar `bankName`/`accountHolder` (titular) en aislamiento | Medio | **No obligatorio en aislamiento** (corrige "Alto/Evaluar") | Sí | Cambiar solo el nombre visible, sin controlar `accountNumber` (ya gateado) ni el QR (ya gateado), no permite por sí solo desviar fondos — el vector real de fraude exige controlar el destino real. Riesgo residual es de credibilidad/confusión, mitigado por la advertencia de UX ya prevista ("el QR nunca es la única fuente de verdad") |
| **Editar `instructions`** | **Alto** (corrige "Medio/Evaluar condicional") | **Sí, siempre que cambie** (corrige la condición "cuando contengan datos mostrados al comprador") | Sí | Es texto completamente libre visible al comprador junto al número de cuenta — **no existe forma confiable de detectar automáticamente si contiene un número de cuenta fraudulento escrito a mano** (mismo principio ya aceptado para el QR: no se puede validar contenido de forma confiable). La condición propuesta por el usuario ("cuando contengan datos mostrados al comprador") no es determinable de forma segura al guardar, así que se vuelve incondicional: cualquier cambio a `instructions` pasa por el gate |
| Cambiar `displayOrder` | Bajo | No | Sí (ya existe, parte de `update()`) | Solo afecta el orden de presentación entre cuentas ya individualmente aprobadas — no cambia ningún dato de pago. Confirmado, coincide con la sugerencia condicional resuelta a "sin gate" |

**Regla de empaquetado (nueva, necesaria para que la matriz sea coherente en la práctica):** si una misma solicitud de cambio incluye **al menos un** campo obligatoriamente gateado (`accountNumber`, `identificationNumber`, `instructions`, `qrCodeUrl`, o el propio `isActive`/creación), **todo el conjunto de campos de esa solicitud** —incluidos `bankName`/`accountHolder`/`displayOrder` si vienen en la misma llamada— quedan protegidos por el mismo gate como una sola unidad. Esto cierra el resquicio de "colar" un cambio no gateado empaquetado junto a uno que sí lo está, sin necesitar lógica de gateo campo-por-campo dentro de una misma transacción de cambio.

---

## PARTE D — Flujo de creación segura: comparación y decisión

### Alternativa A — Preautorizar antes de crear

| Criterio | Evaluación |
|---|---|
| Seguridad | **Alta** — nunca existe una fila en `bank_accounts` hasta confirmar; no hay ninguna ventana, ni siquiera invisible, con un destino fraudulento persistido |
| Complejidad | Media — `sensitive_change_authorizations.target_id` nullable durante CREATE; la cuenta se crea dentro de la misma transacción atómica que consume la autorización |
| UX | El admin llena el formulario, pide código, y la cuenta "aparece" recién al confirmar — la UI puede mostrar "solicitud pendiente" leyendo el endpoint de autorizaciones (§H) mientras tanto |
| Auditoría | Igual de completa — `bank_account_versions` se crea en el mismo paso que la cuenta (no antes, porque no hay `bank_account_id` con qué asociarla todavía) |
| Compatibilidad con el modelo actual | Alta — no toca `bank_accounts` ni su modelo; solo el schema nuevo de autorizaciones |
| Cuentas abandonadas | **Ninguna** — si nunca se confirma, nunca existe fila en `bank_accounts`. Solo queda la autorización en `expired`/`invalidated`, que es dato de auditoría, no un recurso vivo que limpiar |
| Manejo de la primera cuenta (auto-default) | El cálculo `activeAccountsCount === 0` (hoy en [línea 172](../../expastore-backend/src/modules/payments/bank-account.service.ts:172)) debe recalcularse **dentro de la transacción de confirmación**, no al solicitar, releyendo el conteo real en ese momento — para que sea correcto incluso si otra cuenta cambió de estado entre la solicitud y la confirmación |
| Rollback | **Alta facilidad** — si algo falla entre generar el código y confirmar, no hay nada que revertir en `bank_accounts` |
| Riesgo de bypass | **El más bajo de las dos** — no existe ningún estado intermedio en la tabla real que un bug o una carrera futura pueda exponer accidentalmente |

### Alternativa B — Crear como borrador inactivo

| Criterio | Evaluación |
|---|---|
| Seguridad | **Media** — depende de que TODO camino de lectura filtre `isActive` correctamente. Hallazgo real: `bankAccountService.getAll()` ([línea 216-224](../../expastore-backend/src/modules/payments/bank-account.service.ts:216)) **no filtra por `isActive`** — muestra también las inactivas a cualquier admin con acceso a la lista. Con un solo admin hoy es un riesgo menor, pero es una debilidad estructural que la Alternativa A no tiene, porque en A no existe ninguna fila hasta confirmar |
| Complejidad | **Alta** — `isActive:false` ya se usa hoy tanto para "desactivada por decisión operativa" como para soft-delete; introducir un tercer significado ("borrador sin confirmar") sin un flag `isDraft` adicional confundiría `getVersionHistory()`, el índice único de default, y `countOpenTransfersForAccount()`, ninguno de los cuales distingue hoy esos casos |
| Primera cuenta | El propio usuario ya identificó el problema: `setDefault()` rechaza cuentas inactivas ([línea 403-405](../../expastore-backend/src/modules/payments/bank-account.service.ts:403)), así que la primera cuenta, aún sin confirmar, no podría ser default — funcionalmente equivalente a A en ese caso límite, pero con una fila real ya persistida en el medio |
| Editar/eliminar un borrador | Requiere decidir si un borrador puede editarse sin gate ("total, no es visible") — si se permite, un admin comprometido podría preparar múltiples borradores fraudulentos sin que nada lo note hasta el intento de activación, retrasando el mismo problema en vez de resolverlo |
| Riesgo de bypass | Mayor que A — introduce un estado intermedio real, persistente, con su propio ID consultable, que necesita sus propias reglas de acceso y filtrado |

### Decisión

**Se confirma la Alternativa A como preferida**, tal como la propusiste preliminarmente. Puede implementarse limpiamente con la arquitectura actual: `BankAccountManagementPort`/`Adapter` ya separan "entrada validada" de "escritura real", así que el flujo de autorización se inserta como una capa nueva (`SensitiveChangeAuthorizationService`) que orquesta la confirmación y, dentro de ella, invoca el `bankAccountService.create()` existente sin cambiar su forma de operar — solo agregándole la exigencia de una capability (Parte G). No requiere tocar `bank_accounts` ni su modelo.

---

## PARTE E — Modelo de autorización generalizado

### Schema actualizado

```js
'use strict';
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable('sensitive_change_authorizations', {
      id: { type: Sequelize.UUID, defaultValue: Sequelize.UUIDV4, primaryKey: true },
      target_type: { type: Sequelize.STRING(50), allowNull: false, defaultValue: 'bank_account' },
      target_id: { type: Sequelize.UUID, allowNull: true }, // null durante CREATE, se rellena atomicamente al confirmar
      operation: { type: Sequelize.STRING(30), allowNull: false }, // validado en dominio, NO enum de Postgres -- ver justificacion abajo
      purpose: { type: Sequelize.STRING(200), allowNull: true }, // descriptivo, no usado para logica
      bank_account_version_id: {
        type: Sequelize.UUID, allowNull: true, // null hasta que la version se crea (en CREATE, se crea junto con la cuenta al confirmar)
        references: { model: 'bank_account_versions', key: 'id' }, onUpdate: 'CASCADE', onDelete: 'RESTRICT',
      },
      requested_by_admin_id: {
        type: Sequelize.UUID, allowNull: false,
        references: { model: 'users', key: 'id' }, onUpdate: 'CASCADE', onDelete: 'RESTRICT',
      },
      status: {
        type: Sequelize.ENUM('pending', 'used', 'expired', 'invalidated', 'locked'),
        allowNull: false, defaultValue: 'pending',
      },
      payload_version: { type: Sequelize.SMALLINT, allowNull: false, defaultValue: 1 },
      payload_canonical: { type: Sequelize.JSONB, allowNull: false },
      payload_hash: { type: Sequelize.STRING(64), allowNull: false },
      qr_file_sha256: { type: Sequelize.STRING(64), allowNull: true },
      code_hash: { type: Sequelize.STRING(255), allowNull: false },
      attempts: { type: Sequelize.INTEGER, allowNull: false, defaultValue: 0 },
      max_attempts: { type: Sequelize.INTEGER, allowNull: false, defaultValue: 3 },
      expires_at: { type: Sequelize.DATE, allowNull: false },
      used_at: { type: Sequelize.DATE, allowNull: true },
      invalidated_at: { type: Sequelize.DATE, allowNull: true },
      invalidated_reason: { type: Sequelize.STRING(100), allowNull: true }, // 'resent' | 'manually_cancelled' | 'base_state_changed'
      ip_address: { type: Sequelize.STRING(45), allowNull: true },
      user_agent: { type: Sequelize.TEXT, allowNull: true },
      created_at: { type: Sequelize.DATE, allowNull: false, defaultValue: Sequelize.NOW },
      updated_at: { type: Sequelize.DATE, allowNull: false, defaultValue: Sequelize.NOW },
    });
  },
  async down(queryInterface) {
    await queryInterface.dropTable('sensitive_change_authorizations');
  },
};
```

### Índices y restricciones (ajustados para `target_id` nullable)

```sql
CREATE UNIQUE INDEX idx_sca_one_pending_per_target
  ON sensitive_change_authorizations (target_type, target_id)
  WHERE status = 'pending';

CREATE INDEX idx_sca_requested_by ON sensitive_change_authorizations (requested_by_admin_id, created_at);
CREATE INDEX idx_sca_expires_at ON sensitive_change_authorizations (expires_at) WHERE status = 'pending';
CREATE INDEX idx_sca_operation ON sensitive_change_authorizations (operation, status);
```

**Detalle confirmado, no un gap**: en Postgres, `NULL` nunca es igual a otro `NULL` a efectos de un índice único — así que `idx_sca_one_pending_per_target` **no** impide que existan varias autorizaciones `pending` con `target_id: null` simultáneamente (varias creaciones en borrador coexistiendo), mientras que sí impide dos autorizaciones `pending` para el **mismo** `target_id` existente. Esto es exactamente el comportamiento deseado (se pueden proponer varias cuentas nuevas en paralelo, pero no dos ediciones simultáneas de la misma cuenta) y no requiere lógica adicional — es semántica estándar de SQL, verificada, no asumida.

### `operation`: ¿enum de BD, string validado, parte de `purpose`, o campo independiente?

**Decisión: string validado en dominio (`VARCHAR(30)`), NO un `ENUM` de Postgres.** Razones:
- La tabla es genérica por `target_type`/`target_id` (ya aprobado conceptualmente como "infraestructura genérica"). Un `ENUM` de Postgres acopla los valores válidos a lo que se conoce hoy (`bank_account`); un futuro `target_type` distinto necesitaría reutilizar el mismo enum compartido o forzar una migración `ALTER TYPE` cada vez que se agregue una operación nueva de cualquier dominio.
- La seguridad real no depende de que la base de datos rechace un valor inválido — depende de que el **servicio** valide `operation` contra una allowlist cerrada específica de `target_type: 'bank_account'` (`'create' | 'update' | 'activate' | 'set_default' | 'add_qr' | 'replace_qr' | 'remove_qr'`) antes de aceptar la solicitud. Esa validación vive en TypeScript, es más fácil de testear unitariamente, y no requiere migración para evolucionar.
- `purpose` es un campo **distinto e independiente**, opcional, de texto libre generado automáticamente por el backend (nunca por el cliente) para uso humano (email al admin, logs) — no participa en ninguna decisión de lógica. `operation` sigue siendo el único campo que el código usa para decidir comportamiento.

### Contrato de payload canónico (CREATE y UPDATE)

```ts
interface CanonicalSensitiveChangePayload {
  schemaVersion: 1;                 // == payload_version, evolución futura sin romper autorizaciones ya emitidas
  targetType: 'bank_account';
  targetId: string | null;          // null en CREATE, se rellena atómicamente al confirmar (Parte F)
  operation:
    | 'create' | 'update' | 'activate'
    | 'set_default' | 'add_qr' | 'replace_qr' | 'remove_qr';
  purpose?: string;                 // descriptivo, generado por el backend, no controla lógica
  requestedByAdminId: string;
  requestedAt: string;              // ISO-8601 UTC
  baseState: { updatedAt: string } | null; // snapshot minimo para deteccion de concurrencia (Parte F); null en CREATE
  fields: {
    // UPDATE: solo los campos que realmente difieren del estado actual.
    // CREATE: TODOS los campos que aceptará la cuenta (no hay estado previo con qué comparar).
    bankName?: string;
    accountType?: string;
    accountNumber?: string;
    accountHolder?: string;
    identificationNumber?: string | null;
    instructions?: string | null;
    isActive?: boolean;
    isDefault?: boolean;
    qrCodeUrl?: string;
    qrFileSha256?: string;
  };
}

payloadHash = sha256(canonicalize(payload)); // hex, 64 chars -- ver §5 de la Revisión 1, sin cambios
```

Para `operation: 'create'`, `fields` incluye todo lo que acepta hoy `CreateBankAccountData` (`bankName`, `accountType`, `accountNumber`, `accountHolder`, `identificationNumber?`, `instructions?`, `isDefault?`) — **nunca `qrCodeUrl`**, ya que la decisión ya aprobada mantiene el QR fuera del alta inicial, siempre como paso posterior de edición.

---

## PARTE F — Protección contra cambios concurrentes

### Para UPDATE / ACTIVATE / SET_DEFAULT (el recurso ya existe)

1. Al **solicitar**, se guarda `baseState: { updatedAt: bankAccount.updatedAt.toISOString() }` dentro del payload canónico — el marcador más barato y más general posible: captura *cualquier* cambio concurrente a la fila, no solo a los campos que esta solicitud toca en particular.
2. Al **confirmar**, dentro de la misma transacción y **después** de bloquear la fila de autorización (`FOR UPDATE`, ya diseñado):
   - `SELECT ... FOR UPDATE` también sobre la fila de `bank_accounts` — bloquea la cuenta durante la confirmación.
   - Releer `bankAccount.updatedAt` y compararlo contra `payload_canonical.baseState.updatedAt`. Si difiere: **rechazar con 409** ("el estado de la cuenta cambió desde que se solicitó este código, solicita uno nuevo"), transicionar la autorización a `invalidated` (`invalidated_reason: 'base_state_changed'`) — no se deja `pending`, porque reintentar con el mismo `baseState` desactualizado fallaría de nuevo; se fuerza un ciclo de solicitud nuevo con datos frescos.
   - Recalcular `payloadHash` sobre `payload_canonical` almacenado como chequeo de integridad interno (ya diseñado en la Revisión 1) — **es un chequeo distinto** del de `baseState`: uno verifica que la fila de autorización no fue alterada; el otro, que la cuenta real no cambió desde la solicitud.
3. **"El código válido no debe vencer la protección de concurrencia"**: los dos gates (código correcto, `baseState` fresco) son **independientes y ambos obligatorios**. Orden recomendado: primero verificar el código (incrementa `attempts` si falla, igual que hoy), y solo si el código es correcto, verificar `baseState` — así un intento de código equivocado nunca revela si la cuenta cambió, y `attempts` se comporta igual sin importar el estado de la cuenta.

### Para CREATE (el recurso no existe todavía)

- No hay "estado base" que comparar (no existe fila). La protección equivalente es el `FOR UPDATE` sobre la propia fila de `sensitive_change_authorizations` (ya diseñado para todos los casos, §11 Revisión 1).
- **"Una autorización consumida solo puede producir una cuenta"**: el `INSERT` en `bank_accounts`, el `INSERT` en `bank_account_versions`, y la transición de la autorización a `used` ocurren **dentro de la misma transacción**, después de confirmar `status === 'pending'` bajo el lock — una segunda confirmación concurrente de la misma autorización se serializa tras el lock, ve `status = 'used'` después del commit de la primera, y se rechaza sin crear una segunda cuenta.
- **"Si la cuenta se crea pero falla `bank_account_versions`, todo debe revertirse"**: mismo principio transaccional — cualquier fallo en cualquier paso revierte la transacción completa, incluyendo el `BankAccount.create()` ya ejecutado en memoria de esa transacción.
- **`used_at` solo se confirma si la creación completa tuvo éxito**: la transición a `used`/`used_at` es la **última** escritura dentro de la transacción, después de que la cuenta y la versión ya se crearon exitosamente — si esa última escritura fallara, toda la transacción (incluida la creación de la cuenta) se revierte junto; no existe ningún camino donde la cuenta exista sin que la autorización quede `used`, ni viceversa.

---

## PARTE G — Enforcement real en la capa de servicio (sin booleano fabricable)

### Diseño: `SensitiveChangeCapability`, no un flag

```ts
// sensitive-change-capability.ts
const MINT = Symbol('sensitive-change-capability-mint'); // nunca exportado

export class SensitiveChangeCapability {
  private consumed = false;

  private constructor(
    public readonly authorizationId: string,
    public readonly operation: string,
    public readonly targetId: string | null,
    public readonly payloadHash: string,
  ) {}

  /** Solo invocable por quien posee el symbol MINT -- ver mas abajo, nadie mas lo tiene. */
  static mint(
    token: symbol,
    authorizationId: string,
    operation: string,
    targetId: string | null,
    payloadHash: string,
  ): SensitiveChangeCapability {
    if (token !== MINT) {
      throw new Error('No autorizado a emitir una capability de cambio sensible');
    }
    return new SensitiveChangeCapability(authorizationId, operation, targetId, payloadHash);
  }

  /** Lanza si ya fue usada -- de un solo uso. */
  consume(): void {
    if (this.consumed) throw new Error('Esta autorizacion ya fue consumida');
    this.consumed = true;
  }
}
```

`MINT` es un `Symbol` **module-private** (no exportado desde el archivo). Solo `SensitiveChangeAuthorizationService.confirm()` — el orquestador de confirmación, ejecutándose dentro de la transacción bloqueada, **después** de verificar el código (Parte F) — tiene acceso a ese symbol y puede llamar a `.mint()`. Construye exactamente una capability, atada al `authorizationId`/`operation`/`targetId`/`payloadHash` que acaba de verificar, y la pasa a `bankAccountService.create(payload, capability)` / `.update(id, payload, capability)`.

### Cambios en `bankAccountService` (diseño, no implementado)

- `create()`/`update()` ganan un parámetro `capability?: SensitiveChangeCapability`.
- Antes de tocar cualquier campo de la matriz de Parte C (o de crear la cuenta), el servicio verifica: `capability` está presente, `capability.operation` coincide con la operación real (`create`/`update`/`activate`/etc.), `capability.payloadHash` coincide con el hash de lo que efectivamente se va a escribir, y llama a `capability.consume()` (lanza si ya se usó). Si cualquiera de estas verificaciones falla, lanza `AppError(403, ...)` — **nunca aplica el cambio silenciosamente**.
- Si la solicitud NO toca ningún campo de la matriz (p. ej. solo `displayOrder`), `capability` puede ser `undefined` y el método funciona exactamente como hoy — no se penaliza lo que no necesita gate.

### Por qué esto cumple cada requisito planteado

| Requisito | Cómo se cumple |
|---|---|
| Obtenida y validada solo por el backend | `MINT` nunca se exporta; ningún código fuera de `sensitive-change-authorization.service.ts` puede construir una capability |
| Vinculada al actor | Indirectamente: `authorizationId` referencia una fila cuyo `requestedByAdminId` ya se verificó contra la sesión antes de mintear |
| Vinculada a la operación y al payload | `operation` + `payloadHash` embebidos y revalidados dentro de `create()`/`update()` antes de aplicar |
| Consumida atómicamente | `.consume()` lanza en el segundo uso; el objeto vive solo en memoria durante una llamada síncrona dentro de una única transacción, nunca se serializa ni cruza un límite de red |
| No fabricable desde HTTP | El constructor es privado; no existe combinación de body/params/headers que produzca una instancia — solo `mint()` con el symbol correcto |
| Un adapter no puede omitir el gate | `create()`/`update()` **exigen** la capability para tocar campos gateados — ni `BankAccountManagementAdapter` ni ningún código futuro puede aplicar esos cambios sin pasar primero por `SensitiveChangeAuthorizationService.confirm()` |

### Pruebas de arquitectura / contrato para ambas rutas paralelas

- Extender `check-backend-architecture.ts` (ya existente, ya corrido en FASE 3) con una regla mecánica: ningún archivo fuera de `sensitive-change-authorization.service.ts` puede importar el símbolo `MINT` — mismo estilo que las reglas ya vigentes en ese script.
- Test de contrato que golpea **ambas** superficies (`/admin/payments/bank-accounts` y `/api/payments/bank-accounts`) con un `update()` directo que incluya `accountNumber` sin capability, y verifica que **ambas** responden 403 con el mismo mensaje — prueba directa (no inferida) de que el enforcement compartido protege las dos rutas.

---

## PARTE H — Endpoints corregidos

CREATE no tiene `:id` — se rediseña sobre una colección plana en vez de anidar bajo `:id`, para que el mismo contrato cubra creación y edición sin dos formas distintas:

1. `POST /api/payments/bank-accounts/sensitive-changes` — **único** endpoint de solicitud para todas las operaciones. Body: `{ operation, targetId?, fields }` + multipart opcional `qrFile`. `targetId` requerido para todo excepto `create`.
2. `POST /api/payments/bank-accounts/sensitive-changes/:authorizationId/confirm` — `{ code }`, único para todas las operaciones (incluida `create`: `targetId` es `null` en el payload guardado, se rellena atómicamente al confirmar).
3. `POST /api/payments/bank-accounts/sensitive-changes/:authorizationId/resend`
4. `DELETE /api/payments/bank-accounts/sensitive-changes/:authorizationId` — cancelación explícita.
5. `GET /api/payments/bank-accounts/sensitive-changes?targetId=...` y `GET .../sensitive-changes/:authorizationId` — lectura de autorizaciones pendientes/recientes, para que la UI muestre "tienes un cambio pendiente" y se recupere del 409 del índice único sin callejón sin salida.
6. `GET /api/payments/bank-accounts/active` (**existente**, sin cambiar la ruta) — cambia su serialización a `PublicBankAccountDto[]`.

### Por qué es un contrato cerrado, no un endpoint genérico

- `operation` se valida contra una **allowlist cerrada en el servidor** (`'create' | 'update' | 'activate' | 'set_default' | 'add_qr' | 'replace_qr' | 'remove_qr'`) — el cliente elige un valor, no define comportamiento nuevo.
- Cada `operation` tiene su **propia allowlist de campos permitidos, fija en el servidor, no en el cliente** — p. ej. `operation: 'activate'` solo acepta `{isActive: true}` en `fields`; si la solicitud incluye cualquier otro campo, se rechaza con 400 ("un campo no permitido para esta operación"). Esto impide "camuflar" un cambio no relacionado dentro de una operación de apariencia inocua.
- El resultado se comporta como N endpoints tipados multiplexados sobre una sola URL — no como un RPC genérico que ejecuta lo que el cliente pida.

`bank-account.service.ts::create()`/`update()`/`setDefault()` (existentes) rechazan, de aquí en adelante, cualquier intento de tocar los campos de la matriz (Parte C) sin una `SensitiveChangeCapability` válida — lo cual, por vivir en el servicio (§0, §G), protege ambas superficies de rutas sin duplicar el gate.

---

## Estados de autorización (sin cambios respecto a la Revisión 1, con un motivo de invalidación nuevo)

```
PENDING --(código correcto + apply exitoso)--> USED            [terminal]
PENDING --(expires_at < now, evaluado perezosamente)--> EXPIRED [terminal]
PENDING --(resend / cancelación manual / baseState cambió)--> INVALIDATED [terminal]
PENDING --(attempts >= max_attempts)--> LOCKED                  [terminal para esa fila]
```

`invalidated_reason ∈ {'resent', 'manually_cancelled', 'base_state_changed'}`.

---

## Plan de commits seguro (corregido)

Ningún commit deja crear o activar un destino bancario sin reautenticación — el commit que cierra ese bypass específico se prioriza antes que la extensión a los demás campos:

1. `feat(security): add sensitive change authorization foundation` — migración genérica (`target_id` nullable, `operation` validado en dominio, `payload_version`, `baseState`), `SensitiveChangeCapability`/`MINT`, `SensitiveChangeAuthorizationService` (request/resend/confirm/cancel). **Sin cablear a `bank-account.service.ts` todavía** — infraestructura pura, no toca ningún endpoint real.
2. `feat(bank-accounts): require sensitive change authorization for account creation and activation` — modifica `create()`/`update()` (para `isActive:true`) para exigir la capability; cablea el endpoint unificado para `operation: 'create'|'activate'`. **Este commit por sí solo ya cierra el hallazgo que motivó esta revisión** — es verificable de forma aislada, sin depender de que el resto de campos también estén protegidos.
3. `feat(bank-accounts): require sensitive change authorization for accountNumber/identificationNumber/instructions` — extiende el mismo mecanismo ya activo del commit 2 a `operation: 'update'` sobre estos campos (incluye el hallazgo de `instructions` de la Parte C).
4. `feat(bank-accounts): add QR upload to sensitive change flow` — `operation: 'add_qr'|'replace_qr'|'remove_qr'`, integración Cloudinary, `qrIntegrity` en snapshot. Nace detrás del gate ya activo desde el commit 2 — nunca existe un endpoint de QR sin gate.
5. `feat(bank-accounts): admin sensitive-change confirmation UI` — frontend admin.
6. `feat(bank-accounts): buyer-facing PublicBankAccountDto` — DTO por allowlist.
7. `feat(bank-accounts): display bank QR in checkout` — frontend comprador.
8. `test(bank-accounts): cover sensitive change authorization, concurrency and failure paths` — casos de Parte F (baseState cambiado, doble confirmación), Parte G (capability no fabricable, ambas superficies), fallo de email, bloqueo por intentos.

Cada commit pasa typecheck + `check:architecture` + suite completa antes de avanzar, mismo estándar aplicado en FASE A (commits `1843264`, `3aa0966`).

---

## Pruebas por operación (resumen; se detallan al implementar)

- **Crear**: sin capability → rechazado; con capability de otra operación/payload → rechazado; con capability válida y consumida dos veces → la segunda falla; primera cuenta del sistema → `isDefault` correcto recalculado en confirmación, no en solicitud.
- **Activar** (los 3 caminos de código de Parte B fila 4): los tres exigen capability por igual — test que golpea el toggle Y el `update()` directo con `isActive:true` en ambas superficies de rutas.
- **`accountNumber`/`identificationNumber`/`instructions`**: sin capability → rechazado; capability con `payloadHash` que no coincide con lo que se intenta escribir → rechazado; campo empaquetado junto a uno gateado → todo el conjunto exige capability.
- **QR**: magic bytes (reutilizado sin cambios), huérfano en Cloudinary si nunca se confirma, retiro también exige capability.
- **Concurrencia**: `baseState.updatedAt` desactualizado → 409 + autorización invalidada; dos confirmaciones simultáneas de la misma autorización → solo una aplica.
- **Email fallido**: fila nunca queda `pending` sin código entregado (rollback verificado con mocks).
- **Arquitectura**: `MINT` no importable fuera de su archivo; ambas superficies de rutas responden igual ante un intento sin capability.

---

## Criterios de aceptación (actualizados)

- Ningún admin puede crear una cuenta, activarla, ni cambiar `accountNumber`/`identificationNumber`/`instructions`/`qrCodeUrl` sin completar el flujo de autorización — **incluida la creación**, que es lo que esta revisión corrige.
- Ninguna de las dos superficies de rutas admin puede eludir el gate, porque vive en el servicio compartido, no en un controller o router.
- Una autorización nunca puede aplicarse dos veces, ni sobre un estado de cuenta distinto al que existía cuando se solicitó el código.
- El comprador nunca ve campos administrativos/de auditoría en `PublicBankAccountDto`.
- Todo cambio sensible aplicado (incluida la creación) queda en `bank_account_versions` con snapshot completo, actor real, y vínculo a la autorización que lo aprobó.

---

## Preguntas / decisiones pendientes

Ninguna bloqueante para continuar el diseño — quedan como matices de implementación a resolver en el momento de escribir el código, no antes de aprobar:

1. **PENDIENTE, menor**: el mensaje exacto que ve el admin cuando `operation: 'activate'` se solicita mezclado con otro campo gateado en el mismo request — ¿se rechaza de inmediato (diseño actual) o se le sugiere dividir la solicitud en dos? Recomendación: rechazar con mensaje explícito indicando qué campo sobra, no dividir automáticamente.
2. **PENDIENTE, menor**: si conviene loguear en `admin_audit_logs` también el momento de la *solicitud* (no solo la confirmación), para que quede evidencia incluso de intentos nunca confirmados. Recomendación: sí, con `status: 'pending'` en la descripción, reutilizando `logAdminAction()` sin cambios estructurales.

---

**No se ha implementado ningún código, migración, ni contrato público como parte de este documento.** Queda en el working tree, no commiteado, para tu revisión.
