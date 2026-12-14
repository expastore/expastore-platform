# PROJECT MASTER — ExpaStore

Fecha de última actualización: 2026-12-13.

## 1. Resumen ejecutivo

ExpaStore es una plataforma de comercio electrónico formada por dos repositorios
independientes y un repositorio raíz de documentación transversal. La revisión
del Sprint 00 confirma una base técnica avanzada, con 176 suites y 906 pruebas
backend aprobadas y una línea base local reproducible con Node.js 24.22.3. Esto
no permite afirmar un porcentaje global de avance ni autorizar producción:
faltan staging, restore, varios proveedores externos y aprobación funcional.

El último dictamen registrado para la apertura comercial integral es
**NO-GO**. La publicación de cambios puntuales tiene su propia evidencia.
El [minifacturador](docs/modules/FACTURACION_ELECTRONICA.md) está desplegado
con la emisión real desactivada y la simulación limitada a una base local.

El [control del sprint final](docs/plans/FINAL_PRODUCTION_VALIDATION.md)
registra la validación por entorno, el respaldo restaurado y la limpieza
autorizada ya ejecutada. La aprobación para la apertura comercial sigue pendiente.

## 2. Objetivos del proyecto

- operar catálogo, carrito, checkout, pagos, pedidos y administración de forma
  segura y mantenible;
- preservar integridad de datos y trazabilidad;
- lograr una salida controlada a producción con rollback y observabilidad;
- mantener contratos y documentación en sus repositorios propietarios.

## 3. Alcance funcional

Identidad, catálogo, carrito, cupones, checkout, pagos, órdenes, inventario,
shipping, entregas, garantías, contenido, email, notificaciones, reportes y
administración. El mapa transversal está en
[`docs/modules/README.md`](docs/modules/README.md).

## 4. Alcance excluido

No se presuponen funcionalidades nuevas, aplicación móvil nativa, proveedores
no implementados ni cambios productivos. Este documento no sustituye OpenAPI,
el código, las migraciones ni la documentación interna de cada repositorio.

## 5. Stack tecnológico identificado

- Backend: Express, TypeScript, Sequelize, PostgreSQL, Redis y Jest.
- Frontend: React, Vite, TypeScript, Tailwind, React Query y Playwright.
- Operación: Railway, Vercel y GitHub Actions según los runbooks versionados.

## 6. Arquitectura actual

El backend migra por módulos hacia Ports & Adapters con guardrails propios. La
migración frontend a Feature-Sliced Design terminó y sus límites están
protegidos por gates. Las fuentes canónicas
son la documentación de arquitectura de cada repositorio y
`expastore-backend/openapi/openapi.yaml` para HTTP.

## 7. Estado real del proyecto

El avance global **no es verificable como porcentaje** con la evidencia
disponible. La preparación para producción es inferior a la completitud de
desarrollo porque faltan verificaciones externas y de staging.

| Área | Evidencia actual | Estado |
| --- | --- | --- |
| Backend local | Arquitectura, salud, tipado, audit y 906 pruebas aprobadas con Node.js 24.22.3 | Antifraude `bfb215e`, CI Node 24 `9618239`/`9bb1cfe` y checks aprobados |
| Frontend local | Release, arquitectura, salud, audit, build y 57/57 E2E aprobadas con Node.js 24.22.3 | React Router corregido en `c422da2`; checks aprobados |
| Seguridad | Estado vivo en `SECURITY_STATUS.md` | Pendientes externos y de privacidad |
| Operación | Runbooks y controles versionados | Sin certificación actual de entorno real |
| Documentación | Depurada y reorganizada en Sprint 00 | Cambios locales pendientes de commit |

## 8. Resultado de la auditoría

La evidencia de SPRINT-02 está en
[`docs/audits/2026-11-29-sprint-02-dependencies-and-cloudinary.md`](docs/audits/2026-11-29-sprint-02-dependencies-and-cloudinary.md).
La fotografía de SPRINT-03 está en
[`docs/audits/2026-11-30-sprint-03-production-readiness.md`](docs/audits/2026-11-30-sprint-03-production-readiness.md).
La segunda auditoría integral está en
[`docs/audits/2026-12-02-second-integral-audit.md`](docs/audits/2026-12-02-second-integral-audit.md).
La evidencia, alcance y depuración documental de SPRINT-00 están en
[`docs/audits/2026-11-29-sprint-00-documentation-audit.md`](docs/audits/2026-11-29-sprint-00-documentation-audit.md).
Las auditorías anteriores se conservan como fotografías históricas.

## 9. Inventario de funcionalidades

El inventario funcional resumido está en `docs/modules/README.md`. El inventario
contractual exacto se genera desde OpenAPI dentro del backend y no se copia a la
raíz.

## 10. Hallazgos técnicos

