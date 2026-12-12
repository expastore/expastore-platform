# Sprint final de validación para producción

Fecha de actualización: 2026-12-12. Dictamen **NO-GO**.

**12 de 31 controles aprobados en la matriz anterior.** Los resultados parciales indican evidencia
limitada a pruebas locales o a una muestra de staging. El detalle de comandos,
versiones y entornos está en el [registro inicial](../audits/2026-12-06-final-production-validation.md).
La [recuperación de Railway](../audits/2026-12-06-railway-staging-recovery.md)
dejó `f60ebf1` activo en staging con respaldo restaurado y verificado.
El [preview de Vercel](../audits/2026-12-06-vercel-staging-preview.md) ejecutó
pruebas reales de catálogo, transferencia ficticia y cotización de envío
desde el frontend `b56be5b`. El alias de QA ahora sirve `6d1864e` con las
correcciones de facturación y fecha de transferencia verificadas en staging.
El backend de staging avanzó a `03a832a` y aplicó las migraciones de
envíos y PIN de entrega.

En producción, el frontend [`c0304cd`](https://github.com/expastore/expastore-frontend/commit/c0304cd48421d92bd1a86e3c72bf76a853af06e3)
actualiza el corazón de favoritos mientras el servidor confirma el cambio.
Se verificó con una sesión real que agregar y quitar se refleja durante la
solicitud y persiste tras recargar. Se retiró el favorito de prueba.
La versión se compiló y promovió desde la sesión del propietario porque
Vercel mantuvo bloqueada la integración automática.
[Despliegue de Vercel](https://vercel.com/expastores-projects/expastore-frontend/2B5GyaqLH34rJ9yRphrj7D6iG478)

Se publicaron [Sobre nosotros](https://www.expastore.com/about) en Empresa y
[Centro de ayuda](https://www.expastore.com/help),
[Preguntas frecuentes](https://www.expastore.com/faq) y
[Contacto](https://www.expastore.com/contact) en Ayuda. Se verificaron el
texto editorial y los enlaces del pie de página en el dominio público.

El frontend [`338b87b`](https://github.com/expastore/expastore-frontend/commit/338b87b3e0d5853ab1f29d2031d192ed93c07e77)
corrige el texto de WhatsApp en español e inglés para que el enlace del
producto quede en una línea propia. En producción se comprobó que la URL
de Anillo lovisa abre su ficha y que la imagen de la vista previa responde
con HTTP 200. [Despliegue de Vercel](https://vercel.com/expastores-projects/expastore-frontend/6jo4xeuthUmrK1VgvfWDFGdjZZpu)

El backend [`569e34e`](https://github.com/expastore/expastore-backend/commit/569e34ebf56c786bddc59a67f74101ef3c97bef1)
recupera las URLs guardadas de los transportistas y admite el formato anterior
del número de guía al editar. Para Servientrega, sustituye la URL de ejemplo
por la del logo oficial. El recurso devolvió HTTP 200 desde el origen de la
tienda y las pruebas de regresión aprobaron en GitHub. Queda pendiente
confirmar la edición con una sesión administrativa en producción.
[Pruebas del backend](https://github.com/expastore/expastore-backend/actions/runs/48445920300)

| # | Control | Estado | Evidencia o condición de aprobación |
| --- | --- | --- | --- |
| 1 | Frontend · carga de páginas y rutas | Parcial | Inicio, login y catálogo renderizan. Validar rutas con datos y sesión. |
| 2 | Frontend · diseño responsive | Parcial | Tres páginas sin desbordamiento en Chromium móvil y escritorio. Revisar flujos completos. |
| 3 | Frontend · formularios y validaciones | Parcial | En staging el checkout conserva una identificación nueva al volver desde Entrega y el panel muestra la fecha ingresada en el comprobante. Quedan los demás formularios del sprint. |
| 4 | Frontend · inicio y cierre de sesión | Bloqueado | Casos locales aprobados. Repetir con sesión real en staging. |
| 5 | Frontend · consola del navegador | Falló | Las rutas públicas registran errores de requests. |
| 6 | Frontend · variables de entorno | Parcial | API, Socket.IO y Turnstile configurados para el preview. Producción sigue pendiente. |
| 7 | Frontend · compilación de producción | Aprobado | `build:check` aprobó tipado, compilación y presupuesto local. |
| 8 | Backend · disponibilidad en Railway | Aprobado | `569e34e` activo en producción. `/health/ready` devolvió `200`. |
| 9 | Backend · endpoints de API | Parcial | Readiness y endpoints públicos responden en staging. La muestra autenticada incluye pedidos, pagos y PIN de entrega. |
| 10 | Backend · autenticación y autorización | Parcial | PIN administrativo y activación de comprador comprobados en staging. |
| 11 | Backend · roles y permisos | Parcial | Administrador accede al panel. El comprador y el visitante quedan fuera. Falta el rol administrativo limitado. |
| 12 | Backend · conexión con PostgreSQL | Aprobado | Readiness verificó la conexión en producción tras aplicar 26 migraciones, incluidas las dos de entrega. |
| 13 | Backend · logs y manejo de errores | Parcial | Logs de arranque disponibles. Verificar errores de aplicación y alertas con el servicio activo. |
| 14 | Backend · seguridad y CORS | Parcial | Guardrails locales aprobados. Validar orígenes y controles del despliegue. |
| 15 | Integración · comunicación frontend-backend | Aprobado | El preview sirve datos reales de staging en los tres perfiles de navegador. |
| 16 | Integración · flujos del negocio | Parcial | Un pedido nuevo en `03a832a` completó checkout con identificación guardada, pago ficticio y entrega propia con el PIN disponible para el comprador. |
| 17 | Integración · CRUD | Parcial | Creación y lectura de dirección y pedido, y actualización de pago y entrega, verificadas en staging. |
| 18 | Integración · persistencia de datos | Parcial | Tras recargar, comprador y administrador vieron el mismo pedido Entregado con el pago confirmado. |
| 19 | Integración · regresión automatizada | Aprobado | 1.073 pruebas backend, 141 de Vitest y 76 de Playwright con API simulada. |
| 20 | Integración · usuarios y permisos distintos | Parcial | Comprador y administrador verificados con sesiones separadas. Falta el rol administrativo limitado. |
| 21 | Limpieza · respaldo previo | Aprobado | Respaldo lógico de producción guardado en el volumen privado de PostgreSQL y restaurado en una instancia temporal aislada. |
| 22 | Limpieza · registros y dependencias | Aprobado | Inventario de 81 tablas y ensayo de la operación sobre el respaldo restaurado. |
| 23 | Limpieza · administrador y configuración indispensable | Aprobado | Se preservaron un superadministrador activo, sus sesiones vigentes, sus dispositivos asociados, el registro de migraciones y los ajustes técnicos de seguridad. |
| 24 | Limpieza · eliminación de datos | Aprobado | Limpieza transaccional autorizada únicamente en PostgreSQL producción. Se invalidó la caché comercial de Redis producción. |
| 25 | Limpieza · integridad de la base | Aprobado | Transacción con restricciones activas. Al cerrar quedaron un usuario y cero pedidos, pagos, productos y páginas del CMS. La API reportó disponibilidad y catálogo vacío. |
| 26 | Limpieza · acceso del administrador | Parcial | La sesión conservada abrió el panel y mostró el catálogo y los métodos de pago vacíos. Queda pendiente verificar un inicio de sesión nuevo. |
| 27 | Cierre · documentación Markdown | Aprobado | Control, roadmap y estado de seguridad actualizados. |
| 28 | Cierre · registro de resultados | Aprobado | Evidencia inicial fechada y vinculada a commits. |
| 29 | Cierre · errores pendientes | Bloqueado | Vercel bloqueó el despliegue automático desde GitHub y el proxy `/api/*` de `www` devuelve `403`. La tienda publicada usa la API pública directamente. |
| 30 | Cierre · commit final | Pendiente | Registrar el cierre tras validar datos y servicios. |
| 31 | Cierre · aprobación para producción | Pendiente | Emitir aprobación con evidencia funcional y operativa. |

## Validación de los candidatos del 2026-12-12

**Dictamen vigente: NO-GO.**

| Componente | Evidencia | Resultado |
| --- | --- | --- |
| Backend `66db92b` | Aprobó controles estáticos, compilación, cobertura, control de calidad y Gitleaks. Sin cambios de migraciones frente a `main`. [PR](https://github.com/expastore/expastore-backend/pull/37) | CI aprobada. Falta validar el candidato desplegado. |
| Frontend `b9248e2` | Gitleaks aprobado. El lint estricto reportó 149 advertencias. Vercel bloqueó el preview automático por el acceso del autor. [PR](https://github.com/expastore/expastore-frontend/pull/20) | CI se detuvo antes de build, cobertura y Playwright. |
| Preview manual `b9248e2` | El workflow se ejecutó con destino `staging`. Vercel rechazó el token durante `vercel pull`. [Run](https://github.com/expastore/expastore-frontend/actions/runs/49032256790) | Sin preview del candidato. |
| Producción vigente | Inicio, catálogo y panel con sesión existente cargaron. La API respondió `ready` y devolvió PayPhone como único método de pago activo. | Humo básico aprobado sobre la versión vigente. |
| Staging vigente | La API respondió `ready`. Se abrió la ficha de QA, se añadió una unidad y se llegó a Facturación. Se retiró la unidad y el carrito quedó vacío. | Humo aprobado hasta Facturación. |
| Móvil `ed066af` | Dart 3.12.2 señaló 13 de 231 archivos con diferencias de formato. Flutter no pudo acceder a su archivo de bloqueo local. [Issue de CI](https://github.com/expastore/expastore-mobile/issues/9) | Formato fallido. Análisis y pruebas pendientes. |

Para reconsiderar el GO web, completar CI de frontend, actualizar el secreto `VERCEL_TOKEN` del entorno `staging` y validar los candidatos con login nuevo, checkout y pedido de prueba. Confirmar los métodos de pago esperados. La suite actual exige transferencia y PayPal, mientras que staging devolvió transferencia y producción devolvió PayPhone. Verificar un respaldo reciente antes de activar el backend.

### Segunda validación web del 2026-12-12

El criterio de lanzamiento web pasa a PayPhone. Transferencia y PayPal salen del alcance de esta salida.

- El frontend `5655aa5` aprobó build, cobertura, 141 pruebas unitarias y 89 E2E. El checkout automatizado cubre PayPhone simulado. El backend `66db92b` conserva sus cuatro controles de CI aprobados. [PR del frontend](https://github.com/expastore/expastore-frontend/pull/20) · [PR del backend](https://github.com/expastore/expastore-backend/pull/37)
- Se renovó el token, se verificaron los identificadores de proyecto y equipo en Vercel y se configuraron en GitHub `staging`. Vercel aceptó `fac581a`, el commit de documentación atribuido por GitHub a la cuenta vinculada del propietario, y publicó los previews automático y manual. [Workflow manual](https://github.com/expastore/expastore-frontend/actions/runs/49036308043)
- En el preview manual cargaron inicio, catálogo e inicio de sesión. Su endpoint público devolvió PayPhone activo. El endpoint de Railway staging devolvió transferencia bancaria como único método activo. [Preview manual](https://expastore-frontend-76vd87pnm-expastores-projects.vercel.app/)
- Se verificó el cobro real del 2026-12-09. La evidencia de PayPhone muestra una venta web aprobada y la confirmación del pedido en `www.expastore.com` muestra PayPhone con estado `Confirmado`. La evidencia corresponde al entorno productivo, independiente del candidato de backend `66db92b`. La API vigente devolvió `ready`. Antes de promover el candidato se debe confirmar un respaldo reciente. Railway no muestra respaldos de volumen de PostgreSQL en producción.

### Respaldo de PostgreSQL y validación en staging

El 2026-12-12 a las 18:01 de Ecuador se generó un respaldo lógico comprimido de PostgreSQL desde el panel administrativo de producción. La copia de 299,17 KB siguió visible al recargar. El directorio configurado del backup se encuentra bajo el punto de montaje del volumen persistente del backend. No se ejecutó una restauración.

El PR [#38](https://github.com/expastore/expastore-backend/pull/38) integró el candidato de backend en `staging`. Railway detectó el commit `ff8d2c8` por la integración de GitHub. [CI de staging](https://github.com/expastore/expastore-backend/actions/runs/49038108315)

Queda pendiente verificar el alcance de un rol administrativo limitado y
los demás flujos del sprint. Para migraciones,
restauración y rollback, seguir
el [runbook de despliegue](../operations/DEPLOY_RUNBOOK.md) y la
[guía de verificaciones externas](../operations/external-integration-verification.md).
