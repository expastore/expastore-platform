# Calidad operativa y observabilidad

Fecha de vigencia: 2026-11-29.

Este runbook define los controles transversales que deben cumplirse antes de
publicar ExpaStore y la forma de revisar checkout, pagos, rendimiento y
dependencias. Los detalles de implementación pertenecen a cada repositorio.

## Fuentes de verdad

- contrato HTTP: `expastore-backend/openapi/openapi.yaml`;
- controles backend: `release:check`, typecheck, build y suite de pruebas;
- controles frontend: `release:check`, `build:check` y pruebas E2E;
- estado de seguridad transversal: `SECURITY_STATUS.md`.

## Contrato generado

El backend fija `openapi-typescript` como dependencia de desarrollo. Durante
`release:check` regenera el SDK TypeScript desde OpenAPI y compila un cliente de
control en modo estricto. La entrega falla si el contrato deja de generar tipos
consumibles o si el cliente deja de compilar.

El archivo generado es un artefacto temporal: no se versiona y puede eliminarse
después de la verificación. Se vuelve a crear con `pnpm run verify:sdk`.

## Checkout y pagos

Cada respuesta HTTP de checkout y pagos registra:

- `requestId`;
- dominio (`checkout` o `payments`);
- ruta, método y estado HTTP;
- duración y presupuesto aplicable;
- resultado (`success`, `client_error` o `server_error`);
- indicador de presupuesto excedido.

El panel administrativo de auditoría muestra el resumen, p95, fallos y eventos
recientes. El contrato exacto de la consulta vive únicamente en OpenAPI.

Presupuestos iniciales:

| Dominio | Presupuesto por defecto | Variable |
| --- | ---: | --- |
| Checkout | 2.000 ms | `CHECKOUT_PERFORMANCE_BUDGET_MS` |
| Pagos | 3.000 ms | `PAYMENT_PERFORMANCE_BUDGET_MS` |

Estos valores son alertas operativas, no cancelan solicitudes ni sustituyen un
SLO. El buffer es local a cada proceso y se reinicia al desplegar; para análisis
histórico se deben enviar los logs estructurados a la plataforma central de
observabilidad.

## Rendimiento frontend

`build:check` compila TypeScript, genera el build de producción y ejecuta el
presupuesto de bundle. Los límites vigentes son:

- máximo 700 KiB por chunk JavaScript;
- máximo 4 MiB de JavaScript total.

El runtime también mide LCP, CLS, INP y métricas de navegación. Un cambio no se
considera listo si el presupuesto de bundle falla.

## Dependencias

Backend y frontend tienen revisión automática semanal de dependencias npm y
mensual de GitHub Actions mediante Dependabot. El backend también revisa
semanalmente la imagen base Docker. Las actualizaciones minor/patch se agrupan
por dependencias de producción y desarrollo.

El runtime soportado se fija en `.nvmrc` dentro de cada repositorio. CI debe leer
ese archivo y las imágenes Docker deben usar la misma versión exacta. Cuando se
actualice Node.js, se deben sincronizar `engines`, `.nvmrc`, CI, Docker y los
release checks, y repetir las validaciones antes del rollout.

Rutina recomendada:

1. revisar los PR abiertos cada semana;
2. priorizar avisos de seguridad y dependencias de checkout, pagos, auth y
   persistencia;
3. exigir los mismos gates de entrega antes de fusionar;
4. registrar en `SECURITY_STATUS.md` solo hallazgos confirmados y resueltos con
   commit y evidencia.

## Limpieza de artefactos

Los directorios `dist/` y `sdk/generated/` son regenerables y no deben
versionarse. Si una validación local deja residuos, pueden eliminarse únicamente
en sus repositorios propietarios y volver a crearse con `build` o `verify:sdk`.

No se deben borrar `node_modules`, archivos `.env`, datos, backups ni cambios sin
commit como parte de esta limpieza.

## Cierre de una entrega

Backend:

```bash
cd expastore-backend
pnpm run release:check
pnpm run build
pnpm test -- --runInBand
```

Frontend:

```bash
cd expastore-frontend
pnpm run release:check
pnpm run build:check
pnpm run test:e2e
```

Las verificaciones externas de proveedores, restauración y tracking permanecen
separadas y requieren infraestructura descartable y autorización explícita.
