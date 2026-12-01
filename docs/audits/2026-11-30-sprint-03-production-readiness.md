# SPRINT-03 — Preparación para producción

Fecha: 2026-11-30.

## Naturaleza del documento

Esta auditoría es una fotografía histórica de la preparación local observada el
2026-11-30. El estado vigente vive en `SECURITY_STATUS.md` y el roadmap
transversal.

## Alcance

- backend `bfb215e`;
- privacidad y disponibilidad del antifraude de cupones;
- definición de observabilidad, alertas y rollback;
- Node.js `24.22.3` y pnpm `11.4.0`.

No se desplegó, migró ni modificó una base de datos real. No se validaron
staging, proveedores externos, entrega de alertas ni aprobación funcional.

## Evidencia técnica

- señales nuevas tokenizadas con HMAC-SHA256 y separación por tipo;
- migración aditiva que conserva el histórico y bloquea PII nueva en columnas
  antiguas mediante constraints `NOT VALID`;
- retención entre 1 y 90 días y purga desde el scheduler líder;
- `deny_coupon` como política recomendada: la degradación rechaza el descuento,
  no el checkout sin cupón;
- eventos estructurados para fallos de evaluación y retención;
- release check exige política, retención y salt explícitos en producción;
- release checks, arquitectura, code-health, typecheck y build aprobados;
- suite completa: 176 suites y 906 pruebas aprobadas.

## Resultado

Los controles de código están listos para revisión y staging. El dictamen sigue
siendo `NO-GO`: la migración, purga, alertas, restore, integraciones externas y
smoke autenticado requieren evidencia real antes de producción.