| ID | Hallazgo | Evidencia | Prioridad | Estado | Sprint |
| --- | --- | --- | --- | --- | --- |
| ENV-001 | La línea Node.js 22 quedó sustituida por Node.js 24.22.3 LTS | backend `283ba4b`; frontend `0b0bdeb`; Quality Check y Gitleaks aprobados | P1 | Resuelto | SPRINT-01 |
| FE-001 | Dos archivos frontend superaban su máximo registrado | `MyOrdersPage.tsx` 353 → 299; `WarrantyPage.tsx` 699 → 662; frontend `360e448`; CI aprobado | P1 | Resuelto | SPRINT-01 |
| FE-002 | La E2E de seguridad de cuenta no encontraba el encabezado ni la acción de cierre de acceso | frontend `360e448`; 57/57 E2E y CI aprobados | P1 | Resuelto | SPRINT-01 |
| DEP-001 | Los árboles de dependencias reportaban advisories conocidos | backend `52e742b`/`244b2ba`; frontend `e358278`/`b87c729`; audit y CI aprobados | P1 | Resuelto | SPRINT-02 |
| OPS-001 | No hay certificación vigente de staging, restore y varios proveedores externos | Cloudinary aprobado; `SECURITY_STATUS.md` y runbooks | P0 para release | Parcial | SPRINT-02 |
| DOC-001 | Existían planes, reportes generados y fichas obsoletas en la raíz | auditoría Sprint 00 | P2 | Corregido localmente | SPRINT-00 |
| DEP-002 | React Router 7.18.3 reportaba dos advisories altos y uno moderado | frontend `c422da2`; audit, gates, build y 57 E2E | P1 | Resuelto | SPRINT-08 |
| LOG-001 | Los loggers podían conservar PII operativa | backend `0fa7e46`; regresiones focalizadas y gates | P1 | Resuelto | SPRINT-09 |

## 11. Vulnerabilidades y riesgos

La fuente viva es [`SECURITY_STATUS.md`](SECURITY_STATUS.md). Permanecen abiertos
el despliegue y la validación real de señales antifraude de cupones, además de
pruebas SMTP/IMAP, restore y tracking reales. No se reclasificó ningún
hallazgo como resuelto sin commit y evidencia.

## 12. Deuda técnica

- deuda de tamaño controlada por guardrails en ambos repositorios;
- archivos grandes pendientes de descomposición incremental;
- ambigüedad de paths bancarios advertida por el generador OpenAPI;
- observabilidad en memoria local requiere plataforma central para histórico;
- validaciones externas requieren recursos descartables reales.

## 13. Matriz de prioridades

- P0: condiciones que bloquean release o comprometen seguridad/integridad.
- P1: reproducibilidad, gates fallidos y flujos esenciales.
- P2: documentación, mantenibilidad y deuda controlada.
- P3: optimizaciones no esenciales.

## 14. Backlog de trabajo

El backlog transversal vigente está en
[`docs/plans/ROADMAP.md`](docs/plans/ROADMAP.md). Los detalles exclusivos de un
repositorio deben registrarse allí, no duplicarse en este documento.

## 15. Roadmap de sprints

1. SPRINT-00 — auditoría y gobernanza documental: completado en `a2a8e6b`.
2. SPRINT-01 — línea base reproducible y gates locales: en revisión; validación
   local y CI completas, pendiente de revisión y merge de PR.
3. SPRINT-02 — integraciones externas y staging: en progreso; auditoría de
   dependencias y Cloudinary completados.
4. SPRINT-03 — cierre y dictamen de producción: en progreso con controles
   antifraude implementados y validación de entorno pendiente.
5. SPRINT-08 — dependencia vulnerable de routing: completado.
6. SPRINT-09 — minimización de PII en logs: completado.
7. SPRINT-10 — investigación de handle Jest: falso positivo documentado.
8. SPRINT-11 — evidencia de segunda auditoría: completado localmente.

## 16. Sprint activo

`SPRINT-03 — Cierre de producción`.

- Estado: `IN_PROGRESS`.
- Completado: implementación backend de minimización HMAC, retención, purga y
  política de degradación antifraude en `bfb215e`; definición transversal de
  alertas y rollback.
- Validación local: release checks, build, arquitectura, typecheck y 176 suites
  con 906 pruebas backend.
- Validación CI: backend Quality Check `46561049234` y Gitleaks `46561048911`;
  frontend Quality Check `46560294003` y Gitleaks `46560294168`, aprobados.
- Pendiente: aplicación de migración en staging, alertas reales,
  SMTP/IMAP, restore, tracking, smoke autenticado y aprobación funcional.

## 17. Criterios de aceptación

- Node.js 24.22.3 utilizado en backend y frontend;
- `pnpm install --frozen-lockfile` aprobado en ambos repositorios;
- arquitectura, salud, tipado, lint, release checks y builds aprobados;
- 176 suites y 906 pruebas backend aprobadas;
- 57 pruebas E2E frontend aprobadas;
- commits propietarios y CI verificable registrados antes del cierre.

