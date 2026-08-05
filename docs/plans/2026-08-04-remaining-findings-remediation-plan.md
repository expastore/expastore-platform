# Plan de remediación de hallazgos restantes — 2026-08-04

## Objetivo

Continuar después del cierre P0 y corregir los hallazgos P1, P2 y P3 confirmados en la auditoría general. El orden prioriza integridad, aislamiento entre usuarios, disponibilidad operativa y después errores visibles o deuda de contrato.

No se autoriza push ni cambios en producción. Las pruebas mutantes usarán datos descartables o transacciones controladas; no se ejecutará un restore real sobre la base compartida.

## Método de trabajo

Para cada fase:

1. Confirmar contrato y comportamiento vigente.
2. Implementar el cambio mínimo completo.
3. Añadir pruebas de éxito, error y concurrencia cuando aplique.
4. Ejecutar checks focales antes de avanzar.
5. Ejecutar verificaciones globales al cerrar el ciclo.
6. Validar las superficies afectadas en Google Chrome real.
7. Actualizar auditoría/estado y crear commits locales sin push.

## Fase 1 — Promociones

- Fusionar updates parciales con el estado persistido antes de normalizar y validar invariantes.
- Preservar `freeShipping` cuando el campo no viene en el payload.
- Validar valor/descuento y ventana temporal contra el tipo y fechas efectivos.
- Bloquear y revalidar el límite de uso dentro de la transacción de creación de orden.
- Probar actualizaciones parciales y dos consumos concurrentes con límite uno.

## Fase 2 — Operaciones administrativas y aislamiento

- Aprobaciones de agentes: compare-and-set/lock, ejecución única y estado fallido coherente.
- Proveedores de email: impedir cero proveedores activos cuando existe configuración y serializar activación/desactivación.
- Soporte inbound: correlacionar contra mensajes salientes y verificar pertenencia del remitente antes de adjuntar/reabrir.
- Probar carreras, fallos de ejecución y remitentes no autorizados.

## Fase 3 — CMS

- Crear revisión, actualizar punteros y publicar dentro de transacciones.
- Calcular el siguiente número bajo lock o mediante una estrategia segura ante concurrencia.
- Probar rollback ante fallo intermedio y dos revisiones simultáneas.

## Fase 4 — Logística

- Evitar desactivar/eliminar la última cobertura utilizable sin reemplazo explícito.
- Validar ventanas de entrega con el estado efectivo en updates parciales.
- Serializar provincias de zona y defaults/límite de direcciones; añadir constraints cuando expresen exactamente la invariante.
- Normalizar `DECIMAL` de tarifas en el límite frontend para eliminar `$N/A`.
- Probar guardrails y verificar shipping admin/checkout en Chrome.

## Fase 5 — Health profundo

- Mantener un health público mínimo.
- Mover o proteger el diagnóstico profundo con autenticación/permiso, rate limit y cache apropiados.
- Hacer coherentes `ok`, `status` y checks fallidos.
- Probar que un usuario anónimo no obtiene detalles internos.

## Fase 6 — P2

- Reportes: fallar o declarar resultado parcial; nunca convertir errores técnicos en KPIs cero.
- Wishlist: eliminar solo después de confirmar que el carrito aceptó el producto.
- Reviews helpful: voto único por usuario y paridad de validación entre endpoints.
- Media: compensación de uploads, eliminación remota segura y protección por referencias.
- Popup: separar clic de conversión real.
- Warranty settings: aplicar los ajustes o retirar controles placebo según contrato real.

## Fase 7 — P3 y deuda segura

- Retirar superficies duplicadas sin consumidores válidos.
- Corregir mensajes/efectos duplicados y DTOs obsoletos.
- No abordar refactors estructurales grandes sin pruebas que congelen el comportamiento.

## Verificación final

- Backend: arquitectura, typecheck, schema, OpenAPI, build y suite completa.
- Frontend: arquitectura, typecheck, lint estricto, build y pruebas afectadas.
- Base de desarrollo: constraints/migraciones y ausencia de deriva en invariantes reparadas.
- Google Chrome real: promociones, agentes, email/soporte, CMS, shipping, health/admin, reportes, wishlist, reviews, media y popups según las superficies modificadas.
- Cerrar Chrome y servidores temporales.
- Commits locales por repositorio; no hacer push.
