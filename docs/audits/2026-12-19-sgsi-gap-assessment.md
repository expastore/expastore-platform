# Evaluación de brecha SGSI, privacidad y SOC 2

Fecha: 2026-12-19.

## Naturaleza y alcance

Esta auditoría es una fotografía histórica del código y la documentación local.
No es una certificación ISO, un informe SOC 2 ni una opinión legal. El alcance
técnico revisado comprende el frontend web, la API, sus pipelines y la
documentación transversal. No se inspeccionaron contratos, expedientes de
personal, consolas de proveedores, configuración efectiva de GitHub, Railway,
Vercel, Cloudflare, PostgreSQL o Redis, ni evidencia de un período de operación.

Revisiones base:

- raíz: `e996ebd39078d8b01ca3c1c792c7b4341900e45f`;
- backend: `93abfdcaec1462b2832393433d4dc2104abc12aa`;
- frontend: `f0c519e4da1b9386391b87fabdaebd6d13d777f0`.

Los tres árboles se revisaron con cambios locales. En particular, el backend
contenía una refactorización de checkout ajena a esta auditoría. Por ello, los
resultados no se atribuyen a un commit limpio.

## Marcos usados

- ISO/IEC 27001:2022 y su enmienda 1:2024, como requisitos para el SGSI;
- ISO/IEC 27701:2025, edición vigente y autónoma para el sistema de gestión de
  información de privacidad (PIMS);
- Trust Services Criteria 2017 con puntos de foco revisados en 2022, vigentes
  para SOC 2 en la fecha de esta revisión. La propuesta AICPA para 2027 no se
  trató como requisito vigente.

La matriz usa únicamente categorías y objetivos de alto nivel. Para una
certificación o atestación formal se necesitan las publicaciones licenciadas,
la definición aprobada del alcance y un auditor competente e independiente.

## Método

Se inspeccionaron controles existentes de identidad, autorización, auditoría,
sesiones, cifrado, minimización de logs, recuperación, disponibilidad, CI,
pruebas, escaneo de secretos, dependencias, configuración HTTP y despliegue.
Cada conclusión se clasificó como:

- **evidenciado**: existe código, configuración o prueba local identificable;
- **parcial**: existe una parte técnica, pero falta evidencia operativa o de
  gobierno;
- **no evidenciado**: el repositorio no permite demostrar el control;
- **no aplicable por decidir**: la organización debe justificar su decisión en
  la Declaración de Aplicabilidad.

## Resultado ejecutivo

ExpaStore tiene una base técnica de seguridad considerable, pero no existe
evidencia suficiente para afirmar que opera un SGSI/PIMS conforme ni que está
preparado para un informe SOC 2. La mayor brecha es de sistema de gestión:
alcance aprobado, responsables, inventario y clasificación, criterios de
riesgo, tratamiento, Declaración de Aplicabilidad, auditoría interna, revisión
de dirección, gestión de proveedores y registros de privacidad.

La revisión detectó cuatro mejoras técnicas de bajo riesgo que sí podían
aplicarse sin información externa:

1. ejecutar el contenedor backend como usuario `node`, preparando como rutas
   mutables `uploads`, `logs` y `backups`;
2. incorporar HSTS de un año y `strict-origin-when-cross-origin` al frontend;
3. convertir `pnpm audit --audit-level=moderate` en compuerta explícita de CI;
4. mantener actualizaciones semanales de paquetes y elevar las de Actions de
   mensuales a semanales;
5. fijar todas las Actions a hashes verificados y evitar que checkout conserve
   credenciales en el repositorio de trabajo;
6. excluir historial Git, configuración CI, `.npmrc`, variables y material
   criptográfico del contexto de construcción Docker.

Las implementaciones terminaron integradas en `main` y con CI verde en sus
repositorios propietarios. La validación del contenedor backend en el entorno
desplegado permanece pendiente.

## Matriz de brechas

