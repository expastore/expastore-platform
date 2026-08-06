# Reporte de inventario OpenAPI — runtime ↔ OpenAPI ↔ frontend

Generado: 2026-08-06T01:31:24.564Z

## Conteos

| Métrica | Valor |
| --- | --- |
| runtimeOperations | 513 |
| openapiOperations | 510 |
| openapiPaths | 416 |
| frontendCalls | 467 |
| genericDataResponseUses | 0 |
| xSourceRouteUses | 350 |
| routesFilesScanned | 48 |
| frontendFilesScanned | 507 |
| unresolvableRuntimeRoutes | 0 |

## Discrepancias

### Rutas en runtime sin OpenAPI (4)

- **GET /api-docs/openapi.yaml** — Ruta montada en runtime (src/modules/docs/swagger.routes.ts:69) sin operación OpenAPI equivalente.
  - runtime: `src/modules/docs/swagger.routes.ts:69`
- **GET /api-docs** — Ruta montada en runtime (src/modules/docs/swagger.routes.ts:87) sin operación OpenAPI equivalente.
  - runtime: `src/modules/docs/swagger.routes.ts:87`
- **GET /health** — Ruta montada en runtime (src/app.ts:539) sin operación OpenAPI equivalente.
  - runtime: `src/app.ts:539`
- **GET /api/v1/admin/health/deep** — Ruta montada en runtime (src/app.ts:548) sin operación OpenAPI equivalente.
  - runtime: `src/app.ts:548`

### Operaciones OpenAPI sin ruta en runtime (1)

- **GET /api/v1/health** — Operación documentada (operationId=getHealth) sin ninguna ruta montada equivalente en runtime.

### Coincide la forma pero difiere el nombre del parámetro (0)

_Sin discrepancias._

### operationId duplicado (0)

_Sin discrepancias._

### x-source-route apunta a un archivo inexistente (0)

_Sin discrepancias._

### Rutas no resolubles estáticamente (0)

_Sin discrepancias._

### Operaciones que aún usan GenericDataResponse (0)

_Sin discrepancias._
