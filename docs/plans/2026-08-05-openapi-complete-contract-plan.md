# Plan para completar el contrato OpenAPI de ExpaStore — 2026-08-05

## Objetivo

Convertir `expastore-backend/openapi/openapi.yaml` en el contrato HTTP completo y verificable de ExpaStore, suficiente para generar clientes web o móviles sin consultar controladores, rutas ni servicios frontend para descubrir comportamientos ocultos.

Este objetivo exige corregir tanto la especificación como cualquier implementación que contradiga el contrato. OpenAPI cubrirá HTTP; Socket.IO, Web Push y eventos asíncronos tendrán contratos complementarios enlazados desde la documentación principal.

## Línea base

La medición estática inicial muestra:

- 260 paths y 323 operaciones en OpenAPI;
- 323 `operationId`, por lo que las operaciones actuales sí tienen identificador;
- 178 apariciones de `GenericDataResponse`;
- 156 operaciones con `x-source-route`;
- aproximadamente 510 declaraciones directas de rutas Express en 49 archivos;
- 369 llamadas HTTP detectables en 51 archivos de servicios frontend;
- `check-openapi-sync.ts` solo comprueba existencia y versión 3.1.0; todavía no compara el contrato con el runtime.

Estas cifras son una línea base, no un porcentaje definitivo. Los prefijos montados, routers anidados, expresiones en parámetros y handlers declarados en varias líneas deben resolverse mediante un inventario semántico antes de calcular cobertura real.

## Definición de “100%”

Se considerará completo cuando se cumplan simultáneamente estas condiciones:

1. Toda operación HTTP montada en runtime existe en OpenAPI con método y path equivalentes.
2. Ninguna operación OpenAPI apunta a una ruta inexistente o retirada.
3. Cada operación declara audiencia, autenticación, permisos, parámetros, request body, respuestas y errores reales.
4. Cada payload propio tiene schema concreto; no quedan respuestas genéricas para datos controlados por ExpaStore.
5. Cookies, Bearer, CSRF, refresh, 2FA y logout coinciden con el comportamiento real para web y móvil.
6. Uploads, descargas, webhooks, paginación, filtros, ordenamiento e idempotencia están descritos.
7. Un cliente generado desde OpenAPI compila y completa los flujos móviles críticos sin tipos escritos manualmente.
8. CI bloquea rutas sin contrato, contratos sin ruta y cambios incompatibles no declarados.
9. Los eventos no HTTP están documentados en un contrato complementario y enlazados desde el portal de API.

## Principios de trabajo

- El backend real y sus pruebas determinan el comportamiento vigente; las contradicciones se resuelven explícitamente, no se ocultan en la documentación.
- No se elimina una ruta solo porque no aparezca en el frontend. Primero se clasifica como pública, móvil, administrativa, webhook, interna, legacy o muerta.
- Toda eliminación pública requiere búsqueda de consumidores, periodo de deprecación cuando aplique y prueba de ausencia de uso.
- Los schemas se construyen desde DTOs de entrada y presenters de salida, no directamente desde modelos Sequelize.
- Los detalles internos, secretos y datos sensibles nunca deben aparecer en ejemplos o schemas públicos.

## Fase 1 — Inventario canónico del runtime

### Trabajo

1. Crear un extractor que recorra los montajes de `app.ts`, routers anidados y archivos `*.routes.ts`.
2. Generar un manifiesto estable con método, path final, archivo fuente, handler, middlewares, autenticación y módulo.
3. Detectar rutas duplicadas, sombras por orden, routers no montados y expresiones de parámetros incompatibles con OpenAPI.
4. Extraer un segundo inventario de llamadas realizadas por el frontend.
5. Comparar manifiesto runtime, OpenAPI y consumidores en un reporte versionable.

### Salidas

- manifiesto de operaciones HTTP;
- reporte `runtime ↔ OpenAPI ↔ frontend`;
- conteo real de cobertura, sin aproximaciones por regex;
- lista de contradicciones priorizada por flujo de negocio.

### Criterio de cierre

Cada ruta queda identificada por un ID estable y tiene propietario funcional.

## Fase 2 — Clasificación, eliminación y deprecación

