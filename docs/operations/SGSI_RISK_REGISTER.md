# Registro vivo de riesgos del SGSI/PIMS

Fecha de creación: 2026-12-19.
Estado: inicial; pendiente de aprobación organizacional.

## Reglas de uso

Este registro contiene únicamente riesgos o brechas respaldados por evidencia
del repositorio. No asigna probabilidad, impacto numérico, apetito, propietario
nominal ni riesgo residual porque esos criterios todavía no han sido aprobados.
“Por designar” no equivale a aceptación.

Antes de aceptar o cerrar un riesgo se debe registrar:

- metodología y criterio de aceptación aprobados;
- propietario con autoridad;
- activos, procesos y partes interesadas afectadas;
- evaluación inherente y residual;
- tratamiento, fecha objetivo y evidencia;
- decisión y fecha de aprobación.

Los secretos, datos personales y evidencias sensibles deben residir en un
repositorio protegido; aquí solo se enlaza su identificador.

## Registro inicial

| ID | Activo o proceso | Riesgo demostrado | Evidencia | Tratamiento actual | Propietario | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| SGSI-001 | Dependencias backend/frontend | Una dependencia vulnerable puede llegar a CI o producción sin detección repetible | La revisión encontró `semver 7.5.4` con advisory moderado; se contrastó Vite `8.4.0` con `CVE-2026-140097` y estaba fuera de sus rangos afectados | Override limitado de `semver` a `7.8.6`; Vite actualizado preventivamente a `8.4.4`; `pnpm audit --audit-level=moderate` aprobado en CI | Por designar | Control técnico implementado; pendiente valoración organizacional |
| SGSI-002 | Imagen backend | Un proceso privilegiado amplía el impacto de una explotación del runtime | El Dockerfile no declaraba usuario antes de esta revisión | `USER node`; solo `uploads`, `logs` y `backups` son mutables; imagen local verificada con UID 1000 y `/app` no escribible | Por designar | Implementado; pendiente verificación desplegada y valoración |
| SGSI-003 | CI/CD | Tags mutables o credenciales persistentes permiten alterar dependencias de CI o ampliar el impacto de un job comprometido | Workflows usaban `@vN` y checkout conservaba credenciales por defecto | Actions fijadas a hashes consultados en GitHub; `persist-credentials: false`; baseline aprobado en CI | Por designar | Control técnico implementado; pendiente valoración organizacional |
| SGSI-004 | Contexto de build backend | Archivos locales sensibles o historial pueden entrar al contexto/cache Docker | `COPY . .` depende de `.dockerignore`; faltaban `.git`, `.npmrc` y material criptográfico | Exclusiones añadidas; baseline, CI e imagen local aprobados | Por designar | Control técnico implementado; pendiente valoración organizacional |
| SGSI-005 | Navegador y proveedores de pago | La CSP conserva `'unsafe-inline'` y múltiples terceros; una inyección tendría una política menos restrictiva | `expastore-frontend/vercel.json` | Mantener bloqueo actual; diseñar CSP Report-Only y probar Turnstile, PayPal, PayPhone y 3DS antes de retirar orígenes | Por designar | Abierto |
| SGSI-006 | Detección de vulnerabilidades de código | Fallos de seguridad no cubiertos por reglas actuales pueden no detectarse automáticamente | Code scanning no está habilitado; GitHub devolvió `422` al activar las capacidades porque Advanced Security no fue adquirido; Semgrep CE no terminó en la ventana local ni generó informe revisable | Adquirir/habilitar GitHub Code Security o diseñar y probar una política Semgrep acotada; definir triage y SLA | Por designar | Abierto; bloqueo externo de licencia |
| SGSI-007 | Inventario de componentes | Ante una vulnerabilidad puede faltar un inventario inmutable de componentes por release | Workflows CycloneDX con Syft `1.58.0` aprobaron en ambos repositorios; la prueba manual con checksum verificado también produjo SBOM válidos | Revisar el contenido y conservar el artefacto aprobado por release conforme a la política de retención | Por designar | Control técnico implementado; pendiente aprobación de retención |
| SGSI-008 | Gobierno SGSI/PIMS | Controles técnicos aislados pueden operar sin alcance, autoridad, evaluación o mejora continua | Evaluación de brecha del 2026-12-19 | Aprobar alcance, roles, metodología, tratamiento, SoA, auditoría interna y revisión de dirección | Por designar | Abierto P0 |
| SGSI-009 | Datos personales | Tratamientos pueden carecer de inventario, base, retención o trazabilidad de derechos | No hay ROPA/DPIA aprobados en el alcance revisado | Mapear flujos y proveedores; aprobar ROPA, DPIA, retenciones, derechos y transferencias con revisión legal | Por designar | Abierto P0 |
| SGSI-010 | Continuidad y producción | Controles locales pueden diferir de la configuración real o no alcanzar RTO/RPO | Pendientes operativos en `SECURITY_STATUS.md`; la imagen solo se validó localmente | Ejecutar runbooks en staging/producción, restore y pruebas autenticadas; aprobar RTO/RPO | Por designar | Abierto P0 |

## Revisión

Frecuencia provisional: ante cambios materiales, incidentes, nuevas
vulnerabilidades o proveedores, y como mínimo en cada revisión formal del
SGSI/PIMS. Dirección debe aprobar la frecuencia definitiva.

La evidencia técnica reproducible se recoge mediante
[`SGSI_EVIDENCE_RUNBOOK.md`](SGSI_EVIDENCE_RUNBOOK.md). El estado transversal
vigente permanece en [`SECURITY_STATUS.md`](../../SECURITY_STATUS.md).
