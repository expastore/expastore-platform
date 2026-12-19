# Plan de hardening y establecimiento del SGSI/PIMS

Fecha: 2026-12-19.
Estado: propuesto; requiere aprobación organizacional.

## Objetivo

Establecer un sistema de gestión verificable para seguridad y privacidad,
apoyado en ISO/IEC 27001:2022/Amd 1:2024, ISO/IEC 27701:2025 y los Trust
Services Criteria vigentes de SOC 2. El objetivo no es producir una etiqueta de
cumplimiento, sino operar controles, conservar evidencia y someterlos después a
la evaluación independiente que corresponda.

## Alcance provisional

Frontend ExpaStore, API, bases de datos, caché, repositorios, CI/CD, proveedores
que procesan información o participan en la entrega del servicio y las personas
con acceso administrativo. Dirección debe confirmar límites, exclusiones,
sedes, entidades legales, productos y responsabilidades antes de aprobar el
alcance.

## Fases y entregables

### 1. Gobierno y alcance

- designar patrocinador, responsable del SGSI, responsable de privacidad y
  propietarios de activos/riesgos;
- aprobar alcance, partes interesadas, requisitos legales/contractuales y el
  efecto pertinente del cambio climático;
- aprobar política, objetivos medibles, comunicación y control documental.

Criterio de salida: documentos aprobados, responsables nominados y registro de
versiones. Propietarios actuales: por designar.

### 2. Riesgo y aplicabilidad

- definir escalas de impacto/probabilidad, criterios de aceptación y frecuencia;
- inventariar activos, información, servicios, proveedores y dependencias;
- evaluar riesgos de confidencialidad, integridad, disponibilidad y privacidad;
- aprobar tratamiento, riesgo residual y Declaración de Aplicabilidad.

Criterio de salida: cada riesgo tiene propietario, tratamiento, fecha, evidencia
y aceptación explícita; ningún control se marca aplicable/no aplicable sin
justificación.

### 3. Privacidad

- identificar a ExpaStore como controlador y/o encargado por tratamiento;
- mantener ROPA, finalidades, categorías, destinatarios, ubicación, retención y
  base jurídica;
- establecer DPIA, atención de derechos, consentimiento cuando aplique,
  incidentes de privacidad, transferencias y gestión de subencargados;
- contrastar el programa con la legislación aplicable mediante asesoría legal.

Criterio de salida: el flujo real front-back-proveedores es trazable y cada dato
personal tiene finalidad, base, retención, acceso y eliminación definidos.

### 4. Controles técnicos prioritarios

- confirmar por CI los gates de dependencias, secretos, arquitectura, tipos,
  pruebas y cobertura;
- ejecutar la imagen backend sin privilegios y comprobar sus rutas mutables;
- validar headers del frontend desplegado y evaluar una CSP sin
  `'unsafe-inline'` mediante `Report-Only` antes de bloquear;
- habilitar SAST compatible con el plan de GitHub o conservar evidencia de una
  alternativa equivalente;
- producir y archivar SBOM por release;
- verificar privilegios, cifrado, backups, restore, monitoreo y retenciones en
  cada proveedor.

Criterio de salida: comandos del runbook verdes, evidencia por commit y
excepciones con propietario y vencimiento.

### 5. Operación y evidencia

- ejecutar revisiones de acceso, proveedores, vulnerabilidades y riesgos;
- probar incidentes, continuidad y restauración con objetivos RTO/RPO aprobados;
- conservar tickets, logs, aprobaciones y resultados sin incluir secretos o PII;
- medir fallos, tiempos de remediación, accesos revisados y ejercicios.

Criterio de salida: evidencia suficiente de operación durante el período que se
pretenda someter a evaluación.

### 6. Aseguramiento independiente

- realizar auditoría interna y corregir no conformidades;
- efectuar revisión de dirección;
- seleccionar organismo acreditado para ISO y CPA independiente para SOC 2;
- acordar si SOC 2 cubrirá solo seguridad o también disponibilidad, integridad
  de procesamiento, confidencialidad y privacidad según compromisos reales.

Criterio de salida: informe independiente emitido. El repositorio no puede
sustituir esta fase.

## Prioridad inicial

| Prioridad | Acción | Evidencia esperada |
| --- | --- | --- |
| P0 | Aprobar alcance, roles y método de riesgos | Acta/política y registro de riesgos versionado |
| P0 | Inventariar datos y proveedores | Inventario, flujo de datos, ROPA y contratos |
| P0 | Validar cambios técnicos de esta fase | CI verde, imagen no root y headers del despliegue |
| P1 | Definir respuesta a incidentes y continuidad | Planes, RTO/RPO y ejercicios fechados |
| P1 | Gestión de accesos y vulnerabilidades | Revisiones y SLA con evidencia |
| P1 | CSP Report-Only y SAST/SBOM | Reportes por release y decisiones documentadas |
| P2 | Auditoría interna y revisión de dirección | Programa, hallazgos y acciones correctivas |
| P2 | Readiness externo ISO/SOC 2 | Informe de brechas independiente |

## Regla de cierre

Un control pasa a “implementado” únicamente con propietario, evidencia, prueba
o muestra operativa, fecha y referencia a commit/configuración. Un cambio local,
un plan o una declaración sin evidencia no cierran una brecha.
