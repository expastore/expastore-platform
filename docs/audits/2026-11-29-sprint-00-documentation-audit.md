# Auditoría documental del Sprint 00

> Fotografía histórica del 2026-11-29. El estado vivo del proyecto se mantiene
> en [`PROJECT_MASTER.md`](../../PROJECT_MASTER.md) y
> [`SECURITY_STATUS.md`](../../SECURITY_STATUS.md).

## Fecha, alcance y fuentes

- Fecha: `2026-11-29` (`America/Guayaquil`).
- Repositorio raíz: rama `codex/architecture-phase-4`, commit inicial
  `0884c8e9e1e93a4d81aacd13f78eabd0a771ec6a`.
- Backend: commit inicial
  `f2ae0df2e3239472f846bccfd5f9275d2836b32b`.
- Frontend: commit inicial
  `2e7eec0bf6ccf1f2315204cfa773c8b835501467`, con cambios locales previos del
  usuario que no se modificaron ni descartaron.
- Alcance profundo: documentación transversal de la raíz y controles locales
  seguros. No se auditó exhaustivamente cada regla de negocio ni infraestructura
  productiva.

## Resultado de la revisión de `docs/`

Se encontraron cuatro clases de contenido que ya no debían mantenerse como
documentación vigente:

1. reportes OpenAPI generados, incluido un inventario de 686 KB, cuya fuente
   canónica y herramientas viven en el backend;
2. planes completados o sustituidos que seguían mezclados con trabajo futuro;
3. diseños preliminares de cuentas bancarias ya implementados y documentados
   canónicamente en el backend;
4. fichas funcionales con rutas de archivos anteriores a la migración FSD del
   frontend.

Se retiraron esas copias de la rama actual. Su historial permanece recuperable
en Git. Las auditorías fechadas se conservaron porque son evidencia histórica,
de acuerdo con `AGENTS.md`.

## Validaciones ejecutadas

| Repositorio | Validación | Resultado |
| --- | --- | --- |
| Backend | `pnpm run check:architecture` | Aprobada |
| Backend | `pnpm run check:code-health` | Aprobada |
| Backend | `pnpm run typecheck` | Aprobada |
| Backend | `pnpm test` | 175 suites, 902 pruebas aprobadas |
| Frontend | `pnpm run check:architecture` | Aprobada |
| Frontend | `pnpm run typecheck` | Aprobada |
| Frontend | `pnpm run check:code-health` | Falló por crecimiento local de `WarrantyPage.tsx` (688 → 699 líneas) y `MyOrdersPage.tsx` (331 → 353 líneas) |
| Frontend | `pnpm run test:e2e` | 56 de 57 aprobadas; falló `account-security.spec.ts` al no encontrar el encabezado inglés esperado |

La línea base inicial se ejecutó con Node.js `24.16.0`, mientras el backend aún
declaraba `>=22.12.0 <23`. Esta incompatibilidad motivó la decisión posterior
de runtime documentada a continuación.

### Decisión posterior de runtime

Después de esta línea base se decidió migrar ambos repositorios a Node.js
`>=24.22.3 <25`. No se adoptó 24.16.0 como objetivo porque la rama 24 recibió
security releases posteriores. Se alinearon localmente engines, `.nvmrc`, CI,
Docker, release checks y documentación.

La revalidación exacta se completó con el binario oficial Node.js `24.22.3`:
backend aprobó `release:check` y 175 suites con 902 pruebas; frontend aprobó
`build:check`, y su `release:check` y E2E reprodujeron únicamente los fallos ya
registrados (dos límites de tamaño y una prueba de encabezado, 56/57 E2E). La
imagen oficial `node:24.22.3-alpine` existe en el registro; el build Docker no
se ejecutó porque el daemon local no estaba disponible.

## Hallazgos

| ID | Hallazgo | Prioridad | Estado |
| --- | --- | --- | --- |
| DOC-001 | Índice y planes mezclaban estado vigente, trabajo completado y material sustituido | P2 | Corregido localmente; pendiente de commit |
| DOC-002 | Reportes OpenAPI generados duplicaban artefactos del backend | P2 | Corregido localmente; pendiente de commit |
| DOC-003 | Fichas modulares apuntaban a la arquitectura frontend legacy | P2 | Corregido localmente; pendiente de commit |
| ENV-001 | Runtime objetivo desactualizado frente a la rama 24 LTS | P1 | Corregido y revalidado localmente; pendiente de commit y CI |
| FE-001 | El guard de salud frontend detecta crecimiento en dos archivos modificados previamente | P1 | Pendiente en frontend |
| FE-002 | La E2E de seguridad de cuenta no encuentra el encabezado inglés esperado | P1 | Pendiente en frontend |
| OPS-001 | Faltan verificaciones reales de staging e integraciones externas | P0 para autorizar producción | Pendiente |

## Dictamen

`NO-GO` para producción. La base local del backend es sólida y los controles
estáticos principales pasan, pero no existe evidencia actual de staging,
restore, proveedores externos ni validación productiva; además, el frontend no
supera aún su guard de salud sobre el árbol local revisado.
