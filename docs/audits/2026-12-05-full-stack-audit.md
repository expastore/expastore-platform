# Auditoría técnica integral de frontend y backend

Fecha: 2026-12-05.

## Naturaleza del documento

Esta auditoría es una fotografía histórica y verificable del árbol de trabajo
revisado el 2026-12-05. No reemplaza el estado vivo de seguridad en
[`SECURITY_STATUS.md`](../../SECURITY_STATUS.md) ni el trabajo futuro de
[`docs/plans/ROADMAP.md`](../plans/ROADMAP.md).

El análisis cubre código, arquitectura, contrato HTTP, pruebas, cobertura,
dependencias, build, CI, seguridad, rendimiento y preparación operativa. No se
hicieron despliegues, migraciones, escrituras en bases de datos ni llamadas a
proveedores reales.

## Nota de seguimiento del 2026-12-05

Después de cerrar la fotografía inicial se aplicaron y comprobaron las
siguientes correcciones. Los datos originales se conservan debajo como
evidencia histórica:

| Hallazgo | Resultado posterior |
| --- | --- |
| FSA-002 | Backend `86d6baa` y frontend `7dfea0e` fijaron Node `24.22.3` y pnpm `11.4.0` también para Corepack/devEngines; la instalación congelada se repitió con esas versiones. |
| FSA-003 | `042e4b0` elevó el mínimo backend a 35% lines/statements, 21% branches y 28% functions. La deuda no desapareció, pero CI ya no puede volver a los mínimos anteriores. |
| FSA-004 | `5227105` añadió cobertura global real del frontend, separada de la cobertura crítica: 1,38% statements, 1,31% branches, 1,07% functions y 1,36% lines. `de0c26b` añadió un smoke real de solo lectura y workflow manual con URLs explícitas. La ejecución contra los dominios conocidos falló: `/login` no presentó el formulario y la API respondió `404 Application not found`; la integración externa permanece pendiente hasta reactivar/configurar el backend. |
| FSA-005/FSA-006 | Backend `2c604f2` y frontend `32d6657` hicieron monotónicos los baselines: toda reducción exige bajar el máximo y toda excepción que ya cumpla el límite debe retirarse. Se eliminaron tres excepciones frontend obsoletas; la descomposición del resto continúa como deuda gradual. |
| FSA-007 | `9cca5c9` incorporó arquitectura y `lint:strict` como pasos explícitos de CI frontend. |
| FSA-008 | `fad7c63` convirtió los 776 usos observados en un ratchet obligatorio: el gate falla tanto ante crecimiento como ante una reducción no consolidada. La deuda existente no se presenta como eliminada. |
| FSA-009 | `fe9b682` migró a Jest `30.5.2`; audit completo limpio, typecheck y 185 suites/931 pruebas aprobadas. |
| FSA-010 | `769c919` sustituyó el único uso de Recharts por gráficos nativos accesibles y retiró la dependencia. El total bajó de 3.718,2 a 3.295,6 KiB (−422,6 KiB) y el límite se estrechó de 4.096 a 3.840 KiB. |

El dictamen de producción continúa en **NO-GO** por FSA-001: estos cambios
mejoran el candidato y sus guardrails, pero no sustituyen staging, restore,
proveedores ni un smoke autenticado con infraestructura activa.

## Nota de seguimiento del 2026-12-06

El hallazgo FSA-008 quedó resuelto en el backend en `dbadc81` (incluye la
implementación culminada en `d0a5aec`): el conteo de tokens explícitos
`any` dentro de `src/**/*.ts` bajó de 776 a 0 y
`code-health-baseline.json` fija `explicitAnyMaximum` en 0. El guard se
endureció para detectar también formas que el patrón anterior omitía, como
`Record<string, any>`.

La verificación se ejecutó con Node `24.22.3` y comprendió `pnpm test`
(187 suites y 941 pruebas aprobadas), `pnpm run typecheck`,
`pnpm run check:architecture`, `pnpm run check:code-health` y
`git diff --check`. La fila FSA-008 de la fotografía original se conserva
debajo sin alterar como evidencia del estado observado el 2026-12-05.

Los hallazgos de cobertura FSA-003 y FSA-004 también avanzaron el 2026-12-06,
sin considerarse cerrados todavía. Backend `67416a1` y `7c2d45e` agregaron 41
casos sobre validación de promociones y datos de facturación del checkout. La
medición global subió a 35,68% statements, 23,22% branches, 28,66% functions y
36,15% lines; los mínimos CI quedaron en 35,6%, 23,1%, 28,6% y 36,1%,
respectivamente. La suite aprobó 188 archivos y 982 pruebas con Node `24.22.3`.

