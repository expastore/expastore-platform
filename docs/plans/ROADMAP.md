# Roadmap transversal hacia producción

Fecha de actualización: 2026-12-13.

Este documento contiene únicamente trabajo futuro o pendiente de alcance
transversal. Los planes ya ejecutados se conservan en Git; la implementación y
sus contratos pertenecen a los repositorios de aplicación.

## Prioridad inmediata

### Sprint final — Validación para producción

El [control de 31 verificaciones](FINAL_PRODUCTION_VALIDATION.md) registra la
validación por entorno y mantiene el dictamen **NO-GO** para la apertura
comercial integral. El último despliegue del minifacturador confirmó un
HTTP 200 en el backend público. La evidencia inicial queda en la
[revisión del 2026-12-06](../audits/2026-12-06-final-production-validation.md).

### Facturación electrónica

Regularizar el RUC y completar la certificación, la emisión y la entrega
real antes de activarlas. El estado de lo ya desplegado y verificado se
mantiene en [Facturación electrónica](../modules/FACTURACION_ELECTRONICA.md).

### SPRINT-01 — Recuperar una línea base reproducible

Objetivo: ejecutar todos los controles con el runtime soportado y cerrar las
regresiones locales conocidas antes de evaluar un release.

- validar con Node.js `24.22.3`, mínimo LTS fijado en ambos repositorios;
- restaurar una instalación reproducible de dependencias;
- corregir el crecimiento detectado por `check:code-health` en
  `WarrantyPage.tsx` y `MyOrdersPage.tsx` sin mezclar cambios ajenos;
- aprobar `release:check`, builds y pruebas E2E de ambos repositorios;
- registrar hashes y resultados en `PROJECT_MASTER.md`.

Criterio de salida: todos los gates locales pasan desde árboles limpios o se
documenta una excepción aprobada con responsable y fecha.

Estado al 2026-11-29: `IN_REVIEW`. Las instalaciones con lockfile, los gates,
builds, 175 suites/902 pruebas backend y 57 E2E frontend pasan localmente con
Node.js `24.22.3`. Las regresiones FE-001 y FE-002 quedaron corregidas y
revalidadas.

Los commits propietarios quedaron creados como backend `283ba4b`, frontend
runtime `0b0bdeb` y frontend gates `360e448`. El `HEAD` frontend se comprobó
después en un clon temporal limpio: instalación congelada, gates, build y 57/57
E2E aprobadas. GitHub CI aprobó Quality Check y Gitleaks en ambos repositorios.
Los PR son backend #25, frontend #19 y plataforma #1. El cierre espera revisión
y merge; el preview de Vercel requiere acceso del autor Git al proyecto externo.
Los demás cambios del árbol de trabajo frontend no forman parte de estos commits.

## Siguientes frentes

### SPRINT-02 — Validaciones externas y staging

- ejecutar SMTP/IMAP, Cloudinary, restore y tracking solo sobre recursos
  descartables;
- ejecutar `pnpm audit --audit-level=moderate` en un entorno confiable;
- validar migraciones, backup y restore en staging;
- ejecutar smoke autenticado de catálogo, carrito, checkout, pagos, pedidos y
  administración;
- actualizar `SECURITY_STATUS.md` únicamente con evidencia y commits.

Estado al 2026-11-29: `IN_PROGRESS`. Backend y frontend quedaron auditados con
Node.js `24.22.3`; `pnpm audit --audit-level=moderate` no reporta
vulnerabilidades conocidas. Los cambios están en backend `52e742b` y frontend
`e358278`, con 902 pruebas backend, build frontend y 57/57 E2E aprobadas. Los
workflows pasaron a `actions/checkout@v7`, `actions/setup-node@v7` y
`pnpm/action-setup@v6` en backend `244b2ba` y frontend `b87c729`. Quality Check
y Gitleaks aprobaron los cuatro runs nuevos. El harness de Cloudinary completó
upload HTTPS y delete del recurso descartable.

Siguen pendientes SMTP/IMAP, restore, tracking, migraciones y smoke autenticado
de staging. No se ejecutaron porque no hay credenciales ni recursos
descartables configurados para esas superficies; tampoco se autorizó un
despliegue nuevo.

### SPRINT-03 — Cierre de producción

- resolver los pendientes de privacidad y disponibilidad antifraude de
  cupones;
- definir y verificar observabilidad, alertas y rollback;
- obtener aprobación funcional;
- emitir dictamen `GO`, `CONDITIONAL GO` o `NO-GO` con evidencia del entorno.

Estado al 2026-11-30: `IN_PROGRESS`. El backend `bfb215e` implementa HMAC para
señales nuevas, retención configurable, purga automática y política explícita
ante degradación. La migración es aditiva: conserva el histórico hasta su
vencimiento y bloquea nuevas escrituras en las columnas de texto. La validación
local aprobó release checks, build, arquitectura, typecheck y 176 suites con
906 pruebas. Gitleaks se actualizó a su runtime Node 24 en backend `9618239` y
frontend `d59131c`; el ajuste de la prueba de migración quedó en backend
`9bb1cfe`. Aprobaron backend Quality Check `46561049234` y Gitleaks
`46561048911`, además de frontend Quality Check `46560294003` y Gitleaks
`46560294168`.

Observabilidad, umbrales y rollback quedaron definidos en los runbooks. El
dictamen permanece `NO-GO` hasta aplicar y verificar la migración en staging,
probar entrega real de alertas, backup/restore, proveedores externos, smoke
autenticado y aprobación funcional.

## Fuera del roadmap transversal

Las refactorizaciones internas y contratos exclusivos de un repositorio deben
planificarse en ese repositorio. Este roadmap no autoriza despliegues, cambios
de datos ni ampliaciones funcionales.

## Segunda auditoría integral — 2026-12-02

- SPRINT-08 cerró los advisories de React Router en frontend `c422da2`.
- SPRINT-09 minimizó PII en logs backend `0fa7e46`.
- SPRINT-10 investigó el aviso de handle abierto de Jest y lo clasificó como
  falso positivo reproducible; no se creó un cambio artificial para silenciarlo.
- SPRINT-11 registra evidencia transversal en la auditoría fechada.

La ambigüedad contractual de rutas bancarias quedó resuelta en backend
`85da5fc`. La preparación local de resiliencia, restauración, límites de abuso,
contrato y suites quedó cerrada con la evidencia de
`docs/audits/2026-12-05-local-readiness.md`.

Permanecen en backlog la descomposición progresiva de archivos grandes y las
verificaciones externas ya descritas. No queda un hallazgo local conocido que
bloquee encender staging, pero el dictamen de producción sigue siendo `NO-GO`
hasta completar migraciones, restore, alertas, proveedores y smoke autenticado
en infraestructura real.
