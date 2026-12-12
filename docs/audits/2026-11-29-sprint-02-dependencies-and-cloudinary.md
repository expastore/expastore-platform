# SPRINT-02 — Dependencias y Cloudinary

Fecha: 2026-11-29.

## Naturaleza del documento

Esta auditoría es una fotografía histórica de las verificaciones ejecutadas el
2026-11-29. El estado vigente se mantiene en `SECURITY_STATUS.md` y el avance
del sprint en `docs/plans/ROADMAP.md`.

## Alcance

- backend: dependencias `52e742b` y workflows `244b2ba`;
- frontend: dependencias `e358278` y workflows `b87c729`;
- Node.js `24.22.3` y pnpm `11.4.0`;
- dependencias npm de ambos repositorios;
- harness opt-in de Cloudinary con recurso descartable.

No se revisaron staging, SMTP/IMAP, restore ni tracking porque no había acceso,
credenciales o recursos descartables configurados. No se desplegó ni se usaron
datos productivos.

## Resultado de dependencias

Antes de la actualización, `pnpm audit` reportó vulnerabilidades conocidas en
ambos árboles. Se actualizaron dependencias directas compatibles y se aplicaron
overrides selectivos a transitivas afectadas. El resultado final de
`pnpm audit --audit-level=moderate` fue `No known vulnerabilities found` en
backend y frontend.

La validación backend aprobó release check, arquitectura, code-health,
sincronización OpenAPI/SDK y 175 suites con 902 pruebas. El frontend aprobó
release check, arquitectura, code-health, build y 57/57 E2E. El commit frontend
se instaló con lockfile congelado y se verificó en un clon temporal limpio para
evitar que cambios locales ajenos influyeran en el resultado.

GitHub Actions también se actualizó desde acciones con runtime Node 20 a
`actions/checkout@v7`, `actions/setup-node@v7` y `pnpm/action-setup@v6`. La
validación final aprobó backend Quality Check `46316015291` y Gitleaks
`46316015285`, además de frontend Quality Check `46316024181` y Gitleaks
`46316024170`, sin la advertencia de runtime anterior.

## Resultado de Cloudinary

El harness subió un PNG de un píxel a la carpeta
`verification-disposable`, comprobó que Cloudinary devolviera URL HTTPS y
`publicId`, y confirmó la eliminación del recurso. La salida fue:

`Cloudinary verificado: upload y delete completados`

## Pendientes

- ejecutar SMTP/IMAP con relay y buzón descartables;
- ejecutar backup/restore y migraciones en staging desechable;
- verificar tracking con una guía o plantilla descartable;
- ejecutar smoke autenticado de los flujos críticos en staging;