Frontend `818424f` y `3f25778` incorporaron 43 pruebas de reglas de producto,
reportes, catálogo, perfil, hero y clientes HTTP de órdenes y cupones. El perfil
crítico pasó de 10 a 16 archivos y conserva 97,55% statements, 90,84% branches,
100% functions y 97,95% lines. La medición global completa subió a 3,04%
statements, 3,10% branches, 2,23% functions y 3,02% lines; sus mínimos CI se
elevaron a 2,9%, 3%, 2,1% y 2,9%. Aprobaron 125 pruebas, typecheck, lint
estricto, arquitectura, salud de código y build.
FSA-004 sigue pendiente por la cobertura global aún baja y por el smoke real
front-back que requiere infraestructura activa.

## Cierre de FSA-003 y FSA-004 — 2026-12-06

La nota anterior conserva el estado intermedio observado durante la remediación.
Posteriormente, ambos hallazgos alcanzaron sus criterios de aceptación iniciales:

- **FSA-003 — Resuelto.** Backend `594e001` añadió cobertura de controladores,
  servicios, normalización de contenido, readiness, inventario OpenAPI, filtros y
  promociones. `pnpm run test:coverage:ci` aprobó 200 suites y 1.064 pruebas con
  41,26% statements, 30,00% branches, 35,99% functions y 41,40% lines. Los
  umbrales globales de Jest quedaron fijados en 40%, 30%, 35% y 40%,
  respectivamente. También aprobaron typecheck, arquitectura y code-health.
- **FSA-004 — Resuelto en alcance técnico.** Frontend `de966fa` amplió el perfil
  crítico de 16 a 22 archivos con auth, direcciones, carrito, pagos y atributos.
  Las 140 pruebas obtuvieron 97,45% statements, 90,30% branches, 99,42%
  functions y 97,65% lines en ese perfil. El ratchet sobre todo `src` quedó en
  3,7% statements, 3,3% branches, 3% functions y 3,7% lines; la medición fue
  3,75%, 3,37%, 3,09% y 3,73%.
- Frontend `5c3b58f` incorporó la matriz Desktop Chromium, Chromium móvil y
  Firefox. La suite con backend simulado aprobó 71/71 escenarios. El smoke sin
  interceptar `/api/v1` aprobó 9/9 contra frontend local, backend Express real y
  PostgreSQL: además de carga frontend, CSRF, productos y métodos de pago,
  verificó que un producto obtenido del API se renderizara en el catálogo en los
  tres perfiles. El mismo cambio corrigió mediante detección de capacidades una
  advertencia real de `PerformanceObserver` encontrada en Firefox.

La ejecución adicional contra `https://www.expastore.com` confirmó que el
frontend público carga, pero los dominios conocidos de API responden `404
Application not found`. Esta indisponibilidad no invalida el cierre técnico de
FSA-004: permanece como evidencia operativa pendiente dentro de FSA-001 y debe
revalidarse en staging/producción cuando se reactive o reasigne el servicio.

En la reverificación final del 2026-12-06 quedaron cerrados FSA-006, FSA-007,
FSA-009 y FSA-010. Los guards monotónicos de tamaño aprobaron en ambos
repositorios y las cinco pruebas específicas del backend confirmaron que toda
reducción obliga a ajustar el baseline y que una excepción que vuelve a cumplir
el límite debe retirarse. El workflow frontend ejecuta `release:check` —que
incluye `check:code-health`—, `check:architecture` y `lint:strict`.

El build de producción y `check:bundle` aprobaron con 139 chunks y 3.295,6 KiB
de JavaScript frente a un presupuesto de 3.840 KiB (85,8% de consumo, contra
90,8% en la fotografía original). La versión efectiva de Jest es `30.5.2` y
tanto `pnpm audit --audit-level moderate` como
`pnpm audit --prod --audit-level moderate` finalizaron sin vulnerabilidades
conocidas. FSA-005 permanece como deuda de descomposición gradual: se cerró el
defecto del guard, no todas las excepciones de tamaño existentes.

## Alcance y reproducibilidad

Repositorios y referencias observadas:

