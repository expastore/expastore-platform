# Validación inicial del sprint final

Fecha: 2026-12-06. Esta revisión es una fotografía histórica. El seguimiento
sigue en el [control del sprint](../plans/FINAL_PRODUCTION_VALIDATION.md).

**Actualización posterior.** Ese mismo día se recuperó Railway staging y se
desplegó el candidato backend. El estado de staging descrito aquí corresponde
al momento previo a la [recuperación](2026-12-06-railway-staging-recovery.md).

## Alcance

Plataforma `00c8298`, backend `594e001` y frontend `b56be5b`. Se revisaron
los paneles de Railway y Vercel, referencias de GitHub, endpoints públicos,
renderizado en navegador y suites locales.

## Railway

- **Producción.** Backend, PostgreSQL y Redis figuraban offline en el panel.
  `GET /health` y `GET /health/ready` en el dominio público devolvieron
  `404` de fallback. El dominio nativo de producción también devolvió
  `404` en readiness. El último despliegue de producción registrado en
  GitHub apunta a `22a5be4` y figura inactivo.
  [Panel de producción](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4?environmentId=58d264ce-ad0b-4327-a1f1-01fb5e896291)
- **Staging.** El despliegue de `22a5be4` quedó en `Crashed` el 2026-12-06.
  PostgreSQL y Redis figuraban offline. Los logs mostraron `ENOTFOUND` para
  `postgres.railway.internal` y `redis.railway.internal`. Readiness devolvió
  `502` de fallback en el reintento.
  [Despliegue de staging](https://railway.com/project/16d9b935-4ce5-49c1-be71-8e776a74c8a4/service/1ca4bb6d-ecb9-49aa-88b1-5879df72ede7?environmentId=8d33db8d-4db7-4740-b5a4-3e32c6547b29&id=228200b7-b876-410a-a80c-c69d0c5c61ea#deploy)
- La rama de trabajo backend tiene 83 commits por encima de `main`
  (`4498b07`) y 233 por encima de `staging` (`22a5be4`).
  [Comparación con staging](https://github.com/expastore/expastore-backend/compare/staging...codex/architecture-phase-4)

## Vercel

- **Producción.** El dominio público apunta a `0ead058`, publicado el
  2026-08-12. La rama de trabajo está 43 commits por delante. El intento de
  producción desde `main` (`2eece40`) en noviembre fue bloqueado.
  [Despliegue activo](https://vercel.com/expastores-projects/expastore-frontend/5bNtMu13bYeWAGk3rBsnKdHKuqff)
- **Preview.** Vercel bloqueó `b56be5b` porque el autor del commit carece de
  acceso para contribuir al proyecto. El preview manual previamente
  documentado para `d59131c` sigue en `READY`.
  [Preview bloqueado](https://vercel.com/expastores-projects/expastore-frontend/ECz8yc6sJnt4QVGuy6djmhxtLapu)
- La rama de trabajo frontend tiene 38 commits por encima de `main`.
  Frente a `staging` tiene 145 commits propios y le falta un commit
  (`14a4d5c`) que publica `assetlinks.json` para enlaces Android.
  [Comparación con staging](https://github.com/expastore/expastore-frontend/compare/staging...codex/architecture-phase-4)
- En producción, `/`, `/login` y `/productos` devolvieron `200` y
  renderizaron su encabezado en Chromium de escritorio y móvil, sin
  desbordamiento horizontal en esos perfiles. La consola registró errores
  y el navegador observó respuestas `404` en peticiones de productos,
  configuración y CSRF. Vercel conserva el rewrite de `/api/*` hacia
  `api.expastore.com`. Una comprobación directa de `/api/v1/status` a
  través del dominio frontend recibió `403`.

## Pruebas locales

Node.js `24.22.3` y pnpm `11.4.0`.

- Backend. Aprobados `release:check`, tipado y build. OpenAPI reportó
  516 operaciones con cero discrepancias. Jest aprobó las 200 suites y
  1.064 pruebas, incluidos los umbrales de cobertura. El control local
  de release advirtió que Redis no estaba configurado.
- Frontend. Aprobados `release:check` local, arquitectura, lint estricto,
  tipado de aplicación y configuración, build y presupuesto de bundle.
  Vitest aprobó 140 pruebas y sus umbrales. Playwright aprobó 71 de 71
  escenarios con API simulada en Chromium de escritorio y móvil y Firefox.
- El control frontend en modo producción rechazó la URL de localhost del
  archivo local de entorno. Las variables del despliegue requieren una
  verificación propia en Vercel.

## Resultado

**NO-GO.** Prioridad operativa: recuperar PostgreSQL y Redis en staging,
comprobar respaldo y restore, y poner en servicio el candidato backend.
Después, resolver el acceso del autor en Vercel y verificar un preview
del candidato frontend contra ese staging, con referencias de entorno
explícitas. Las pruebas autenticadas y la limpieza de datos quedan pendientes.
