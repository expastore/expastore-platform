# Facturación electrónica de ExpaStore

Estado verificado el 2026-12-13 (hora de Ecuador).

## Qué está disponible

| Entorno | Comportamiento verificado |
| --- | --- |
| Producción | **Emisión real y correo fiscal desactivados.** El cliente puede consultar sus comprobantes archivados y descargar XML y PDF desde **Mis facturas**. El administrador puede consultar los comprobantes archivados, el historial y la bandeja **Pagos confirmados sin factura**. La revisión operativa de este despliegue fue de solo lectura. |
| Simulación local | **Admin → Facturas → Configuración de facturación** permite definir datos ficticios del emisor y su serie, pausar la cola y reactivarla. La primera activación fija los datos del emisor y la serie. Los pagos confirmados durante una pausa quedan en cola. Desde el admin se probaron la corrección, el reintento, la nota de crédito y la anulación simulada. |

La simulación usa una base temporal de PostgreSQL con datos ficticios. El
RIDE usa el logo oficial y se identifica como prueba sin validez tributaria.
El servidor de simulación solo se abre en loopback y se cierra al finalizar
la prueba. [Arranque local del backend](https://github.com/expastore/expastore-backend/blob/96f71a4ae9087bfa1ca28dee18a25e498da24ed4/src/scripts/minifacturador/servidor-fiscal-simulado.ts)

## Importes, numeración y reintentos

- El XML y el RIDE muestran el descuento distribuido entre los artículos y el
  costo de envío como una partida. El desglose debe coincidir al centavo con
  el total y el IVA guardados en el pedido. Si un pedido mezcla tarifas y no
  se puede determinar el IVA del envío, queda en revisión.
- PostgreSQL reserva el secuencial por emisor, establecimiento, punto de
  emisión y tipo de comprobante. Si se repite la confirmación del pago o se
  pierde la respuesta tras guardar la autorización simulada, el reintento
  recupera la factura con el mismo secuencial, clave de acceso y XML.
- La prueba local descargó el mismo RIDE desde el admin y **Mis facturas**.
  El pedido ficticio incluyó un descuento de USD 5,07 y un envío de USD 3,99,
  con IVA de USD 5,84 y total de USD 44,76. Se validó el XML con el XSD y dos
  compras simultáneas recibieron secuenciales consecutivos. [Prueba de conciliación y reintentos](https://github.com/expastore/expastore-backend/blob/96f71a4ae9087bfa1ca28dee18a25e498da24ed4/src/scripts/minifacturador/probar-reintentos-local.ts), [prueba de descargas](https://github.com/expastore/expastore-frontend/blob/6316c18bb18a3788b325c1ed09bbb3bbf2610578/e2e/facturacion-simulada.spec.ts)

## Referencias de producción

- Backend en Railway `96f71a4`. El chequeo de salud devolvió HTTP 200 y la
  ruta local de simulación devolvió HTTP 404 en el dominio público. [PR #42](https://github.com/expastore/expastore-backend/pull/42)
- Frontend en Vercel `6316c18`. El dominio público apuntó a ese despliegue y
  las páginas de facturas devolvieron HTTP 200. Esta comprobación HTTP no
  acredita una descarga con sesión en producción. [PR #23](https://github.com/expastore/expastore-frontend/pull/23)
- El contrato de consulta y gestión se mantiene en el
  [OpenAPI del backend](https://github.com/expastore/expastore-backend/blob/main/openapi/openapi.yaml).

## Pendiente para habilitar la emisión real

Regularizar el RUC y verificar el establecimiento, el punto de emisión, la
autorización y el certificado vigente. Después, completar la prueba del
flujo con el SRI de certificación y conectar el procesamiento de producción,
la gestión fiscal, el archivo de documentos y el correo posterior a la
autorización. Revisar los pagos acumulados antes de procesarlos. No hubo
comprobantes, cobros ni correos de prueba durante la verificación en producción.