| Repositorio | Commit base | Rama | Estado del árbol |
| --- | --- | --- | --- |
| Plataforma | `f475d969d4fff31ba561f7f34887a81bf5e5d267` | `codex/architecture-phase-4` | limpio antes de crear esta auditoría |
| Backend | `874ed60eca36858a919a0c1e54b8e7f7265bcdf4` | `codex/architecture-phase-4` | cambios locales en OpenAPI, baseline y gate de deriva |
| Frontend | `95dce42471ec2fab91dec30e2708e1c75a517d0d` | `codex/architecture-phase-4` | cambios locales en atributos y una prueba nueva sin seguimiento |

Por existir cambios locales, los resultados describen el contenido exacto del
workspace y no un commit reproducible por sí solo. Antes de tratarlo como
candidato de release se deben revisar, separar y commitear esos cambios.

El shell de la sesión informó Node.js `24.16.0` y pnpm `12.25.1`, mientras ambos
repositorios exigen Node.js `>=24.22.3 <25` y declaran pnpm `11.4.0`. Todos los
gates ejecutados finalizaron, pero esta diferencia impide afirmar que el árbol
local modificado fue validado exactamente con el runtime soportado. La
auditoría local anterior sí conserva evidencia de CI sobre el runtime fijado,
pero corresponde a commits sin estos cambios locales.

## Resumen ejecutivo

El producto tiene una base técnica sólida y controles poco comunes en proyectos
de este tamaño: arquitectura automatizada, contrato OpenAPI con deriva cero,
protecciones de seguridad específicas, build reproducible, cobertura crítica
del frontend, suites extensas y pruebas operativas locales históricas.

No se confirmó una vulnerabilidad crítica o alta nueva en dependencias de
producción. `pnpm audit --prod --audit-level=moderate` no encontró
vulnerabilidades en el backend y el audit completo del frontend quedó limpio.

El resultado no es, sin embargo, un `GO` de producción. Los bloqueos y riesgos
principales son:

1. staging y proveedores externos siguen sin evidencia vigente;
2. el árbol auditado no está commiteado y se validó con versiones locales fuera
   de la matriz soportada;
3. la cobertura global del backend es baja, especialmente en ramas;
4. la cobertura alta del frontend se aplica solo a diez archivos y sus E2E
   sustituyen el backend por mocks;
5. los baselines de tamaño permiten regresiones en archivos que ya fueron
   reducidos;
6. CI frontend no ejecuta el lint estricto que sí pasa manualmente;
7. persiste deuda significativa de tamaño y tipos en el backend.

Dictamen:

- **calidad local:** aprobada con observaciones;
- **seguridad de dependencias de runtime:** aprobada localmente;
- **preparación para staging:** sí, después de consolidar los cambios y repetir
  gates con el runtime soportado;
- **producción:** **NO-GO** hasta completar evidencia externa y smoke real.

## Controles ejecutados

### Backend

| Control | Resultado comprobado |
| --- | --- |
| `pnpm run release:check` | aprobado con una advertencia: Redis no está configurado en esta sesión |
| arquitectura | aprobado |
| code-health | aprobado; solo impide que la deuda registrada crezca |
| seguridad SQL | aprobado; sin interpolación dinámica en queries/literals |
| OpenAPI | 516 operaciones, 419 paths, 456 llamadas frontend y 0 discrepancias |
| SDK generado | aprobado |
| typecheck | aprobado |
| build | aprobado |
| suite y cobertura | 185 suites y 929 pruebas aprobadas |
| cobertura global | 35,23% statements; 21,36% branches; 28,41% functions; 35,63% lines |
| audit completo | falla con 3 advisories moderados transitivos en `glob`/`minimatch` desde Jest 29 |
| audit de producción | sin vulnerabilidades conocidas |

Los mensajes de credenciales ausentes para Safe Browsing, PayPal y otros
proveedores aparecieron dentro de escenarios de prueba controlados y no hicieron
fallar la suite.

### Frontend

| Control | Resultado comprobado |
| --- | --- |
| release check | aprobado |
| arquitectura final FSD | aprobada; sin carpetas legacy |
| code-health | aprobado sobre 639 archivos y 23 specs E2E |
| typecheck | aprobado |
| lint estricto | aprobado con cero advertencias |
| build | aprobado; 3.963 módulos transformados |
| presupuesto | aprobado; 140 chunks y 3.718,2 KiB de JavaScript |
| unitarias/integración | 8 archivos y 80 pruebas aprobadas |
| cobertura configurada | 96,32% statements; 91,27% branches; 100% functions; 97% lines |
| Playwright | 57/57 escenarios aprobados en Chromium Desktop |
| audit completo | sin vulnerabilidades conocidas |