| Dominio | Evidencia observada | Estado | Brecha para cerrar |
| --- | --- | --- | --- |
| Contexto, alcance y liderazgo | Arquitectura y alcance técnico documentados parcialmente | No evidenciado | Aprobar alcance, partes interesadas, política, objetivos, autoridad y recursos del SGSI/PIMS |
| Riesgos y aplicabilidad | Auditorías técnicas e historial de hallazgos | Parcial | Definir metodología, apetito, propietarios, registro de riesgos, plan de tratamiento y Declaración de Aplicabilidad |
| Activos y datos | Modelos, variables y módulos permiten inferir activos | No evidenciado | Inventario autorizado, propietario, clasificación, ubicación, flujo, retención y eliminación |
| Acceso e identidad | RBAC, permisos administrativos, 2FA/PIN, sesiones, rate limits y pruebas | Evidenciado técnicamente | Recertificación periódica, altas/bajas, segregación y evidencia operativa de revisiones |
| Desarrollo seguro | Arquitectura, typecheck, lint, pruebas, cobertura, secret scan y contratos | Parcial | Política SDLC aprobada, revisión obligatoria, SAST efectivo, modelado de amenazas y métricas de remediación |
| Vulnerabilidades y suministro | Lockfiles, auditorías y Gitleaks; gates y SBOM ejecutados en CI en backend y frontend | Parcial | Aprobar SLA por severidad, revisar alertas y aprobar la retención de evidencia por release |
| Configuración y despliegue | Release checks, entornos separados y headers versionados | Parcial | Verificar configuración efectiva, branch protection, aprobaciones, rollback y mínimo privilegio en proveedores |
| Registro y monitoreo | Auditoría administrativa, redacción de PII, alertas y health checks | Parcial | Retención aprobada, integridad, acceso, sincronización horaria, cobertura y revisión periódica demostrables |
| Continuidad y recuperación | Backups, restore transaccional y harnesses | Parcial | RTO/RPO aprobados, calendario de ejercicios y evidencia reciente por entorno |
| Incidentes | Alertas y documentación de incidentes puntuales | Parcial | Plan aprobado, roles, clasificación, comunicación, privacidad, ejercicios y lecciones aprendidas |
| Proveedores | Integraciones identificables en código | No evidenciado | Inventario, criticidad, diligencia, contratos, subencargados, salida y revisión periódica |
| Privacidad ISO/IEC 27701 | Aviso de privacidad, sanitización y minimización técnica parcial | No evidenciado como PIMS | Roles controlador/encargado, finalidades, base jurídica, ROPA, DPIA, derechos, consentimiento, transferencias y retención |
| SOC 2 | Controles técnicos versionados y pruebas automatizadas | No evidenciado como atestación | Descripción del sistema, criterios aplicables, población de controles, evidencia temporal y examen por CPA independiente |
| Auditoría y mejora | Auditorías fechadas y `SECURITY_STATUS.md` | Parcial | Programa de auditoría interna, no conformidades, acciones correctivas, revisión de dirección y mejora continua |

## Riesgos técnicos abiertos observados

- La CSP del frontend conserva `'unsafe-inline'` en scripts y estilos y una
  lista amplia de terceros de pago. No se endureció porque requiere pruebas
  reales de PayPal, PayPhone, Turnstile y 3DS; retirarlo sin esa evidencia puede
  romper pagos o autenticación.
- La cabecera HSTS añadida no usa `includeSubDomains` ni `preload`; no se puede
  asumir que todos los subdominios estén listos para esa política.
- La primera auditoría del backend detectó `semver 7.5.4`, transitivo de
  `umzug`/`@rushstack`, afectado por un advisory moderado de ReDoS. Se fijó solo
  esa rama a `7.8.6`; la repetición de `pnpm audit --audit-level=moderate`
  terminó sin vulnerabilidades conocidas en backend y frontend.
