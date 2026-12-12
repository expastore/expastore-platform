# Segunda auditoría integral de ExpaStore

Fecha: 2026-12-02.

## Naturaleza y alcance

Esta auditoría es una fotografía histórica del árbol revisado el 2026-12-02.
El estado vivo de seguridad permanece en `SECURITY_STATUS.md` y el trabajo
futuro en `docs/plans/ROADMAP.md`.

Se revisaron los tres repositorios independientes del workspace con Node.js
`24.22.3` y pnpm `11.4.0`:

- plataforma: `8727a14` al inicio;
- backend: `d6fe84b` al inicio;
- frontend: `aa4ea50` al inicio.

Los tres árboles estaban limpios. No se hizo push, merge, PR, despliegue ni
cambio de datos. No se usaron credenciales ni recursos productivos.

## Controles ejecutados

Backend:

- `release:check`, arquitectura, code-health, OpenAPI y SDK: aprobados;
- typecheck y build: aprobados;
- `pnpm audit --audit-level=moderate`: sin vulnerabilidades conocidas;
- suite completa: aprobada, 178 archivos de prueba ejecutados con salida 0; la
  repetición final incorpora las regresiones de redacción añadidas durante la
  auditoría;
- advertencia local: Redis no está configurado, por lo que no se validó el
  comportamiento distribuido entre réplicas.

Frontend:

- release check, arquitectura final FSD, code-health, typecheck y lint estricto:
  aprobados;
- build y presupuesto: aprobados, 139 chunks y 3715,5 KiB de JavaScript;
- Playwright: 57/57 E2E aprobadas antes y después de actualizar Router;
- audit inicial: dos vulnerabilidades altas y una moderada en
  `react-router 7.18.3`;
- audit final: sin vulnerabilidades conocidas con `7.18.5`.

Transversal:

- se revisaron auditorías anteriores, estado vivo, roadmap y runbooks;
- se verificaron ramas, remotos, commits y estado Git por repositorio;
- se ejecutó un analizador independiente de código no utilizado como señal
  auxiliar, seguida de revisión manual de assets, barriles y cargas externas.

## Hallazgos iniciales

| ID | Severidad | Tipo | Categoría | Propietario | Evidencia y riesgo | Esfuerzo | Dependencia externa | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AUD2-001 | Alta | Defecto confirmado | Dependencias | Frontend | `react-router 7.18.3` estaba afectado por GHSA-2rq8-3rm6-2w8f, GHSA-qhgm-jj2j-75wj y GHSA-mjj8-rxh9-q8f | Bajo | No | Resuelto en `c422da2` |
| AUD2-002 | Media | Defecto confirmado | Privacidad y logs | Backend | `logger.ts` y `secure-logger.ts` ocultaban credenciales, pero llamadas reales podían persistir correo, teléfono, documento e IP | Medio | No | Resuelto en `0fa7e46` |
| AUD2-003 | Media | Validación pendiente de infraestructura | Operación | Plataforma | Redis distribuido, staging Railway, migraciones, restore, alertas, SMTP/IMAP, tracking y smoke autenticado carecen de evidencia vigente | Alto | Sí | Pendiente |
| AUD2-004 | Baja | Deuda técnica | Contrato | Backend | `openapi-typescript` advierte ambigüedad entre la superficie estática `sensitive-changes` y `/{id}/set-default`; Express registra primero la ruta estática y las pruebas de contrato pasan | Medio | No | Pendiente; no es una explotación demostrada |
| AUD2-005 | Baja | Falso positivo de herramienta | Calidad | Backend | Jest 29 reporta el servidor de una prueba como handle abierto bajo Node 24 incluso después de cierre de conexiones, `unref` y `Symbol.asyncDispose`; la prueba termina y el proceso sale con código 0 | Medio | No | Documentado, no marcado como resuelto |
| AUD2-006 | Media/Baja | Deuda técnica | Mantenimiento | Ambos | Persisten archivos por encima de las guías; los guardrails impiden crecimiento, pero no sustituyen su descomposición | Alto | No | Pendiente y acotado por baseline |

