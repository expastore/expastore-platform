# Profesionalización incremental de ExpaStore

Fecha: 2026-11-21.

Estado: plan completado el 2026-11-24; fases 0–5 implementadas.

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
| Frontend | 118 excepciones de tamaño, 28 páginas con API directa y 22 specs E2E protegidas. |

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

Estado: implementada el 2026-11-22.

- [x] dividir variantes por escritura, consulta, inventario y merchandising;
- [x] encapsular persistencia backend por capacidades enfocadas;
- [x] conservar `product-variant.service.ts` como fachada pública compatible;
- [x] separar estado, reglas y UI del editor frontend;
- [x] introducir pruebas frontend para generación de combinaciones, conservación
  de ediciones y cambios masivos;
- [x] retirar las excepciones de tamaño de las dos fachadas refactorizadas.

Resultado:

- backend: `product-variant.service.ts` pasó de 1.044 a 160 líneas; siete
  módulos enfocados contienen tipos, helpers y capacidades, todos bajo el límite
  aplicable;
- frontend: `VariantsSection.tsx` pasó de 1.171 a 38 líneas; el estado vive en
  `useVariantsSection`, las reglas puras en `model` y cinco bloques visuales en
  `ui/variants`;
- la deuda registrada bajó de 87 a 86 excepciones en backend y de 118 a 117 en
  frontend; el mínimo E2E protegido subió de 22 a 23 especificaciones.

Commits propietarios:

- backend: `218458a`;
- frontend: `625d06d`.

Validación local:

- backend: tipos, arquitectura y code health en verde; 172 suites y 885 pruebas;
- frontend: tipos, arquitectura, lint de los archivos de fase, build y presupuesto
  de bundle en verde; 4/4 pruebas enfocadas de productos y variantes;
- el ratchet global frontend conserva dos alertas pertenecientes a cambios
  concurrentes no incluidos en esta fase: `WarrantyPage.tsx` y
  `MyOrdersPage.tsx`.

## Fase 2 — Órdenes, checkout y pagos

Estado: implementada el 2026-11-22.

- [x] separar cálculo, creación, confirmación, reutilización y persistencia;
- [x] conservar las fachadas y contratos HTTP existentes;
- [x] mantener reservas de stock, transacciones, locks e idempotencia;
- [x] conservar PayPal, Payphone y transferencias detrás de sus adaptadores;
- [x] desacoplar auditoría y notificaciones mediante `ORDER_CREATED` durable;
- [x] adelgazar el orquestador frontend y proteger los flujos críticos E2E.

Resultado:

- `order-checkout.service.ts` pasó de 919 a 196 líneas;
- `order-creation.service.ts` pasó de 643 a 171 líneas;
- `checkout-draft.service.ts` pasó de 939 a 40 líneas;
- las capacidades extraídas permanecen por debajo de 300 líneas y tienen
  guardrails arquitectónicos;
- `useCheckoutPage.ts` pasó de 501 a 348 líneas y sus selecciones viven en un
  hook enfocado de 145 líneas;
- la deuda registrada bajó de 86 a 83 excepciones backend y de 117 a 116
  excepciones frontend.

Commits propietarios:

- backend: `afa4616`;
- frontend: `6f53935`.

Validación local:

- backend: arquitectura, tipos y code health en verde; 173 suites y 893 pruebas;
- frontend: tipos, arquitectura, lint de fase, build y presupuesto de bundle en
  verde; 14/14 pruebas enfocadas de checkout, transferencia, PayPal y Payphone;
- el ratchet global frontend conserva únicamente dos alertas de cambios
  concurrentes no incluidos: `WarrantyPage.tsx` y `MyOrdersPage.tsx`.

## Fase 3 — Autenticación y seguridad

Estado: implementada el 2026-11-23.

- [x] dividir adapters por caso de uso;
- [x] separar sesión, 2FA, dispositivos y recuperación;
- [x] separar incidentes y evaluación de riesgo de la gestión de dispositivos;
- [x] aumentar caracterización de refresh, CSRF y expiración;
- [x] retirar las excepciones de tamaño de las tres fachadas refactorizadas.