La cobertura porcentual del frontend no representa los 639 archivos: la lista
de `vitest.config.ts` incluye únicamente diez archivos críticos.

## Lo que está bien

### 1. Contrato HTTP y consumidores sincronizados

El gate `check:openapi:sync` compara runtime, contrato y frontend, no solo la
validez sintáctica del YAML. El árbol actual contiene 516 operaciones y no
presenta deriva. Todas tienen `operationId` y al menos un tag; Redocly valida el
contrato sin advertencias y el SDK TypeScript se genera y compila.

Esto reduce de forma objetiva el riesgo de rutas inexistentes, verbos distintos
o consumidores frontend sin documentación. El gate nuevo también detecta
llamadas exclusivas del frontend y ya no admite una allowlist que oculte deuda.

### 2. Seguridad de aplicación con defensas en profundidad

La revisión del montaje y las regresiones confirma:

- `helmet`, CORS explícito, límites de body, CSRF y contexto por request;
- tokens web en cookies `httpOnly`, con `secure` y `sameSite` dependientes del
  entorno; el frontend conserva solo un indicio de sesión, no el token;
- diagnóstico profundo protegido con `requirePrivilegedAdmin`;
- Swagger oculto por defecto en producción;
- firmas de PayPal verificadas con el endpoint del proveedor y PayPhone con
  middleware específico;
- regresiones de IDOR, autorización, webhooks, uploads, cupones, inventario,
  sesiones, concurrencia, SQL y migraciones dentro de la suite;
- Gitleaks separado en CI y Dependabot para npm, Actions y Docker según el
  repositorio.

El audit productivo del backend y el audit completo del frontend no reportaron
vulnerabilidades conocidas.

### 3. Arquitectura automatizada

Backend aplica fronteras modulares y pruebas específicas sobre adapters,
controllers y capacidades críticas. Frontend completó la estructura FSD y el
gate final bloquea la reaparición de carpetas legacy y dependencias de capa no
permitidas. TypeScript estricto está activo en ambos repositorios.

Estos controles pasan en el árbol actual. En frontend no se encontraron usos
explícitos de `any` con el patrón revisado.

### 4. Pirámide de pruebas existente

El backend tiene 929 pruebas con regresiones concretas de seguridad, dominio y
contrato. El frontend combina Vitest/Testing Library con 57 recorridos de UI,
incluidos login passwordless, sesiones entre pestañas, catálogo, carrito,
checkout, administración, pagos mockeados y sanitización de contenido.

Las pruebas no son solo snapshots: verifican comportamiento observable,
contratos y errores. La cobertura crítica frontend supera los umbrales de 90%
en statements/functions/lines y 85% en branches.

### 5. Build, división de código y controles de entrega

Ambos builds pasan. El frontend divide el producto en 140 chunks; ningún chunk
supera el límite vigente de 700 KiB. Backend compila, copia migraciones y
seeders, y puede regenerar el cliente tipado desde OpenAPI.

CI usa instalación congelada, Node desde `.nvmrc`, cobertura obligatoria y
escaneo de secretos. La auditoría local previa también dejó evidencia de
PostgreSQL desde cero, backup/restore, Redis compartido, health checks,
reinicio de contenedor y carga; esa evidencia es histórica y no sustituye
staging.

## Hallazgos y riesgos