### Trabajo

Clasificar cada operación en una de estas decisiones:

- **Conservar y documentar**: comportamiento vigente y necesario.
- **Corregir implementación**: el contrato deseado es correcto, pero el runtime difiere.
- **Corregir OpenAPI**: el runtime es correcto y la especificación está desactualizada.
- **Unificar**: existen rutas duplicadas para la misma capacidad.
- **Deprecar**: hay consumidores activos que requieren transición.
- **Eliminar**: ruta no montada, duplicada sin consumidor o funcionalidad abandonada.
- **Restringir**: operación interna o administrativa expuesta con controles insuficientes.

Antes de eliminar se comprobarán imports, frontend, scripts, webhooks, documentación, registros de staging disponibles y pruebas. Las rutas de proveedores o callbacks externos se conservan hasta validar sus configuraciones reales.

### Criterio de cierre

No existen rutas huérfanas, duplicadas sin justificación ni endpoints legacy sin una decisión registrada.

## Fase 3 — Autenticación web y móvil

### Trabajo

1. Definir dos transportes soportados:
   - web: cookies HttpOnly y CSRF;
   - móvil: `Authorization: Bearer`, refresh token rotatorio y almacenamiento seguro del dispositivo.
2. Resolver la contradicción actual de `/auth/refresh`, cuya documentación admite body pero el controlador solo lee cookie.
3. Definir cómo un cliente móvil recibe access y refresh tokens sin exponerlos al cliente web.
4. Agregar `bearerAuth` y expresar correctamente las alternativas de seguridad por operación.
5. Documentar registro, PIN, login, 2FA, refresh, logout, revocación, expiración, dispositivos y códigos de error.
6. Probar aislamiento de sesiones, rotación, replay, revocación y compatibilidad web existente.

### Criterio de cierre

Una aplicación móvil nueva puede iniciar sesión, renovar, completar 2FA, consumir rutas protegidas y cerrar sesión usando únicamente el contrato publicado.

## Fase 4 — Schemas y semántica HTTP completos

### Trabajo

1. Sustituir `GenericDataResponse` por schemas concretos de cada operación.
2. Crear DTOs y presenters explícitos donde los controladores aún devuelvan modelos o objetos ad hoc.
3. Normalizar los envelopes de éxito, error y validación sin alterar respuestas públicas de forma accidental.
4. Documentar:
   - códigos y estados HTTP reales;
   - campos requeridos, opcionales y nullable;
   - enums, formatos, límites y patrones;
   - paginación, filtros y ordenamiento;
   - multipart, archivos y límites de tamaño;
   - headers de rate limit, caché, idempotencia y correlación;
   - ejemplos anonimizados de request y response.
5. Marcar campos de solo lectura, escritura, sensibles o deprecados.

### Criterio de cierre

El generador produce modelos tipados útiles y ninguna respuesta propia depende de `Record<string, unknown>` o equivalentes genéricos.

## Fase 5 — Cobertura por dominios

La actualización se ejecutará en olas que siempre cierren código, OpenAPI y pruebas juntos:

1. **Plataforma y acceso**: status, maintenance, CSRF, auth, sesiones, uploads y configuración pública.
2. **Descubrimiento**: productos, categorías, búsqueda, promociones, CMS, popups y ubicaciones.
3. **Compra**: carrito, wishlist, cupones, checkout draft, cotización, pickup, órdenes, pagos y transferencias.
4. **Poscompra**: tracking, Delivery PIN, acceso digital, reseñas, garantías, soporte y contacto.
5. **Cuenta**: perfil, direcciones, facturación, preferencias, notificaciones, dispositivos y seguridad.
6. **Administración**: usuarios, productos, checkout, pagos, shipping, CMS, agentes, reportes, auditoría, backups, seguridad y correo.
7. **Integraciones**: webhooks, callbacks de pago, inbound email, Cloudinary y proveedores logísticos.

Cada ola incluye pruebas de contrato, lint, generación de cliente y smoke tests del flujo afectado antes de continuar.

## Fase 6 — Eventos y capacidades fuera de OpenAPI

### Trabajo