Resultado:

- `sequelize-auth-management.adapter.ts` pasó de 890 a 88 líneas y delega en
  registro, login, recuperación, sesión, 2FA y perfil;
- `sequelize-auth-login.adapter.ts` pasó de 441 a 17 líneas; la solicitud de PIN,
  verificación, bloqueo y creación de sesión viven en capacidades enfocadas;
- `account-security.service.ts` pasó de 769 a 111 líneas y conserva su API como
  fachada sobre dispositivos, incidentes y resumen de riesgo;
- todas las capacidades extraídas permanecen por debajo de 300 líneas;
- la deuda registrada bajó de 83 a 80 excepciones backend;
- se añadieron regresiones para refresh sin expiración, refresh sin rotación y
  rechazo de orígenes hostiles aunque presenten un par CSRF válido.

Commit propietario:

- backend: `3c8b6c8`;
- frontend: sin cambios propios; la arquitectura de sesión ya estaba separada y
  se validó sin preparar los cambios concurrentes existentes.

Validación local:

- backend: arquitectura, tipos y code health en verde; 173 suites y 896 pruebas;
- frontend: arquitectura, tipos, lint estricto, build y presupuesto de bundle en
  verde; 2/2 pruebas de coordinación de sesión y logout, además de los escenarios
  de refresh tras 401 y recuperación CSRF de la caracterización base;
- la prueba E2E de seguridad de cuenta conserva una expectativa de texto
  desactualizada frente a cambios frontend concurrentes no incluidos en la fase;
- el ratchet global frontend conserva las dos alertas concurrentes ya registradas
  en `WarrantyPage.tsx` y `MyOrdersPage.tsx`.

## Fase 4 — Administración

Estado: completada el 2026-11-24. El alcance fue una migración incremental de
las fronteras principales; los monolitos internos que permanecen se conservan
como deuda explícita y no como modelo para código nuevo.

- [x] cupones y promociones;
- [x] usuarios y seguridad — backend;
- [x] usuarios y seguridad — frontend principal;
- [x] tickets y garantías;
- [x] contenido y email — fachada backend;
- [x] reportes y dashboard — frontera backend.

Primer bloque — usuarios y seguridad backend:

- `admin-users.service.ts` pasó de 905 a 127 líneas;
- `admin-users.controller.ts` pasó de 473 a 67 líneas;
- consultas, escritura de perfil y roles, ciclo de vida, seguridad y transporte
  HTTP quedaron en capacidades enfocadas entre 53 y 178 líneas;
- se conservaron el puerto público, las rutas, la auditoría, la anonimización,
  las notificaciones y el lock transaccional del último `super_admin`;
- la deuda registrada bajó de 80 a 78 excepciones backend;
- arquitectura, tipos, code health y 173 suites / 896 pruebas quedaron en verde.

Commit propietario del primer bloque:

- backend: `d2de3d5`.

Bloques adicionales:

- usuarios frontend: `AdminUsersPage.tsx` pasó de 549 a 86 líneas y
  `UserFormModal.tsx` de 438 a 81; estado, filtros, tabla, modelo y secciones de
  formulario quedaron separados. Commit frontend: `7f01d94`;
- email backend: `email-management.service.ts` quedó como fachada sobre envío
  seguro y consultas/estadísticas; se conservaron el pipeline fail-closed y los
  headers de threading. Commit backend: `d4ffd8d`;
- la deuda backend bajó de 78 a 77 excepciones y la frontend retiró dos
  excepciones del dominio de usuarios.

Cierre de fronteras administrativas:

- cupones y promociones ya entran por casos de uso, puertos y adapters en sus
  composition roots; la evaluación de promociones está aislada tras
  `PromotionEvaluator`;
- tickets de soporte ya están ensamblados mediante casos de uso en el módulo de
  email; garantías ahora expone un puerto administrativo y un adapter, por lo
  que su controller dejó de depender del servicio concreto;
