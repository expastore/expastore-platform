# Preview de Vercel para Railway staging

Fecha: 2026-12-06. Esta revisión es una fotografía del preview de
ExpaStore. El seguimiento vigente está en el
[control del sprint](../plans/FINAL_PRODUCTION_VALIDATION.md).

## Despliegues y alcance

- Frontend `b56be5b` en un preview protegido de Vercel con el alias
  `expastore-qa-staging-20261206.vercel.app`. El paquete se compiló
  desde una copia limpia del commit y se publicó con la sesión
  autorizada del propietario de Vercel. La integración automática de GitHub
  sigue sujeta al permiso del autor en el proyecto Hobby.
  [Despliegue de Vercel](https://vercel.com/expastores-projects/expastore-frontend/956fKPrcQvo2GQMhZ4UzbH4b4AZS)
- Los rewrites de API, Socket.IO y producto compartido apuntan al backend
  Railway staging `f60ebf1`. El navegador usa la API del mismo origen del
  preview. En Railway se agregó el alias exacto a CORS y CSRF y se instaló
  un widget Turnstile dedicado a ese hostname. Se revocaron las credenciales
  temporales de Railway.
  [Despliegue de Railway](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=8e4248a6-4066-4731-a77b-d15c58bbb1b9)
- En staging se insertaron un producto con stock, una categoría, un
  método de transferencia, una cuenta bancaria ficticia y una tarifa
  de envío para Pichincha. Son registros de QA marcados como ficticios.
  No se activó PayPal.

## Pruebas

- Arquitectura, salud del código, tipado y lint estricto del frontend
  aprobados. Playwright local aprobó 71 de 71 escenarios con API simulada.
- La suite pública original aprobó 6 de 9 escenarios tras introducir
  los datos QA. En cada perfil aprobó la carga de inicio y login y el
  renderizado del producto real. El tercer escenario de cada perfil
  exige PayPal activo, que quedó fuera del alcance de la prueba sin cobros.
- El smoke específico de staging aprobó 6 de 6 escenarios contra el alias
  definitivo en Chromium de escritorio, Chromium móvil y Firefox. Comprobó
  que el navegador renderiza el producto recibido de Railway y que el API
  devuelve la transferencia ficticia y una cotización de envío. También
  verificó que el catálogo no llamó a los dominios de API de producción.
- Tres pruebas adicionales, una por perfil de navegador, comprobaron que
  un visitante sin sesión de ExpaStore recibe una denegación en la API
  administrativa y que el panel web lo dirige al login.
- La sesión administrativa se verificó con Turnstile y PIN en Brave.
  El panel permitió consultar el producto QA y confirmó la transferencia
  ficticia activa. Las ventanas automatizadas fueron rechazadas por
  Turnstile. El entorno tenía solo la cuenta administrativa al iniciar
  esta comprobación.
- El comprador de QA activó su cuenta en una ventana privada. El intento
  de acceder a `/admin` lo redirigió a la tienda. Desde la ficha del
  producto QA agregó una unidad al carrito y el checkout recuperó esa
  unidad y los campos de perfil.
- La compra de prueba en Brave completó facturación sintética, guardó una
  dirección ficticia y creó una orden por transferencia ficticia. El flujo
  mostró la cuenta de QA y el estado pendiente de pago. Tras recargar, la
  orden seguía en el historial comprador y también figuraba en el panel
  administrativo.
- El comprador adjuntó un comprobante sintético a `ORD-MXCHWUAL-CBB827`
  por USD 22,89. El administrador aprobó la transferencia ficticia y el
  comprador vio el pago confirmado. La orden pasó de Pagado a Procesando.
  No hubo movimiento de dinero ni despacho físico.
- El despacho propio falló porque `shipments.carrier_id` exigía un
  transportista. En PostgreSQL de staging se aplicó la nulabilidad prevista
  por `20260311000001-make-shipment-carrier-id-nullable.js` y se comprobó
  que la clave foránea seguía presente. El reintento dejó la orden Enviada.
- La consulta del PIN devolvió `500`. La tabla `delivery_pins` de staging
  carecía de `user_id` y solo admitía seis caracteres en `pin`. Se comprobó
  que estaba vacía y se agregó `user_id` con tipo UUID, `NOT NULL` y clave
  foránea a `users`. Se amplió `pin` a `varchar(255)` para el valor cifrado.
  Los cambios se aplicaron en una transacción y se verificaron en el catálogo
  de PostgreSQL. [Modelo del backend desplegado](https://github.com/expastore/expastore-backend/blob/f60ebf1/src/modules/delivery-pins/deliveryPin.model.ts)
- El comprador generó el PIN en el detalle de la orden. El administrador
  confirmó la entrega con ese PIN y datos de recepción de QA. Tras recargar,
  ambos perfiles vieron Entregado y el panel conservó `bank_transfer paid`.
  Los cambios de esquema se limitaron a Railway staging.

## Migraciones reproducibles de entrega

- El backend `03a832a` agregó dos migraciones posteriores al historial
  existente. La primera permite `shipments.carrier_id` nulo y conserva su
  clave foránea. La segunda completa propietarios faltantes desde el pedido,
  exige `delivery_pins.user_id` con clave foránea y amplía `pin` a 255
  caracteres cuando la columna heredada tiene un límite menor. La reversión
  de código conserva el esquema para proteger los registros de entrega.
  [Commit del backend](https://github.com/expastore/expastore-backend/commit/03a832ab06dcad97e79349123f272cec7e339f64)
- Las pruebas locales con PGlite cubrieron los esquemas heredado, parcialmente
  corregido y ya corregido, la reaplicación y la reversión transaccional
  ante un PIN cuyo dueño no se pudo recuperar. Aprobaron arquitectura,
  salud de código, seguridad SQL, tipado y 1.064 pruebas de Jest.
- Railway staging aplicó las dos migraciones al arrancar sobre el esquema
  corregido durante la prueba anterior. PostgreSQL 17 confirmó las dos
  entradas en `sequelize_meta`, `carrier_id` anulable, `user_id` obligatorio,
  `pin` de 255 caracteres y ambas claves foráneas válidas. Readiness y el
  catálogo devolvieron `200`. El pedido de QA conservó la entrega y el pago.
  El token temporal de staging quedó revocado.
  [Despliegue de staging](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=c900e53f-5820-45cf-be1f-8c3ac7da1e51#deploy)

## Pedido nuevo con el backend actualizado

- El preview `b56be5b`, conectado al backend de staging `03a832a`, creó
  `ORD-MXCJBMUU-E1A327` por USD 24,04 con un producto, dirección, tarifa y
  método de transferencia de QA. El comprador cargó un comprobante sintético
  y el administrador lo aprobó. El pedido quedó Pagado y luego pasó a
  Procesando. No hubo transferencia de dinero.
- El envío propio pasó a Enviado desde el panel. El comprador encontró el
  PIN disponible sin regenerarlo y el administrador lo validó con datos de
  recepción ficticios. Tras recargar, comprador y administrador vieron
  Entregado y el pago confirmado. No hubo despacho físico.
- El checkout borró el número al escribir una identificación nueva. Para
  continuar, se guardó una identificación sintética en Facturación de la
  cuenta y se seleccionó en el checkout. La lógica de sincronización del
  checkout restablece el número cuando está seleccionada la opción nueva.
  [Código del checkout desplegado](https://github.com/expastore/expastore-frontend/blob/b56be5b/src/features/checkout/model/useCheckoutReferenceData.ts#L190)
- La fecha de transferencia ingresada fue 2026-12-06. El panel mostró
  2026-12-05 en la sesión probada. El detalle convierte el valor a `Date` y
  lo formatea en la zona horaria local. La discrepancia quedó pendiente de
  corrección.
  [Código del detalle de transferencia](https://github.com/expastore/expastore-frontend/blob/b56be5b/src/features/admin-payments/ui/transfers/TransferValidationDialog.tsx#L169)

## Correcciones verificadas en el preview actualizado

- El frontend `6d1864e` conserva los datos de una identificación nueva
  durante el checkout. Cambiar desde una identificación guardada abre un
  campo vacío. La sincronización de documentos guardados respeta los datos
  que el comprador ya empezó a escribir. El detalle de la transferencia
  muestra el día calendario de la fecha almacenada, con formato `es-EC`.
- Pasaron arquitectura, salud de código, tipado, lint estricto, el presupuesto
  del bundle, 140 pruebas unitarias con cobertura y 73 de Playwright. La
  prueba de checkout escribe la identificación y vuelve desde entrega. La
  prueba de pagos verifica una fecha a medianoche UTC en `America/Guayaquil`.
- El primer preview quedó sin el alias de QA tras devolver `403` en el
  catálogo. Durante esa compilación, el generador de sitemap usó su URL
  pública por defecto y recibió `404`. Para el preview válido, el paquete se
  compiló con el catálogo de Railway staging y rutas explícitas al backend
  `03a832a`. Se verificó que devolvía el producto QA antes de asociar el alias.
  [Preview validado en Vercel](https://vercel.com/expastores-projects/expastore-frontend/DCYnGxTNVfZhkmxcvmQanm5zGtwn)
- En la sesión compradora de staging se seleccionó una identificación nueva,
  se escribió un número sintético y se avanzó a Entrega. Al regresar a
  Facturación, el valor seguía presente. Se usó el mismo comprobante
  `QA-PIN-E1A327` de la prueba anterior para verificar que el panel muestra
  `6/12/2026`, la fecha que se ingresó. La comprobación no creó un pedido ni
  cambió el estado de la transferencia.
  [Alias de QA](https://expastore-qa-staging-20261206.vercel.app)
