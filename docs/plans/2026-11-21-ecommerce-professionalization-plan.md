# Profesionalización incremental de ExpaStore

Fecha: 2026-11-21.

Estado: fase 0 implementada localmente; fases 1–5 pendientes.

## Objetivo

Mejorar mantenibilidad, arquitectura, pruebas y operación sin reescribir el
ecommerce ni interrumpir la evolución del producto. Backend y frontend conservan
sus repositorios, contratos y validaciones propietarias.

## Estrategia

La evolución se realiza por dominios completos. Cada refactor conserva primero
el comportamiento y separa después responsabilidades. No se mezclan cambios
funcionales con reorganización estructural en el mismo paso.

## Fase 0 — Línea base y guardrails

Estado: implementada el 2026-11-21.

- [x] registrar archivos sobredimensionados de backend y frontend;
- [x] impedir que la deuda registrada crezca;
- [x] rechazar archivos nuevos por encima de los límites arquitectónicos;
- [x] impedir nuevos accesos directos a API desde páginas frontend;
- [x] proteger el mínimo actual de especificaciones E2E;
- [x] hacer efectiva en CI la cobertura mínima configurada del backend;
- [x] clasificar deuda real y excepciones declarativas;
- [x] integrar los controles en `release:check`;
- [x] retirar `COPILOT_SIGNING_SECRET` residual del workflow backend;
- [x] actualizar instrucciones y tracker frontend.

Línea base:

| Repositorio | Evidencia |
| --- | --- |
| Backend | 87 excepciones: 23 controllers, 55 services/adapters y 9 archivos de otra clase. |
| Frontend | 117 excepciones de tamaño, 28 páginas con API directa y 22 specs E2E protegidas. |

Commits propietarios:

- backend: `c932386`;
- frontend: `e85fd79`.

Validación local:

- backend: arquitectura y tipos en verde; 172 suites y 883 pruebas con cobertura
  de 33,54 % statements, 20,54 % branches, 27,48 % functions y 33,88 % lines;
- frontend: arquitectura, tipos, lint estricto, build y presupuesto de bundle en
  verde; el baseline limpio cumple el ratchet;
- la ejecución E2E sobre cambios de interfaz concurrentes detectó una prueba de
  seguridad de cuenta desactualizada. La corrección se verificó con 54/54, pero
  no se incluyó en esta fase porque depende de cambios frontend ajenos aún sin
  commit.

Fuentes propietarias:

- `expastore-backend/docs/CODE_HEALTH_BASELINE.md`;
- `expastore-frontend/docs/CODE_HEALTH_BASELINE.md`;
- los archivos `code-health-baseline.json` de cada repositorio.

## Fase 1 — Productos y variantes

- dividir variantes por atributos, precios, inventario e imágenes;
- encapsular persistencia backend por casos de uso;
- separar estado, validación y UI del formulario frontend;
- introducir pruebas unitarias frontend por dominio.

## Fase 2 — Órdenes, checkout y pagos

- separar creación, confirmación, cancelación y consulta;
- reforzar transacciones, locks e idempotencia;
- encapsular proveedores de pago;
- desacoplar notificaciones y auditoría mediante eventos internos.

## Fase 3 — Autenticación y seguridad

- dividir adapters por caso de uso;
- separar sesión, 2FA, dispositivos y recuperación;
- aumentar caracterización de refresh, CSRF y expiración.

## Fase 4 — Administración

Migrar incrementalmente cupones/promociones, usuarios/seguridad,
tickets/garantías, contenido/email y reportes/dashboard.

## Fase 5 — Calidad operativa

- contratos generados desde OpenAPI;
- métricas y trazabilidad de checkout y pagos;
- presupuestos de rendimiento;
- revisión recurrente de dependencias y observabilidad.

## Definición de terminado por dominio

- comportamiento protegido antes del refactor;
- controller o página delgados;
- dependencias respetan las capas;
- línea base de deuda disminuye;
- contrato y documentación sincronizados;
- arquitectura, tipos, lint, build y pruebas en verde.
