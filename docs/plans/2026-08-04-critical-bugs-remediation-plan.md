# Plan de remediación de bugs críticos — auditoría general 2026-08-04

## Objetivo

Corregir primero los cinco hallazgos P0 de la auditoría general, con cambios mínimos por dominio, pruebas proporcionales al riesgo, validación global y comprobación real en Chrome/BD de desarrollo. Este plan no autoriza cambios en producción ni push remoto.

Fuente: [auditoría general 2026-08-04](../audits/2026-08-04-general-audit.md).

## Reglas de ejecución

- Un dominio por commit; no mezclar refactors no relacionados.
- Backend y frontend se commitean en sus repositorios propietarios.
- Todo cambio de comportamiento debe incluir prueba de regresión.
- Las carreras se corrigen en la frontera transaccional y, cuando sea viable, con constraint de BD como segunda defensa.
- No usar datos de clientes como fixtures. Las validaciones mutantes usarán registros descartables o transacciones reversibles.
- Antes de cada commit backend: `pnpm run check:architecture`, `pnpm run typecheck` y tests focales.
- Antes del cierre: suite backend completa, typecheck frontend y smoke test en Chrome real.
- No hacer push.

## Orden de trabajo

### Fase 1 — Inventario de variantes

Problemas:

1. Las ventas/restauraciones actualizan `ProductVariant.stock` pero no el agregado `Product.stock`.
2. Una variante con backorder omite por completo decremento, movimiento y alertas.

Diseño:

- Mantener el stock de variante como fuente de verdad para productos con variantes.
- Recalcular el agregado padre dentro de la misma transacción después de cada mutación/restauración.
- Backorder permite stock negativo; no significa “no registrar consumo”.
- Registrar movimientos y alertas con la semántica existente.
- Añadir una reparación idempotente/auditada para la deriva actual; ejecutarla solo tras verificar el conjunto afectado.

Pruebas:

- Venta y restauración actualizan variante y padre en la misma transacción.
- Backorder decrementa y registra movimiento aun al cruzar cero.
- Rollback deja ambos stocks intactos.
- Producto simple conserva el comportamiento actual.

### Fase 2 — Garantías

Problemas:

1. `approved` no bloquea un segundo claim.
2. Elegibilidad y creación admiten carrera.
3. Admin puede cancelar estados terminales y perder updates concurrentes.

Diseño:

- Tratar `pending`, `in_review` y `approved` como claims activos.
- Crear claim dentro de transacción, bloqueando el `order_item` y revalidando elegibilidad bajo lock.
- Añadir constraint/índice parcial cuando PostgreSQL pueda expresar exactamente el invariante; mapear violación a 409.
- Todas las transiciones admin pasan por la máquina de estados dentro de transacción y con row lock.
- Auditoría/notificaciones se emiten después del commit cuando corresponda.

Pruebas:

- Claim `approved` bloquea otro claim.
- Dos creates concurrentes: máximo uno tiene éxito.
- `resolved` no puede cancelarse/rechazarse por atajo.
- Dos transiciones desde el mismo estado no producen dos éxitos.

### Fase 3 — Delivery PIN

Problema: `/delivery-pins/verify` consume el PIN sin actualizar order/shipment.

Diseño:

- Una única operación canónica de confirmación de entrega.
- El endpoint legacy debe delegar al caso de uso transaccional completo o retirarse con error explícito; nunca conservar un camino que solo consuma el PIN.
- Proteger intentos con lock y evitar notificaciones antes del commit.
- Actualizar OpenAPI y wrapper frontend si la superficie cambia.

Pruebas:

- Verificación exitosa actualiza PIN, shipment, order e historial atómicamente.
- Error posterior revierte todo y no notifica.
- Intentos concurrentes no pierden contador ni permiten doble consumo.
- Contrato runtime/OpenAPI/frontend queda alineado.

### Fase 4 — Cupones

Problema: `/coupons/apply` confía en order/items/subtotal del cliente y no serializa límites ni uso por orden.

Diseño:

- El request identifica orden/cupón; productos, subtotal, owner y estado se cargan desde BD.
- Autorización por dueño/admin según superficie real.
- Bloquear orden y cupón; revalidar límite global/per-user dentro de la transacción.
- Idempotencia por `(coupon_id, order_id)` con constraint único y respuesta estable para reintentos.
- Unificar este escritor con el flujo canónico de checkout o eliminar la mutación duplicada si no tiene consumidor válido.
- Release debe revertir exactamente el uso real sin desalinear contadores.

