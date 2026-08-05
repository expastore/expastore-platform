# Verificación de integraciones externas

Fecha: 2026-08-05.

## Alcance

Este runbook ejecuta comprobaciones reales y destructivas únicamente sobre recursos descartables. Los harnesses viven en el backend y fallan temprano si falta el opt-in correspondiente. Nunca se deben reutilizar buzones, assets, números de tracking o bases de datos productivas.

## SMTP e IMAP

1. Preparar un remitente SMTP y un buzón IMAP descartables.
2. Configurar las variables `VERIFY_SMTP_*` y `VERIFY_IMAP_*` del `.env.example` del backend.
3. Establecer `ALLOW_EXTERNAL_EMAIL_VERIFICATION=true`.
4. Ejecutar `pnpm run verify:external:smtp-imap`.

La prueba valida conexión SMTP, STARTTLS/TLS estricto, autenticación, entrega en IMAP y elimina el mensaje encontrado.

## Cloudinary

1. Usar un cloud o folder autorizado para pruebas.
2. Configurar las credenciales Cloudinary normales del backend.
3. Establecer `ALLOW_CLOUDINARY_VERIFICATION=true`.
4. Ejecutar `pnpm run verify:external:cloudinary`.

La prueba sube un PNG de un píxel al folder `verification-disposable`, valida la URL segura y elimina el recurso incluso si una comprobación posterior falla.

## Restore PostgreSQL

1. Crear una base vacía cuyo nombre contenga `test`, `disposable`, `scratch` o `tmp`.
2. Configurar `RESTORE_TEST_DATABASE_URL` y un dump SQL en `RESTORE_TEST_BACKUP_FILE`.
3. Establecer `ALLOW_DISPOSABLE_RESTORE_TEST=true`.
4. Ejecutar `pnpm run verify:external:restore`.

La prueba bloquea nombres de base ambiguos, exige un dump no vacío, usa `ON_ERROR_STOP` y `--single-transaction`, y comprueba las tablas críticas al finalizar. La base debe eliminarse después de conservar la evidencia necesaria.

## Tracking

1. Obtener un número real de prueba del proveedor y su endpoint de consulta.
2. Configurar `VERIFY_TRACKING_URL_TEMPLATE` con `{trackingNumber}`, el número y, si aplica, el bearer token.
3. Establecer `ALLOW_EXTERNAL_TRACKING_VERIFICATION=true`.
4. Ejecutar `pnpm run verify:external:tracking`.

La prueba valida timeout, código HTTP y una marca esperada dentro de la respuesta. No sustituye una integración de dominio específica del transportista.

## Evidencia y cierre

Registrar fecha, entorno descartable, comando, resultado y correlation ID si existe. No copiar credenciales ni respuestas con datos personales. Un harness preparado pero no ejecutado permanece como pendiente en `SECURITY_STATUS.md`.
