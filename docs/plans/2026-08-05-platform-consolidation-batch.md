# Consolidación de plataforma en una tanda — 2026-08-05

## Objetivo

Cerrar en una sola tanda la deuda local que no depende de servicios productivos: fronteras de sanitización, migraciones, cola de agentes, fuente CMS y contrato de puntos de retiro. Además, dejar pruebas externas ejecutables para SMTP/IMAP, Cloudinary, restore y tracking sin declarar esas integraciones validadas hasta disponer de infraestructura descartable real.

## Fuentes canónicas

- Migraciones: Umzug del backend, directorio `src/database/migrations` y ledger lowercase `sequelize_meta`.
- CMS: tablas `site_pages` y `site_page_revisions`; `cms_pages` queda únicamente como forma compatible de lectura pública mientras los consumidores migran.
- Cola de agentes: registros `admin_agent_runs` en PostgreSQL. Redis se usa solo como señal de baja latencia y nunca como única copia del trabajo.
- Retiro: DTO explícito del módulo shipping, compartido por endpoints públicos y administrativos y documentado en OpenAPI.

## Orden de ejecución

1. Separar la sanitización global de las rutas con normalizador de dominio propio y añadir regresiones de guardado repetido.
2. Crear respaldo previo de la base de desarrollo, reconciliar el ledger legacy hacia el canónico, archivar el ledger anterior y bloquear `sequelize-cli`.
3. Convertir la cola de agentes a persistencia PostgreSQL con claim atómico, recuperación de pendientes al reiniciar y Redis opcional como señal.
4. Bloquear nuevas escrituras de `settings.cms_pages`, retirar la sincronización bidireccional y conservar la proyección pública desde `site_pages`.
5. Definir y aplicar un único DTO de puntos de retiro en backend, OpenAPI y frontend.
6. Añadir harnesses opt-in y un runbook para SMTP/IMAP, Cloudinary, restore y tracking.
7. Ejecutar pruebas focales, verificaciones globales y validación en Google Chrome.
8. Actualizar estado transversal y crear commits locales por repositorio, sin push.

## Respaldo y recuperación de migraciones

Antes de aplicar la reconciliación en una base persistente se debe generar un dump SQL completo, comprobar que no esté vacío y registrar su checksum SHA-256. La migración no elimina historial: copia cualquier nombre faltante al ledger canónico y renombra el ledger uppercase a una tabla de archivo. La recuperación consiste en detener la aplicación, restaurar el dump completo dentro de una transacción y verificar ambos conteos antes de reabrir tráfico.

No se ejecutará rollback destructivo para validar esta tarea. El restore real se prepara para PostgreSQL descartable y permanece pendiente hasta contar con ese entorno.

## Criterios de cierre

- Pruebas de regresión focales aprobadas.
- Arquitectura, typecheck, OpenAPI, schema, lint y builds aprobados.
- Suite completa backend y verificaciones frontend aprobadas.
- Migración aplicada solo después de respaldo verificable.
- Superficies CMS, agentes, shipping y settings revisadas en Chrome.
- Repositorios limpios, procesos temporales cerrados y commits locales sin push.

## Resultado

La tanda se completó el 2026-08-05.

- Backend `03fb92f`: sanitización por frontera de dominio, migración canónica, cola durable, CMS canónico, DTO de retiro y harnesses externos.
- Frontend `404ba7f`: contrato único y normalización defensiva de puntos de retiro.
- Respaldo previo: 11.805.280 bytes; SHA-256 `b368e3e7d8ffa8c4ffe379582697a07be500c98779848caf240c6b5b29664db6`.
- Ledger verificado: 160 entradas en `sequelize_meta`, 110 en el archivo legacy y sin tabla `"SequelizeMeta"` activa.
- Backend: 140 suites y 700 tests; arquitectura, typecheck, schema, OpenAPI y build aprobados.
- Frontend: arquitectura, typecheck, lint estricto y build aprobados.
- Google Chrome: CMS, agentes, sucursales, settings, popups, pagos y reseñas cargaron sin errores de consola.
- SMTP/IMAP, Cloudinary, restore y tracking quedaron preparados mediante harnesses opt-in; su ejecución real sigue condicionada a recursos descartables y credenciales externas.