1. Inventariar eventos Socket.IO emitidos y consumidos.
2. Crear un contrato AsyncAPI o equivalente para nombres, payloads, autenticación y reconexión.
3. Separar Web Push del futuro push móvil nativo; documentar qué requiere FCM/APNs y qué pertenece al navegador.
4. Documentar deep links, callbacks de pago y navegación desde notificaciones.
5. Enlazar estos contratos desde el portal OpenAPI para ofrecer una entrada única a desarrolladores.

### Criterio de cierre

Ninguna funcionalidad necesaria para una app móvil queda implícita únicamente en el frontend web.

## Fase 7 — Automatización que impida nueva deriva

### Trabajo

Reemplazar el control nominal actual por verificaciones que fallen cuando:

- exista una ruta runtime sin operación OpenAPI;
- exista una operación OpenAPI sin ruta runtime;
- método, path, seguridad o parámetros no coincidan;
- falte `operationId`, tag, `x-source-route` o audiencia;
- un `operationId` esté duplicado;
- una operación propia use un schema genérico no autorizado;
- las respuestas observadas en pruebas no validen contra su schema;
- un cambio incompatible no incremente versión o no pase la política de deprecación.

La pipeline ejecutará lint OpenAPI, comparación semántica, pruebas de contrato, detección de breaking changes y generación del SDK.

### Criterio de cierre

No puede integrarse una ruta nueva o modificada sin actualizar su contrato y sus pruebas.

## Fase 8 — Cliente generado y certificación móvil

### Trabajo

1. Generar un SDK de referencia desde el contrato limpio.
2. Compilar al menos un cliente móvil objetivo y un cliente TypeScript de control.
3. Ejecutar contra un entorno descartable los recorridos:
   - registro/login/2FA/refresh/logout;
   - catálogo, búsqueda y detalle;
   - carrito, cupón, checkout y pago de prueba;
   - retiro y envío;
   - órdenes, tracking y cancelación permitida;
   - perfil, direcciones, notificaciones, reseñas y garantía.
4. Verificar expiración, errores, reintentos, pérdida de red e idempotencia.
5. Publicar guía de inicio, selección de servidor, autenticación y manejo de errores.

### Criterio de cierre

Los flujos certificados no contienen endpoints, campos o reglas añadidos manualmente fuera del contrato generado.

## Estrategia de pruebas

- pruebas unitarias de DTOs y presenters;
- pruebas de inventario y paridad exacta de operaciones;
- validación de requests y responses contra OpenAPI;
- pruebas de autorización por audiencia y rol;
- regresión completa del backend;
- arquitectura, typecheck, schema, lint OpenAPI y build;
- typecheck, arquitectura, lint y build del frontend;
- compilación del SDK generado;
- pruebas end-to-end de web y móvil sobre datos descartables;
- smoke test en Google Chrome para proteger el cliente actual.

## Orden de commits recomendado

1. Inventario y controles de paridad.
2. Limpieza/deprecación de rutas.
3. Autenticación móvil y contrato de seguridad.
4. Contratos de plataforma y acceso.
5. Contratos de descubrimiento y compra.
6. Contratos de poscompra y cuenta.
7. Contratos administrativos e integraciones.
8. Contrato de eventos y SDK móvil.
9. Documentación, certificación y cierre transversal.

Cada commit debe ser reversible, mantener las suites verdes y evitar mezclar eliminaciones masivas con cambios de comportamiento no relacionados.

## Evidencia final requerida

- reporte de paridad con cero faltantes en ambos sentidos;
- lista de rutas eliminadas o deprecadas y sus consumidores revisados;
- listado de operaciones por audiencia;
- cero schemas genéricos para respuestas propias;
- resultado del detector de breaking changes;
- SDK generado y compilado;
- evidencia de recorridos web y móvil;
- commits propietarios de backend y frontend;
- actualización del estado transversal y de la auditoría histórica relacionada.

## Resultado esperado

Al completar este plan, OpenAPI será suficiente para implementar una nueva aplicación sobre todos los endpoints HTTP soportados. Las capacidades asíncronas o específicas de plataforma estarán cubiertas por contratos complementarios, evitando presentar OpenAPI como si pudiera describir por sí solo todo el sistema.
