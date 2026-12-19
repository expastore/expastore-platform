# Runbook de evidencia técnica del SGSI/PIMS

Fecha de actualización: 2026-12-19.

## Propósito

Recolectar evidencia técnica reproducible sin secretos ni datos personales. Los
resultados apoyan el SGSI/PIMS y una preparación SOC 2, pero no sustituyen
aprobaciones, operación del control ni evaluación independiente.

## Precondiciones

- árbol limpio o identificación explícita de todos los cambios locales;
- Node.js y pnpm en las versiones fijadas por cada repositorio;
- acceso al registro npm para las auditorías;
- Docker para comprobar la imagen backend;
- URL descartable de staging para comprobaciones HTTP.

No guardar `.env`, tokens, cookies, payloads reales, dumps ni salidas con PII en
la evidencia.

## Backend

```powershell
Set-Location expastore-backend
corepack pnpm install --frozen-lockfile
corepack pnpm run check:security-baseline
corepack pnpm run security:audit
corepack pnpm run release:check
corepack pnpm run typecheck
corepack pnpm test
corepack pnpm run test:coverage:ci
corepack pnpm run build
docker build --tag expastore-backend:sgsi .
docker image inspect expastore-backend:sgsi --format '{{.Config.User}}'
```

El último comando debe responder `node`. La prueba de ejecución debe usar
servicios y secretos descartables de staging y confirmar que el proceso puede
escribir solo en los volúmenes previstos y que `/health/live` y
`/health/ready` responden según su contrato.

## Frontend

```powershell
Set-Location expastore-frontend
corepack pnpm install --frozen-lockfile
corepack pnpm run check:security-baseline
corepack pnpm run security:audit
corepack pnpm run release:check
corepack pnpm run check:architecture
corepack pnpm run typecheck
corepack pnpm run lint:strict
corepack pnpm run test:unit:coverage
corepack pnpm run build:check
corepack pnpm run test:e2e
```

Después del despliegue en staging:

```powershell
$respuesta = Invoke-WebRequest -Uri 'https://URL-DE-STAGING/' -Method Head
$respuesta.Headers
```

Comprobar al menos CSP, HSTS, `Referrer-Policy`, `Permissions-Policy`,
`X-Content-Type-Options` y `X-Frame-Options`. Ejecutar además los flujos reales
de autenticación, Turnstile, PayPal, PayPhone y 3DS antes de reducir orígenes o
retirar `'unsafe-inline'` de la CSP.

## Evidencia de plataforma

Exportar o capturar, con identificadores sensibles ocultos:

- reglas de protección de ramas, revisiones requeridas y estado de CI;
- ejecución de secret scan y auditoría de dependencias;
- permisos de GitHub, Railway, Vercel, Cloudflare y bases de datos;
- cifrado, backups, restauración, RTO/RPO y alertas;
- inventario y revisión de proveedores;
- revisiones de acceso, incidentes, excepciones y acciones correctivas.

## Inventario SBOM

Cada repositorio contiene `.github/workflows/supply-chain.yml`. El workflow
genera un SBOM CycloneDX JSON a partir del árbol y de `pnpm-lock.yaml`, usando
Syft `1.58.0`, y lo archiva durante 30 días. Antes de utilizar el artefacto como
evidencia de release:

1. comprobar que el workflow corresponde al commit liberado;
2. descargar el artefacto desde el run protegido;
3. validar que `bomFormat` sea `CycloneDX` y que `components` no esté vacío;
4. revisar rutas, metadatos y licencias antes de compartirlo;
5. registrar hash, responsable, release y ubicación protegida.

Validación manual, con un binario Syft obtenido del release oficial y cuyo
SHA-256 se haya contrastado con el manifiesto publicado:

```powershell
syft scan dir:. -o cyclonedx-json=sbom.cdx.json
$sbom = Get-Content -Raw -Path sbom.cdx.json | ConvertFrom-Json
$sbom.bomFormat
@($sbom.components).Count
Remove-Item -LiteralPath sbom.cdx.json
```

No versionar el SBOM generado. Puede contener rutas o metadatos del entorno y
debe someterse a revisión y a la política organizacional de retención.

## Registro mínimo

Cada evidencia debe incluir fecha ISO, entorno, commit, ejecutor/responsable,
comando o control, resultado, ubicación protegida, período cubierto y ticket de
remediación si falla. No versionar evidencias que contengan secretos o PII.
