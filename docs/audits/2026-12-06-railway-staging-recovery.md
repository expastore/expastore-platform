# Recuperación de staging en Railway

Fecha: 2026-12-06. Este registro es una fotografía de la recuperación del
entorno `staging` del proyecto Railway de ExpaStore. El candidato backend fue
`f60ebf1`, derivado de `594e001` con una corrección en la prueba del
controlador de garantías. El control vigente está en el
[plan de validación](../plans/FINAL_PRODUCTION_VALIDATION.md).

## PostgreSQL y Redis

- Railway confirmó `ACTIVE` para PostgreSQL 17 y Redis 8.2.1 tras reactivar
  sus imágenes en los servicios existentes de staging. Se conservaron los
  volúmenes adjuntos.
- La verificación se ejecutó en la consola privada de PostgreSQL con una
  comprobación explícita del ID del entorno. PostgreSQL respondió con la
  versión 17.12 y tenía 74 tablas en `public` antes de las migraciones del
  candidato. Redis respondió `PONG` desde su consola privada.
  [Panel de staging](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29)

## Evidencia del respaldo

- Se creó un dump lógico PostgreSQL en formato custom con `pg_dump`.
  El archivo ocupa 3.287.329 bytes y quedó en el volumen de PostgreSQL de
  staging bajo `expastore-backups/staging-20261206T205346Z.dump`.
  SHA-256: `536dd30f3772dd15c30ef204e427268a94bf5e1b968ad846556f5f498a62ed34`.
- `pg_restore --list` pudo leer el archivo. La restauración se ejecutó en
  una instancia PostgreSQL 17 temporal con socket Unix privado, sin
  listeners TCP, y se aplicó en una sola transacción con salida inmediata
  ante error. El conteo de filas por cada una de las 74 tablas de
  `public` coincidió con el origen.
- El respaldo lógico quedó en el mismo volumen. El panel de Railway
  mostró cero snapshots disponibles y requería Pro para crear uno.

## Backend

- `f60ebf1` corrigió el mock de logs que fallaba en GitHub con variables
  opcionales ausentes. La validación local aprobó arquitectura, salud del
  código, tipado y las 1.064 pruebas de backend.
  [CI aprobado](https://github.com/expastore/expastore-backend/actions/runs/47700726998)
- El workflow manual de GitHub quedó sin ejecutar el paso de Railway porque
  su control de release carecía de variables requeridas en el runner.
  [Intento de despliegue](https://github.com/expastore/expastore-backend/actions/runs/47700929223)
- Railway aceptó el despliegue puntual del SHA aprobado con la API oficial,
  después de comprobar que el token temporal solo correspondía a staging.
  [Despliegue en Railway](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=51875d4a-bcc0-408b-94e1-357ef4be9125)
- El primer intento compiló y falló al arrancar porque faltaba
  `COUPON_HASH_SALT`. Con autorización se generó una clave para el servicio
  de staging y se reintentó el mismo commit. Railway marcó el despliegue
  `Active` y se revocaron ambos tokens temporales.
  [Despliegue activo](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=48b3c793-51f5-4185-8837-29289bd66dc0)
- El backend aplicó 32 migraciones. PostgreSQL quedó con 80 tablas en
  `public` y 167 registros en `sequelize_meta`. Se verificaron las tres
  columnas HMAC de facturación y las tres restricciones de texto de cupones.
  El hash del respaldo siguió coincidiendo después de las migraciones.
- `/health`, `/health/live`, `/health/ready`, `/api/v1/status` y
  `/api/v1/products?limit=1` devolvieron `200`. Readiness devolvió
  `ready` y los logs del backend confirmaron escrituras de caché en Redis.
  [Readiness de staging](https://expastore-backend-staging.up.railway.app/health/ready)

La recuperación, el respaldo, las migraciones y el despliegue se limitaron a
staging. La aprobación de producción y las pruebas autenticadas siguen
pendientes.
