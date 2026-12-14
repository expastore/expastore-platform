# Mapa funcional transversal

Fecha de actualización: 2026-12-13.

Este índice describe dependencias entre repositorios sin duplicar rutas,
payloads ni detalles de implementación. El contrato HTTP canónico vive en
[`expastore-backend/openapi/openapi.yaml`](https://github.com/expastore/expastore-backend/blob/main/openapi/openapi.yaml).

| Dominio | Responsabilidad transversal | Fuentes propietarias |
| --- | --- | --- |
| Identidad y seguridad | Registro, PIN, sesión web/móvil, CSRF, 2FA, dispositivos y permisos | Backend: `src/modules/auth`, `src/modules/sessions`, `src/modules/security`; frontend: `src/features/auth`, `src/features/account-security` |
| Catálogo | Productos, categorías, variantes, atributos, búsqueda y reseñas | Backend: `src/modules/products`, `src/modules/categories`; frontend: `src/features/catalog`, `src/features/product-detail`, `src/features/admin-product` |
| Comercio | Carrito, cupones, checkout, órdenes, inventario y garantías | Backend: `src/modules/cart`, `src/modules/coupons`, `src/modules/orders`; frontend: `src/features/cart`, `src/features/checkout`, `src/features/orders`, `src/features/warranty` |
| Pagos y entrega | PayPal, Payphone, transferencias, cuentas bancarias, shipping, pickup y PIN de entrega | Backend: `src/modules/payments`, `src/modules/shipping`; frontend: `src/features/payment`, `src/features/admin-payments`, `src/features/admin-shipping`, `src/features/delivery` |
| [Facturación electrónica](FACTURACION_ELECTRONICA.md) | Consulta y descarga de comprobantes, conciliación de pagos sin factura y emisión simulada local | Backend: `src/modules/facturacion`; frontend: `src/features/facturas` |
| Comunicación | Email, soporte, notificaciones, Web Push y Socket.IO | Backend: `src/modules/email-management`, `src/modules/notifications`; frontend: `src/features/admin-email`, `src/features/notifications` |
| Administración | Usuarios, contenido, reportes, auditoría, backups y operación | Backend: `src/modules/admin` y módulos propietarios; frontend: `src/features/admin-*` |

## Documentación especializada

- Arquitectura backend: [`expastore-backend/docs/BACKEND_ARCHITECTURE.md`](https://github.com/expastore/expastore-backend/blob/main/docs/BACKEND_ARCHITECTURE.md).
- Arquitectura frontend: [`expastore-frontend/docs/FRONTEND_ARCHITECTURE.md`](https://github.com/expastore/expastore-frontend/blob/main/docs/FRONTEND_ARCHITECTURE.md).
- Módulos backend: [`expastore-backend/docs/modules/`](https://github.com/expastore/expastore-backend/tree/main/docs/modules).
- Estado de seguridad transversal: [`SECURITY_STATUS.md`](../../SECURITY_STATUS.md).

## Regla de mantenimiento

Actualizar este mapa solo cuando cambien los límites entre repositorios o los
dominios principales. Los nombres exactos de endpoints, archivos internos y
componentes deben comprobarse en la fuente propietaria.
