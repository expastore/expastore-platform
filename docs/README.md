# Documentación transversal de ExpaStore

Fecha de actualización: 2026-12-13.

Esta carpeta contiene únicamente documentación que cruza backend y frontend.
El estado general vive en [`PROJECT_MASTER.md`](../PROJECT_MASTER.md) y el estado
de seguridad en [`SECURITY_STATUS.md`](../SECURITY_STATUS.md).

## Fuentes de verdad

- Contrato HTTP: [`expastore-backend/openapi/openapi.yaml`](https://github.com/expastore/expastore-backend/blob/main/openapi/openapi.yaml).
- Arquitectura backend: [`expastore-backend/docs/`](https://github.com/expastore/expastore-backend/tree/main/docs).
- Arquitectura frontend: [`expastore-frontend/docs/`](https://github.com/expastore/expastore-frontend/tree/main/docs).
- Código, tests, migraciones y commits: cada repositorio propietario.

## Contenido vigente

### Operación

- [`operations/DEPLOY_RUNBOOK.md`](operations/DEPLOY_RUNBOOK.md)
- [`operations/GITHUB_ACTIONS_SECRETS.md`](operations/GITHUB_ACTIONS_SECRETS.md)
- [`operations/QUALITY_AND_OBSERVABILITY.md`](operations/QUALITY_AND_OBSERVABILITY.md)
- [`operations/external-integration-verification.md`](operations/external-integration-verification.md)

### Producto y arquitectura transversal

- [`modules/README.md`](modules/README.md): mapa funcional entre repositorios.
- [Facturación electrónica](modules/FACTURACION_ELECTRONICA.md): estado de producción, pruebas locales y pendientes de activación.

### Planificación

- [`plans/ROADMAP.md`](plans/ROADMAP.md): único roadmap transversal vigente.

### Evidencia histórica

- [`audits/`](audits/): auditorías fechadas que no representan por sí solas el
  estado actual.
- [`audits/2026-11-29-sprint-00-documentation-audit.md`](audits/2026-11-29-sprint-00-documentation-audit.md): auditoría documental del Sprint 00.
- [`audits/2026-11-29-sprint-02-dependencies-and-cloudinary.md`](audits/2026-11-29-sprint-02-dependencies-and-cloudinary.md): evidencia de dependencias y Cloudinary.
- [`audits/2026-11-30-sprint-03-production-readiness.md`](audits/2026-11-30-sprint-03-production-readiness.md): controles antifraude, observabilidad y rollback.
- [`audits/2026-12-02-second-integral-audit.md`](audits/2026-12-02-second-integral-audit.md): segunda auditoría integral, remediaciones locales y deuda restante.

## Qué se retiró en el Sprint 00

- reportes OpenAPI generados y duplicados;
- planes completados o sustituidos;
- diseños preliminares ya implementados y documentados en el backend;
- fichas modulares que apuntaban a rutas legacy del frontend.

Git conserva el historial. No se eliminaron auditorías fechadas porque son
evidencia histórica y las reglas del repositorio exigen preservarlas.

## Criterio de permanencia

Un documento raíz debe guiar una operación transversal vigente, mantener un
estado vivo explícito, describir dependencias entre repositorios o conservar
evidencia histórica fechada. La documentación exclusiva de un repositorio y los
artefactos generados deben permanecer fuera de esta raíz.
