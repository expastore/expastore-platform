# Auditoría de preparación local

Fecha: 2026-12-05.

Esta auditoría es una fotografía histórica del cierre local. El estado vigente
de seguridad se mantiene en [`SECURITY_STATUS.md`](../../SECURITY_STATUS.md).

## Alcance

- backend `874ed60`, incluidos `4542689`, `8b455f4` y `85da5fc`;
- frontend `13cfd43`;
- contrato OpenAPI, migraciones, PostgreSQL, Redis, Docker, recuperación,
  límites de abuso, dependencias y suites automatizadas;
- exclusión deliberada de Railway, proveedores reales y datos productivos.

## Evidencia backend

- `release:check`, arquitectura, code-health, seguridad SQL y OpenAPI/SDK:
  aprobados;
- contrato: 513 operaciones, cero discrepancias nuevas y cero breaking changes
  frente al baseline aprobado;
- suite: 184 suites y 926 pruebas aprobadas;
- typecheck y build: aprobados;
- `pnpm audit --audit-level=high`: cero hallazgos altos o críticos. Permanecen
  tres advisories moderados en `glob`/`minimatch` heredados únicamente por Jest
  29; forzar sus majors modernos globalmente rompe la cobertura. El override
  compatible se limitó a `test-exclude` y la suite de cobertura quedó verde;
- PostgreSQL desde cero: 166 migraciones aplicadas y cero pendientes;
- backup/restore: 80 tablas públicas y 166 migraciones en origen y restaurado;
- Redis distribuido: contador compartido entre dos instancias, secuencia
  `200, 200, 200, 429`;
- disponibilidad: `ready`, degradación al pausar Redis y recuperación a
  `ready` al reanudarlo;
- imagen Docker: build aprobado y estado `healthy`;
- reinicio: el proceso Node fue terminado de forma controlada, el contador de
  reinicios pasó de 0 a 1 y el servicio regresó a `ready`;
- carga local: 1.000 solicitudes, concurrencia 50, cero fallos, 2.597,8
  solicitudes/s, p95 35,8 ms y p99 67,3 ms.
- GitHub Actions sobre `874ed60`: Backend CI `47568661102` y Backend Secret
  Scan `47568661191`, ambos aprobados.

Durante la prueba se encontró que los handlers de excepciones del logger podían
absorber un error fatal anterior al bootstrap y dejar el contenedor vivo pero
inservible. Se retiraron esos handlers globales; ahora una configuración
obligatoria ausente termina con código 1, permitiendo al orquestador reiniciar
el proceso. La regresión está cubierta por prueba.

## Evidencia frontend

- arquitectura, code-health, typecheck y lint estricto: aprobados;
- build de producción: aprobado;
- `pnpm audit --audit-level=high`: sin vulnerabilidades conocidas;
- Vitest/Testing Library: 78 pruebas unitarias y de integración aprobadas;
- cobertura del núcleo crítico: 96,32% statements, 91,27% branches, 100%
  functions y 97% lines, con umbrales obligatorios en CI;
- Playwright: 57 de 57 escenarios E2E aprobados;
- GitHub Actions sobre frontend `95dce42`: CI `47569805075` y Secret Scan
  `47569805118`, ambos aprobados.

## Seguridad revisada

- el guard SQL no detectó interpolación dinámica en queries o literals;
- las pruebas cubren autorización/IDOR, CSRF, firmas de webhooks, validación de
  uploads, sanitización, límites de request y rate limiting;
- los workflows de ambos repositorios conservan un job dedicado de Gitleaks;
- no se ejecutó una imagen de terceros con los repositorios montados: esa
  opción fue descartada para no exponer código o posibles secretos fuera de la
  frontera local. El escaneo completo de historial queda a cargo del gate CI ya
  configurado.

## Resultado

`LOCAL READY` para iniciar la fase de staging. No equivale a `GO` de
producción. Continúan pendientes por depender de infraestructura real:

- activar Railway y aplicar migraciones en staging;
- verificar backup/restore y rollback en el entorno;
- probar entrega real de alertas y uptime externo;
- validar SMTP/IMAP, pagos, tracking y demás proveedores con recursos
  descartables;
- ejecutar smoke autenticado de catálogo, carrito, checkout, pagos, pedidos y
  administración;
- observar logs, métricas, rate limits y consumo bajo tráfico del entorno.