## 18. Estrategia de pruebas

Backend: arquitectura, salud, tipado, contrato y Jest. Frontend: arquitectura,
salud, tipado, build y Playwright. Release: checks propios más staging,
integraciones opt-in y smoke autenticado. Nunca se considera aprobada una prueba
no ejecutada.

## 19. Definition of Ready

Un sprint requiere objetivo, alcance, exclusiones, dependencias, riesgos,
criterios verificables, estrategia de pruebas y autorización explícita.

## 20. Definition of Done

Un sprint termina solo con tareas y criterios completos, revisiones aprobadas,
pruebas aplicables en verde, documentación sincronizada, evidencia verificable
y commits identificados. Una validación no ejecutada mantiene el trabajo
abierto o exige una excepción aprobada.

## 21. Preparación para producción

Estado actual: **NO-GO**. La línea base local con Node.js 24.22.3 está en verde,
pero siguen bloqueando la recomendación: evidencia actual de staging, restore,
proveedores externos pendientes y aprobación funcional.

## 22. Registro de decisiones

- 2026-11-29: OpenAPI y reportes derivados permanecen en el backend.
- 2026-11-29: auditorías fechadas se conservan; no se borran para simular un
  estado limpio.
- 2026-11-29: planes completados se retiran de `docs/`; Git conserva su
  historial.
- 2026-11-29: `PROJECT_MASTER.md` resume y enlaza, sin sustituir fuentes
  propietarias.
- 2026-11-29: se adopta Node.js 24.22.3 LTS como mínimo y único major soportado
  en desarrollo, CI, Docker y despliegue; no se fija 24.16.0 porque quedó por
  detrás de security releases posteriores.
- 2026-11-29: la línea base se revalidó con el binario oficial Node.js 24.22.3;
  backend aprobó 175 suites y 902 pruebas. Al iniciar SPRINT-01 se corrigieron
  los dos gates frontend restantes y la validación final aprobó `release:check`,
  `build:check`, lint y 57/57 E2E.

## 23. Historial de sprints y commits

| Sprint | Estado | Evidencia | Commit de cierre |
| --- | --- | --- | --- |
| SPRINT-00 | COMPLETE | Auditoría documental 2026-11-29 | `a2a8e6b` |
| SPRINT-01 | IN_REVIEW | Backend `283ba4b`; frontend `0b0bdeb` y `360e448`; Quality Check y Gitleaks aprobados | Pendiente de revisión y merge |
| SPRINT-02 | IN_PROGRESS | Backend `52e742b`/`244b2ba`; frontend `e358278`/`b87c729`; audits, CI y Cloudinary aprobados | Pendiente de staging y proveedores externos |
| SPRINT-03 | IN_PROGRESS | Backend `bfb215e`/`9618239`/`9bb1cfe`; frontend `d59131c`; CI aprobada; controles antifraude y runbooks | Pendiente de evidencia de entorno |
| SPRINT-08 | COMPLETE | Frontend `c422da2`; audit limpio, gates, build y 57 E2E | `c422da2` |
| SPRINT-09 | COMPLETE | Backend `0fa7e46`; redacción de PII y 14 regresiones focalizadas | `0fa7e46` |
| SPRINT-10 | REVIEWED | Aviso reproducido con cierres alternativos; proceso termina en 0 | Sin commit: falso positivo documentado |

Los trabajos anteriores conservan sus commits en los tres repositorios, pero no
se reinterpretan retroactivamente como sprints de esta gobernanza.

## 24. Bloqueos actuales

- Vercel mantiene en producción el frontend `0ead058`. El preview
  automático de `b56be5b` fue bloqueado por permisos del autor. El despliegue
  manual del mismo commit está activo y conectado a Railway staging.
  [Evidencia del preview](docs/audits/2026-12-06-vercel-staging-preview.md)
- el backend de producción devolvió `404` del fallback de Railway el
  2026-12-06. Staging ya opera con `f60ebf1` y cuenta con evidencia de
  respaldo, restauración y migraciones. Siguen pendientes las pruebas
  autenticadas y los proveedores externos.
  [Evidencia de recuperación](docs/audits/2026-12-06-railway-staging-recovery.md)

## 25. Próxima acción autorizada

Aplicar la migración únicamente en staging con backup/restore comprobado.
Después validar alertas, SMTP/IMAP, tracking y smoke autenticado antes de
solicitar aprobación funcional.

## 26. Fuentes vigentes

- [`AGENTS.md`](AGENTS.md)
- [`SECURITY_STATUS.md`](SECURITY_STATUS.md)
- [`docs/README.md`](docs/README.md)
- [`docs/operations/`](docs/operations/)
- [`docs/plans/ROADMAP.md`](docs/plans/ROADMAP.md)
- repositorios backend y frontend en sus commits y árboles reales.