| ID | Severidad | Categoría | Evidencia | Impacto | Estado |
| --- | --- | --- | --- | --- | --- |
| FSA-001 | Alta | Operación | `SECURITY_STATUS.md` mantiene pendientes staging, migraciones, restore, SMTP/IMAP, pagos, tracking, alertas y smoke autenticado | no existe evidencia suficiente para un release productivo | Pendiente externo |
| FSA-002 | Media | Reproducibilidad | árboles backend/frontend modificados; Node `24.16.0` y pnpm `12.25.1` frente a Node `>=24.22.3` y pnpm `11.4.0` | los resultados locales no corresponden a un commit ni a la matriz exacta soportada | Pendiente local |
| FSA-003 | Media | Pruebas backend | cobertura global 35,63% lines y 21,36% branches; mínimos CI de 25% lines/statements, 19% functions y 12% branches | una regresión puede entrar en caminos poco ejercitados aunque las 929 pruebas pasen | Pendiente |
| FSA-004 | Media | Pruebas frontend | cobertura limitada a 10 archivos; E2E intercepta `**/api/v1/**`; solo Chromium Desktop | no se demuestra integración real front-back, compatibilidad móvil ni otros motores | Pendiente |
| FSA-005 | Media | Mantenibilidad | 76 excepciones de tamaño backend y 114 frontend; 28 páginas con import directo de API permitido | cambios en archivos grandes son más costosos y propensos a efectos laterales | Pendiente |
| FSA-006 | Media | Guardrails | `ShippingStep.tsx` bajó de baseline 555 a 123 líneas, pero la excepción permanece; `MyOrdersPage.tsx` conserva 331 frente a 172 y `product-search.service.ts` 533 frente a 472 | el gate permite que archivos reducidos vuelvan a crecer hasta el máximo histórico sin fallar | Defecto confirmado del gate |
| FSA-007 | Media | CI frontend | el workflow ejecuta release, build, coverage y E2E, pero no `lint:strict`; `check:architecture` tampoco aparece como paso explícito | una infracción ESLint puede aprobar CI aunque hoy el lint manual esté limpio | Pendiente |
| FSA-008 | Media/Baja | Tipos backend | 776 usos explícitos de `any` en 185 archivos; concentración en reportes, búsqueda, warranty, email y puertos admin | `strict: true` pierde valor en fronteras donde se omite la comprobación estática | Pendiente gradual |
| FSA-009 | Baja | Dependencias de desarrollo | tres advisories moderados en `glob`/`minimatch` heredados por Jest 29; `audit --prod` limpio | afecta tooling sobre entradas locales, no el runtime desplegado; impide un audit completo limpio | Pendiente de migrar Jest |
| FSA-010 | Media/Baja | Rendimiento frontend | 3.718,2 KiB de 4.096 KiB permitidos (90,8%); `charts-vendor` 574,35 KiB y `editor-vendor` 450,57 KiB | poco margen antes de fallar el presupuesto y coste de descarga en rutas pesadas | Pendiente preventivo |
| FSA-011 | Baja | Accesibilidad/compatibilidad | Playwright configura un único proyecto Desktop Chrome y no existe un gate axe/WCAG | problemas de teclado, semántica o motores alternos pueden pasar sin detección | Pendiente |

### Detalle de mantenibilidad

Los mayores archivos backend observados incluyen:

- `product.model.ts`: 916 líneas;
- `admin-reports.service.ts`: 837;
- `sensitive-change-authorization.service.ts`: 813;
- `support-ticket.service.ts`: 798;
- `coupon.service.ts`: 788;
- `admin-orders.controller.ts`: 765;
- `order.controller.ts`: 750.

En frontend, excluyendo diccionarios i18n generados o de datos:

- `AdminOrdersPage.tsx`: 1.009 líneas;
- `OrderDetailsModal.tsx`: 990;
- `AdminPriceCalculator.tsx`: 900;
- `TicketDetailsModal.tsx`: 891;
- `PromotionForm.tsx`: 874;
- `AdminCoupons.tsx`: 847.

El problema no es únicamente el número de líneas: el baseline actual aprueba
si un archivo legado no supera su máximo histórico. No exige bajar deuda y no
retira automáticamente una excepción cuando un archivo ya cumple el límite.

### Alcance real de los E2E

Los 57 E2E son valiosos para UI y flujos, pero `installMockApi` intercepta la
superficie `/api/v1`. También se mockean los SDK de PayPal y PayPhone. Por lo
tanto, “57/57” demuestra el comportamiento del frontend ante contratos
simulados, no que frontend, backend, PostgreSQL, Redis y proveedores funcionen
juntos. Esa demostración pertenece al smoke autenticado de staging aún
pendiente.

### Dependencias desactualizadas

`pnpm outdated --long` mostró actualizaciones patch/minor disponibles y varias
migraciones major. No se recomienda actualizar majors en bloque. Los cambios de
Express 4 a 5, Jest 29 a 30, React 18 a 19, ESLint 8 a 10, Tailwind 3 a 4,
node-fetch 2 a 3 e ioredis 5 a 6 requieren sprints separados con pruebas de
compatibilidad. Las actualizaciones patch de DOMPurify, React Router, Vite,
Playwright, Nodemailer y Mailparser son candidatas a una actualización pequeña
después de revisar changelogs.

## Plan objetivo de mejora

### P0 — Antes de producción

1. **Consolidar el candidato**
   - separar y revisar los cambios locales de OpenAPI y atributos;
   - commitear cada repositorio con propósito único;
   - instalar Node `24.22.3` y pnpm `11.4.0` exactamente;
   - repetir gates desde árboles limpios.

   Criterio de aceptación: tres árboles limpios, hashes registrados, CI y
   Secret Scan verdes sobre esos hashes.