Pruebas:

- Payload comercial falsificado no cambia cálculo.
- Usuario no puede aplicar a orden ajena.
- Dos applies concurrentes crean un solo uso.
- Límite 1 produce un éxito y un conflicto.
- Reintento idempotente no duplica contador.
- Apply/release conserva contador igual al número de usos.

### Fase 5 — Restore de backups

Problema: `psql` puede continuar tras errores y el endpoint reportar éxito parcial mientras la app acepta escrituras.

Diseño:

- Ejecutar `psql` con `-v ON_ERROR_STOP=1` y `--single-transaction` cuando el formato SQL lo permita.
- Validar archivo y compatibilidad antes de tocar la BD.
- Mutex de restore y modo mantenimiento obligatorio durante toda la operación.
- Fallar cerrado ante stderr/exit distinto de cero; no publicar éxito hasta completar verificaciones post-restore.
- Registrar auditoría segura y asegurar restauración del modo mantenimiento en `finally`.

Pruebas:

- Los argumentos de `psql` incluyen stop-on-error y transacción.
- SQL inválido produce fallo y nunca respuesta de éxito.
- Restore concurrente se rechaza.
- Mantenimiento se activa y se limpia tanto en éxito como en error.
- Prueba de integración en PostgreSQL desechable con statement inválido intermedio.

## Verificaciones finales

1. Backend: `pnpm run check:architecture`.
2. Backend: `pnpm run typecheck`.
3. Backend: `pnpm run check:schema`.
4. Backend: `pnpm run check:openapi:sync`.
5. Backend: `pnpm test`.
6. Frontend: `pnpm run typecheck` y checks afectados si hubo cambios.
7. BD dev: stock padre igual a suma de variantes activas; sin claims activos duplicados; sin usos de cupón duplicados.
8. Chrome real: inventario/admin producto, garantías, entregas/PIN, cupón en flujo permitido y backups (solo superficie/guardrails; no restore sobre BD compartida).

## Estrategia de commits

1. Raíz: `docs(audit): plan critical bug remediation`.
2. Backend: `fix(inventory): keep variant and product stock consistent`.
3. Backend: `fix(warranty): serialize active claim lifecycle`.
4. Backend/frontend si aplica: `fix(delivery): unify pin delivery confirmation`.
5. Backend: `fix(coupons): make order coupon application authoritative and atomic`.
6. Backend: `fix(backups): fail closed on partial database restores`.
7. Raíz: sincronización final de auditoría/seguridad con commits y verificaciones.

No se hará push; el handoff final incluirá los hashes locales y cualquier validación que requiera infraestructura desechable externa.

## Cierre de ejecución — 2026-08-04

Estado: completadas las cinco fases P0.

- Inventario: variante y agregado padre se actualizan dentro de la misma transacción; backorder registra consumo y puede quedar negativo. Migración de reparación aplicada en desarrollo.
- Garantías: creación y transiciones admin serializadas con locks; `approved` permanece activo; índice parcial único aplicado.
- Delivery PIN: retirada la mutación legacy que consumía el PIN sin completar la entrega; queda un solo flujo transaccional canónico.
- Cupones: retirados los writers duplicados; checkout es el escritor autoritativo, cancelación libera el uso exacto y existe unicidad por cupón/orden.
- Backups: restore fail-closed, transaccional, con mutex, bloqueo temporal de tráfico y verificación posterior del schema.

Verificación completada:

- Backend: arquitectura, typecheck, schema, OpenAPI, build y suite completa: 118 suites / 644 tests aprobados.
- Frontend: typecheck, arquitectura, lint estricto y build aprobados.
- Base de desarrollo: 0 productos con deriva de stock, 0 cupones con contador divergente y ambos índices únicos presentes en el schema; migraciones registradas en el ledger runtime `sequelize_meta`.
- Chrome real: productos, garantías, entregas, cupones y backups cargaron sin alertas ni estados de error. No se ejecutó restore sobre la base compartida.

Commits locales, sin push:

- Backend: `8843e1a` (`fix(critical): harden commerce and recovery workflows`).
- Frontend: `1834ba5` (`fix(api): remove legacy mutation clients`).
