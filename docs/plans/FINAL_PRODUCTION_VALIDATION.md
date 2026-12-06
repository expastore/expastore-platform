# Sprint final de validación para producción

Fecha de actualización: 2026-12-06. Dictamen **NO-GO**.

**4 de 31 controles aprobados.** Los resultados parciales indican evidencia
limitada a pruebas locales o a una muestra pública. El detalle de comandos,
versiones y entornos está en el [registro inicial](../audits/2026-12-06-final-production-validation.md).
La [recuperación de Railway](../audits/2026-12-06-railway-staging-recovery.md)
dejó `f60ebf1` activo en staging con respaldo restaurado y verificado.

| # | Control | Estado | Evidencia o condición de aprobación |
| --- | --- | --- | --- |
| 1 | Frontend · carga de páginas y rutas | Parcial | Inicio, login y catálogo renderizan. Validar rutas con datos y sesión. |
| 2 | Frontend · diseño responsive | Parcial | Tres páginas sin desbordamiento en Chromium móvil y escritorio. Revisar flujos completos. |
| 3 | Frontend · formularios y validaciones | Parcial | Vitest y Playwright aprobados. Validar con servicios reales. |
| 4 | Frontend · inicio y cierre de sesión | Bloqueado | Casos locales aprobados. Repetir con sesión real en staging. |
| 5 | Frontend · consola del navegador | Falló | Las rutas públicas registran errores de requests. |
| 6 | Frontend · variables de entorno | Pendiente | Revisar configuración de cada entorno en Vercel. |
| 7 | Frontend · compilación de producción | Aprobado | `build:check` aprobó tipado, compilación y presupuesto local. |
| 8 | Backend · disponibilidad en Railway | Parcial | Candidato activo en staging. Producción sigue pendiente. |
| 9 | Backend · endpoints de API | Parcial | Readiness y dos endpoints públicos devuelven `200` en staging. Pendiente la validación autenticada. |
| 10 | Backend · autenticación y autorización | Bloqueado | Revalidar con usuarios de prueba en staging. |
| 11 | Backend · roles y permisos | Bloqueado | Comprobar permisos y alcance con las cuentas de prueba. |
| 12 | Backend · conexión con PostgreSQL | Parcial | Conexión y 32 migraciones verificadas en staging. Producción sigue pendiente. |
| 13 | Backend · logs y manejo de errores | Parcial | Logs de arranque disponibles. Verificar errores de aplicación y alertas con el servicio activo. |
| 14 | Backend · seguridad y CORS | Parcial | Guardrails locales aprobados. Validar orígenes y controles del despliegue. |
| 15 | Integración · comunicación frontend-backend | Falló | Las solicitudes web no recibieron una respuesta funcional de la API. |
| 16 | Integración · flujos del negocio | Bloqueado | Ejecutar catálogo, carrito, checkout, pagos, pedidos, entregas y administración. |
| 17 | Integración · CRUD | Bloqueado | Crear, leer, actualizar y eliminar registros de prueba en staging. |
| 18 | Integración · persistencia de datos | Bloqueado | Confirmar lecturas después de recargar y verificar persistencia en PostgreSQL. |
| 19 | Integración · regresión automatizada | Aprobado | 1.064 pruebas backend, 140 de Vitest y 71 de Playwright con API simulada. |
| 20 | Integración · usuarios y permisos distintos | Bloqueado | Ejecutar con comprador, administrador y rol administrativo limitado. |
| 21 | Limpieza · respaldo previo | Pendiente | Crear respaldo de la base objetivo y comprobar restore aislado. |
| 22 | Limpieza · registros y dependencias | Pendiente | Inventariar datos de prueba, relaciones y efecto de eliminar. |
| 23 | Limpieza · administrador y configuración indispensable | Pendiente | Verificar el conjunto que se preservará antes de borrar. |
| 24 | Limpieza · eliminación de datos de prueba | Pendiente | Ejecutar una vez aprobadas las pruebas y verificados los controles 21–23. |
| 25 | Limpieza · integridad de la base | Pendiente | Comprobar referencias, migraciones y conteos posteriores. |
| 26 | Limpieza · acceso del administrador | Pendiente | Verificar inicio de sesión y acceso administrativo tras la limpieza. |
| 27 | Cierre · documentación Markdown | Aprobado | Control, roadmap y estado de seguridad actualizados. |
| 28 | Cierre · registro de resultados | Aprobado | Evidencia inicial fechada y vinculada a commits. |
| 29 | Cierre · errores pendientes | Bloqueado | Desbloquear la integración Git de Vercel y validar el preview contra staging. |
| 30 | Cierre · commit final | Pendiente | Registrar el cierre tras validar datos y servicios. |
| 31 | Cierre · aprobación para producción | Pendiente | Emitir aprobación con evidencia funcional y operativa. |

El próximo paso es verificar un preview de Vercel conectado a staging para
las pruebas funcionales. Para migraciones, restauración y rollback, seguir
el [runbook de despliegue](../operations/DEPLOY_RUNBOOK.md) y la
[guía de verificaciones externas](../operations/external-integration-verification.md).
