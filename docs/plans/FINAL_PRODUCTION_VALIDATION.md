# Sprint final de validación para producción

Fecha de actualización: 2026-12-07. Dictamen **NO-GO**.

**7 de 31 controles aprobados.** Los resultados parciales indican evidencia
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

| # | Control | Estado | Evidencia o condición de aprobación |
| --- | --- | --- | --- |
| 1 | Frontend · carga de páginas y rutas | Parcial | Inicio, login y catálogo renderizan. Validar rutas con datos y sesión. |
| 2 | Frontend · diseño responsive | Parcial | Tres páginas sin desbordamiento en Chromium móvil y escritorio. Revisar flujos completos. |
| 3 | Frontend · formularios y validaciones | Parcial | En staging el checkout conserva una identificación nueva al volver desde Entrega y el panel muestra la fecha ingresada en el comprobante. Quedan los demás formularios del sprint. |
| 4 | Frontend · inicio y cierre de sesión | Bloqueado | Casos locales aprobados. Repetir con sesión real en staging. |
| 5 | Frontend · consola del navegador | Falló | Las rutas públicas registran errores de requests. |
| 6 | Frontend · variables de entorno | Parcial | API, Socket.IO y Turnstile configurados para el preview. Producción sigue pendiente. |
| 7 | Frontend · compilación de producción | Aprobado | `build:check` aprobó tipado, compilación y presupuesto local. |
| 8 | Backend · disponibilidad en Railway | Aprobado | `03a832a` activo en producción. `/health` y `/health/ready` devolvieron `200`. |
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
| 19 | Integración · regresión automatizada | Aprobado | 1.069 pruebas backend, 141 de Vitest y 76 de Playwright con API simulada. |
| 20 | Integración · usuarios y permisos distintos | Parcial | Comprador y administrador verificados con sesiones separadas. Falta el rol administrativo limitado. |
| 21 | Limpieza · respaldo previo | Pendiente | Crear respaldo de la base objetivo y comprobar restore aislado. |
| 22 | Limpieza · registros y dependencias | Pendiente | Inventariar datos de prueba, relaciones y efecto de eliminar. |
| 23 | Limpieza · administrador y configuración indispensable | Pendiente | Verificar el conjunto que se preservará antes de borrar. |
| 24 | Limpieza · eliminación de datos de prueba | Pendiente | Ejecutar una vez aprobadas las pruebas y verificados los controles 21–23. |
| 25 | Limpieza · integridad de la base | Pendiente | Comprobar referencias, migraciones y conteos posteriores. |
| 26 | Limpieza · acceso del administrador | Pendiente | Verificar inicio de sesión y acceso administrativo tras la limpieza. |
| 27 | Cierre · documentación Markdown | Aprobado | Control, roadmap y estado de seguridad actualizados. |
| 28 | Cierre · registro de resultados | Aprobado | Evidencia inicial fechada y vinculada a commits. |
| 29 | Cierre · errores pendientes | Bloqueado | Vercel bloqueó el despliegue automático desde GitHub y el proxy `/api/*` de `www` devuelve `403`. La tienda publicada usa la API pública directamente. |
| 30 | Cierre · commit final | Pendiente | Registrar el cierre tras validar datos y servicios. |
| 31 | Cierre · aprobación para producción | Pendiente | Emitir aprobación con evidencia funcional y operativa. |

Queda pendiente verificar el alcance de un rol administrativo limitado y
los demás flujos del sprint. Para migraciones,
restauración y rollback, seguir
el [runbook de despliegue](../operations/DEPLOY_RUNBOOK.md) y la
[guía de verificaciones externas](../operations/external-integration-verification.md).