No se confirmó una vulnerabilidad crítica nueva. Los hallazgos históricos de
auth, cupones, carrito, pagos, uploads, webhooks e IDOR conservan regresiones
específicas en la suite actual.

## Código muerto y dependencias sin uso

El backend compila con `noUnusedLocals` y `noUnusedParameters`, y sus gates
pasaron. El frontend mantiene esos flags desactivados por la migración histórica,
por lo que se ejecutó Knip como señal auxiliar. Reportó tres archivos públicos y
numerosos exports de barriles:

- `public/brand-manual/script.js` y `style.css` son assets publicados fuera del
  grafo TypeScript;
- `public/sw-push.js` es el service worker servido por ruta pública;
- muchos exports son APIs públicas de slices o tipos compartidos.

No se eliminó ninguno basándose solo en la herramienta. La limpieza reciente
ya está en backend `d6fe84b` y frontend `aa4ea50`; las señales restantes se
mantienen como backlog para verificación por consumidor, carga dinámica y ruta
pública.

## Sprints ejecutados

### SPRINT-08 — Dependencia vulnerable de routing

- Alcance: frontend, `react-router-dom` y lockfile.
- Cambio: `7.18.3` a `7.18.5`.
- Aceptación: audit limpio, gates, build, presupuesto y 57 E2E.
- Resultado: aprobado.
- Commit: frontend `c422da2` (`fix(security): actualizar React Router`).

### SPRINT-09 — Minimización de PII en logs

- Alcance: los dos loggers backend y pruebas unitarias.
- Cambio: sanitizador único que conserva redacción de credenciales, claves,
  tarjetas, CVV y SSN, y añade correo, remitente/destinatario, teléfono,
  documento e IP.
- Los identificadores técnicos `requestId` y `userId` se conservan para
  correlación.
- Aceptación: 14 regresiones focalizadas, typecheck, arquitectura y code-health.
- Resultado: aprobado.
- Commit: backend `0fa7e46` (`fix(security): redactar datos personales en logs`).

### SPRINT-10 — Investigación de estabilidad de Jest

- Alcance: prueba HTTP multipart de cambios sensibles bancarios.
- Se reprodujo el aviso en aislamiento y se probaron cierres explícitos sin
  eliminarlo. Los intentos se revirtieron y el árbol quedó limpio.
- Resultado: clasificado como falso positivo de detección bajo la combinación
  Jest 29/Node 24; no existe commit de aplicación ni se afirma resolución.

### SPRINT-11 — Evidencia transversal

- Alcance: auditoría, estado vivo, roadmap, estado maestro e índice.
- Aceptación: enlaces locales válidos, hashes propietarios registrados y
  árboles independientes limpios.
- Resultado: este commit de plataforma se registra al cierre.

## Riesgos y deuda restante

- El dictamen de producción continúa en `NO-GO` por falta de evidencia real de
  staging, restore, proveedores, alertas y aprobación funcional.
- La advertencia OpenAPI debe resolverse mediante una decisión contractual; no
  se retiró una ruta pública durante un sprint de seguridad.
- Los archivos grandes requieren refactors de comportamiento estable por
  dominio, no una limpieza masiva.
- ESLint 8 y varias transitivas están deprecadas aunque el audit no reporta CVE;
  su actualización requiere un sprint de tooling separado.
- Redis, PostgreSQL, Cloudinary, SMTP/IMAP, PayPal/Payphone, Vercel y Railway no
  fueron validados contra infraestructura real en esta sesión.

## Dictamen

La base local queda más segura que al inicio y los defectos incluidos en
SPRINT-08 y SPRINT-09 tienen código, pruebas y commits. El dictamen operativo
permanece **NO-GO**: las validaciones externas no se sustituyen con evidencia
local.