- reportes y dashboard ahora usan la misma frontera de puerto, casos de uso y
  adapter desde `admin.module.ts`;
- una regresión estructural impide que los controllers de reportes y garantías
  vuelvan a importar sus servicios concretos y limita a 100 líneas cada nueva
  frontera;
- `coupon.service.ts`, `promotion-engine.service.ts`,
  `support-ticket.service.ts`, `admin-warranty.service.ts` y
  `admin-reports.service.ts` continúan registrados como deuda de tamaño. Su
  separación interna pertenece a iteraciones posteriores y no debe ampliar su
  superficie pública.

Commit propietario del cierre:

- backend: `5fcf78e`.

Validación final de la fase:

- backend: arquitectura, tipos y code health en verde;
- pruebas enfocadas de usuarios, cupones, promociones, tickets, garantías y
  reportes: 16 suites y 50 pruebas en verde antes del cierre de fronteras;
- suite completa posterior: 174 suites y 900 pruebas en verde;
- frontend de usuarios: arquitectura, TypeScript y lint del dominio en verde en
  el commit `7f01d94`; los cambios concurrentes ajenos de checkout, dashboard,
  pedidos y garantías no se prepararon ni se incluyeron.

## Fase 5 — Calidad operativa

Estado: completada el 2026-11-24. Es la fase final del plan.

- [x] contratos generados desde OpenAPI;
- [x] métricas y trazabilidad de checkout y pagos;
- [x] presupuestos de rendimiento;
- [x] revisión recurrente de dependencias y observabilidad;
- [x] runbook transversal y limpieza de artefactos regenerables.

Resultado:

- `openapi-typescript` quedó fijado en backend y `release:check` regenera el SDK
  y compila el cliente de control en modo estricto;
- checkout y pagos emiten telemetría correlacionada por `requestId`, con estado,
  duración, resultado, p95 y presupuesto excedido;
- el panel de auditoría administrativa muestra el resumen y las operaciones
  recientes sin mezclar esta lógica con la página principal;
- los presupuestos iniciales son 2.000 ms para checkout y 3.000 ms para pagos,
  configurables por entorno;
- `build:check` del frontend aplica automáticamente el presupuesto de bundle de
  700 KiB por chunk y 4 MiB total;
- backend y frontend revisan semanalmente dependencias npm y mensualmente
  GitHub Actions mediante Dependabot;
- el procedimiento vigente quedó en
  [`../operations/QUALITY_AND_OBSERVABILITY.md`](../operations/QUALITY_AND_OBSERVABILITY.md).

Commits propietarios:

- backend: `f2ae0df`;
- frontend: `2e7eec0`.

Validación final:

- backend: arquitectura, tipos, code health, sincronización OpenAPI y SDK en
  verde; 175 suites y 902 pruebas aprobadas;
- frontend: tipos, arquitectura y lint de fase en verde; build de producción y
  presupuesto aprobados con 131 chunks y 3.566,2 KiB de JavaScript total;
- el gate global frontend conserva únicamente las dos alertas concurrentes ya
  conocidas en `WarrantyPage.tsx` y `MyOrdersPage.tsx`; los archivos de esta
  fase no aumentan la línea base;
- se eliminaron `dist/` y `sdk/generated/` creados durante la verificación; son
  artefactos ignorados y totalmente regenerables;
- los cambios frontend concurrentes ajenos a esta fase permanecieron intactos y
  fuera del commit.

Con este cierre no quedan fases posteriores en este plan. La deuda arquitectónica
registrada continúa gobernada por los ratchets de salud de código y se atenderá
como trabajo incremental, no mediante una reescritura total.

## Definición de terminado por dominio

- comportamiento protegido antes del refactor;
- controller o página delgados;
- dependencias respetan las capas;
- línea base de deuda disminuye;
- contrato y documentación sincronizados;
- arquitectura, tipos, lint, build y pruebas en verde.
