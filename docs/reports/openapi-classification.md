# Clasificación no destructiva de discrepancias OpenAPI

Generado: 2026-11-21T18:43:04.699Z

Ninguna entrada de este reporte implica una eliminación o deprecación ejecutada. Es una propuesta de clasificación (Fase 2) para revisión humana, generada a partir de `docs/reports/openapi-comparison.json`.

## Corregir OpenAPI (runtime es la fuente de verdad) (1)

- **[openapi-only] GET /api/v1/health** — Operación documentada sin ruta runtime equivalente — probable documentación obsoleta de una funcionalidad removida o reubicada. Verificar historia antes de borrar del spec (podría ser una ruta pendiente de implementar).

## Conservar y documentar (callback/webhook externo) (0)

_Sin entradas._

## Revisar manualmente antes de actuar (4)

- **[runtime-only] GET /api-docs/openapi.yaml** — Ruta montada sin consumidor frontend detectado por el extractor (regex sobre api./axios./http./client.). Puede ser: uso interno/admin no cubierto por el patrón de búsqueda, integración server-to-server, o código sin consumidor real. Verificar antes de decidir entre documentar, restringir o proponer eliminación.
- **[runtime-only] GET /api-docs** — Ruta montada sin consumidor frontend detectado por el extractor (regex sobre api./axios./http./client.). Puede ser: uso interno/admin no cubierto por el patrón de búsqueda, integración server-to-server, o código sin consumidor real. Verificar antes de decidir entre documentar, restringir o proponer eliminación.
- **[runtime-only] GET /health** — Ruta montada sin consumidor frontend detectado por el extractor (regex sobre api./axios./http./client.). Puede ser: uso interno/admin no cubierto por el patrón de búsqueda, integración server-to-server, o código sin consumidor real. Verificar antes de decidir entre documentar, restringir o proponer eliminación.
- **[runtime-only] GET /api/v1/admin/health/deep** — Ruta montada sin consumidor frontend detectado por el extractor (regex sobre api./axios./http./client.). Puede ser: uso interno/admin no cubierto por el patrón de búsqueda, integración server-to-server, o código sin consumidor real. Verificar antes de decidir entre documentar, restringir o proponer eliminación.