2. **Validar staging real**
   - aplicar migraciones tras backup;
   - probar restore y rollback;
   - ejecutar Redis distribuido, alertas, SMTP/IMAP, PayPal, PayPhone, tracking
     y Cloudinary solo con recursos descartables;
   - completar smoke autenticado de catálogo, carrito, checkout, pagos,
     pedidos y administración.

   Criterio de aceptación: evidencia fechada, logs sin secretos, resultados de
   probes y aprobación funcional; solo entonces reevaluar el `NO-GO`.

### P1 — Próximo ciclo de calidad

3. **Elevar cobertura backend por riesgo**
   - priorizar auth/sesiones, órdenes, pagos/webhooks, cupones, inventario,
     uploads y permisos;
   - subir los mínimos globales en incrementos pequeños y monotónicos;
   - exigir al menos 80% de líneas y 70% de ramas en módulos críticos nuevos o
     modificados, sin perseguir cobertura de código puramente declarativo.

   Criterio de aceptación inicial: cobertura global >=40% líneas/statements,
   >=30% branches y >=35% functions, con umbrales CI actualizados y sin excluir
   lógica ejecutable adicional.

4. **Ampliar la pirámide frontend**
   - incorporar servicios y componentes de auth, carrito, checkout, atributos,
     pagos, órdenes y administración al set unitario;
   - separar claramente pruebas unitarias de los recorridos Playwright;
   - añadir un smoke staging sin interceptar `/api/v1`;
   - agregar al menos un viewport móvil y Firefox o WebKit.

   Criterio de aceptación: cobertura reportada por feature crítica, smoke
   front-back real y matriz mínima Desktop Chrome + móvil + segundo motor.

5. **Corregir los guardrails de deuda**
   - hacer fallar el gate si una excepción ya quedó bajo el límite;
   - reducir el máximo registrado al valor actual después de cada refactor;
   - eliminar imports directos de API desde páginas por lotes de dominio;
   - descomponer primero los archivos con alta criticidad y frecuencia de
     cambio, no simplemente los más largos.

   Criterio de aceptación: sin excepciones obsoletas y tendencia decreciente
   registrada por repositorio.

6. **Cerrar el hueco de CI frontend**
   - añadir `pnpm run lint:strict` al workflow;
   - ejecutar explícitamente `pnpm run check:architecture` o documentar por qué
     el gate final lo sustituye completamente;
   - añadir audit de producción como control de release y audit completo como
     señal programada, para evitar fallos por advisories exclusivamente dev.

   Criterio de aceptación: una infracción ESLint intencional en una rama de
   prueba hace fallar CI y luego se revierte.

7. **Reducir `any` en fronteras backend**
   - empezar por puertos, DTOs y respuestas externas de reportes, búsqueda,
     email y warranty;
   - usar `unknown` más validación Zod o type guards en entradas externas;
   - medir usos explícitos y bloquear crecimiento neto.

   Criterio de aceptación: baseline cuantificado, cero `any` nuevo y reducción
   por módulo sin casts masivos.

### P2 — Rendimiento y evolución

8. **Presupuesto por ruta y carga inicial**
   - medir gzip/Brotli de la carga inicial y rutas críticas;
   - cargar charts y editor solo en rutas que los necesitan;
   - fijar presupuesto de entrada, no solo 4 MiB totales.

9. **Tooling y dependencias**
   - actualizar primero patches/minors;
   - migrar Jest 29 a 30 en un sprint aislado para retirar los advisories;
   - planificar majors de runtime de uno en uno con contrato y rollback.

10. **Accesibilidad automatizada**
    - añadir axe sobre login, catálogo, PDP, checkout y administración;
    - probar teclado, foco, nombres accesibles y contraste;
    - conservar validación manual con lector de pantalla para los flujos clave.

## Conclusión

ExpaStore no está en una situación de “código roto”: todos los gates funcionales
ejecutados pasan, el contrato está sincronizado y no hay vulnerabilidades
conocidas en dependencias productivas según los audits realizados. La debilidad
principal es la diferencia entre buena validación local y evidencia suficiente
de producción.

El siguiente salto de calidad no requiere una reescritura. Requiere consolidar
el árbol actual, validar con el runtime fijado, cerrar staging real, ampliar
cobertura donde el riesgo es mayor y hacer que los guardrails reduzcan deuda en
vez de limitarse a congelar máximos históricos.