- El advisory crítico de Vite `GHSA-p4f5-76q4-ffq7`/`CVE-2026-140097`,
  publicado en GitHub Advisory Database el 2026-12-16, permite ejecución remota
  de código cuando una versión afectada expone el servidor de desarrollo a la
  red. El frontend tenía Vite `8.4.0`, fuera de los rangos afectados publicados;
  aun así se actualizó preventivamente a `8.4.4`. Con esa versión aprobaron
  `pnpm audit`, baseline de seguridad, arquitectura, code-health, tipos, lint,
  build, 144 pruebas unitarias y 108 pruebas E2E; una prueba E2E opt-in se
  omitió por su configuración.
- Se añadieron workflows SBOM separados para backend y frontend con Syft
  `1.58.0`, salida CycloneDX JSON, artefactos con retención de 30 días,
  permisos `contents: read`, checkout sin credenciales y Action fijada al hash
  verificado del release `v0.24.4`. El binario oficial de Syft se descargó en
  una carpeta temporal y su SHA-256 coincidió con el manifiesto publicado. La
  prueba local produjo SBOM CycloneDX con 1.644 componentes detectados en el
  árbol backend y 636 en frontend; las salidas temporales se eliminaron. Los
  workflows aprobaron en CI:
  [backend](https://github.com/expastore/expastore-backend/actions/runs/50503544023)
  y [frontend](https://github.com/expastore/expastore-frontend/actions/runs/50503609375).
  Las cifras locales no constituyen un inventario organizacional aprobado.
- CodeQL soporta JavaScript/TypeScript. La API de GitHub confirmó que ambos
  repositorios son privados y que code scanning no está habilitado. Los
  intentos autorizados de habilitar Code Security y Advanced Security
  devolvieron `422`; GitHub indicó que Advanced Security no fue adquirido.
  Como alternativa se ejecutó la imagen
  oficial Semgrep CE `1.189.0`, fijada al digest
  `sha256:2408c330d17e5454690bb878ecbe48161ca20dca131c763128f0dc4b01e27d40`,
  con motor OSS y métricas deshabilitadas. Los rulesets comunitarios general y
  específicos no terminaron dentro de la ventana local de validación; no hubo
  informe revisable, las salidas parciales se eliminaron y no se añadió un gate
  que no hubiera sido demostrado estable.
- Arquitectura, code-health, tipos, release checks y builds aprobaron en ambos
  repositorios. La validación limpia del backend sobre `main` aprobó 212/212
  suites y 1.137 pruebas; la prueba específica del hardening
  (`runtime-resilience.test.ts`) aprobó 3/3. El
  [PR backend 47](https://github.com/expastore/expastore-backend/pull/47) se
  integró en `ab7fcc3`; CI, Gitleaks y SBOM aprobaron. El
  [PR frontend 26](https://github.com/expastore/expastore-frontend/pull/26) se
  integró en `a40c5c3`; CI —incluido E2E—, Gitleaks, SBOM y Vercel aprobaron.
- Los tags de `actions/checkout`, `actions/setup-node`, `pnpm/action-setup` y
  `gitleaks/gitleaks-action` se resolvieron mediante `git ls-remote` y quedaron
  fijados a hashes de 40 caracteres. Los siete workflows modificados se
  validaron sintácticamente con `js-yaml`.
- Docker Desktop 29.7.2 se inició para la validación. La imagen
  `expastore-backend:sgsi-local` construyó correctamente, declaró usuario
  `node`, ejecutó con UID 1000, escribió en `uploads`, `logs` y `backups`, y
  rechazó escritura directa en `/app`. La comprobación fue local y efímera; no
  sustituye la verificación del despliegue. No había contenedores activos y
  Docker Desktop se detuvo al finalizar.
- Los pendientes operativos existentes en `SECURITY_STATUS.md` siguen abiertos
  hasta contar con evidencia real del entorno.

## Criterio de salida

No usar expresiones como “cumple ISO”, “certificado”, “SOC 2 compliant” o
“SOC 2 Type II” hasta que exista alcance aprobado, controles operados durante el
período definido, evidencia revisada y el informe o certificado emitido por el
tercero competente. El cierre operativo requiere comprobar la imagen backend
sin privilegios en el entorno desplegado y conservar evidencia periódica de
los controles; el despliegue preview del frontend sí aprobó en esta fase.
