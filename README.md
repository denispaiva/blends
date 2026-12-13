# Blends

Proyecto de primer nivel de VCX, par de Cellar. Primera curación documental: 2026-10-30, bajo el acuerdo VCX-D020 del [registro](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md).

## Misión

Definir el método con el que personas, equipos y agentes convierten ideas en resultados verificables, y coordinar las actividades e hitos de cada idea hasta su graduación, mediante una experiencia integrada de planificación, coordinación y gobierno.

## Visión

Que distintos equipos puedan adoptar un proceso explícito y configurable para sus portfolios, con decisiones trazables y continuidad entre sesiones, sin depender de los nombres o la disposición del portfolio original.

## Destinatarios y alcance

Se dirige a responsables de portfolios, equipos de proyecto y agentes autorizados. Es dueño del método: etapas, compuertas, criterios de evidencia, roles y plantillas de proceso. Coordina ingreso, exploración, definición, gate y preparación del contexto de proyecto, y la presentación del portfolio. No conduce proyectos: Cellar los conduce bajo ese método, según la [frontera](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md#1-método-y-conducción) derivada de VCX-D029.

**Entradas previstas:** configuración de un Cellar, políticas y versiones adoptadas, estado de las iniciativas, solicitudes de trabajo y permisos de sus participantes.

**Resultados previstos:** operaciones coordinadas, seguimiento y vistas del portfolio, comprobaciones de proceso y solicitudes de decisiones con evidencia.

Blends consume las interfaces públicas de Cellar para estado y de Brix para capacidades. No almacena otra copia editable del portfolio dentro de su implementación ni decide por sí mismo presupuestos o excepciones reservadas a una autoridad humana.

## Estado y contexto

El [recorrido de idea a proyecto](docs/idea-to-project.md) precisa el proceso del [primer corte conjunto con Cellar](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/specs/2026-10-30-cellar-blends-first-journey-design.md). Se documenta como propuesta, sin convertirlo en un flujo implementado.

La [entrada de propuestas](docs/idea-intake.md) incorpora la preparación en Brix, preguntas asesinas, revisión humana, consejo por archivo y reporte. Solo la confirmación humana posterior al reporte habilita registrar la idea.

Después del ingreso, la [etapa de arquitectura de referencia y FinOps](docs/architecture-and-finops.md) prepara el modelo y los escenarios para decidir el presupuesto de exploración, sin autorizar por ello construcción u operación.

Desde el 2026-11-10 este repositorio trae también los **estándares del método**, curados desde el precursor (ver [Origen](#origen)). La maquinaria con la que el precursor aplicaba el método (validadores, `verify`, tren, cola y tablero) no viajó: no tenía consumidores fuera de él, y queda en el precursor archivado (VCX-D063).

El [estado de las fuentes del método](docs/method-status.md) distingue reglas acordadas, diseños, pilotos, controles implementados y antecedentes que todavía requieren conciliación. La presencia de una operación en un estándar heredado no demuestra que exista en este repositorio.

Para trabajar: leer este documento y [AGENTS.md](AGENTS.md). Consultar después la [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md), [interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md) o [decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md), según la tarea. La [procedencia histórica](https://github.com/denispaiva/vcx/blob/main/docs/sources.md) es referencia, no un requisito de instalación.

## Estándares del método

| Estándar | De qué trata |
|---|---|
| [backlog-and-sprint-planning](standards/backlog-and-sprint-planning.md) | Vendimia, antes Orquestador del backlog: cómo el Sprint Planner ordena el sprint según la disponibilidad diaria del PO y la demanda de CI (piloto) |
| [ci-cd](standards/ci-cd.md) | Cómo se verifica, se integra y se despliega el trabajo |
| [conventions](standards/conventions.md) | Nombres, escritura, commits, ramas y entornos |
| [idea-lifecycle](standards/idea-lifecycle.md) | Ciclo consolidado desde la preparación previa al registro hasta la graduación y el traspaso a Cellar |
| [role-matrix](standards/role-matrix.md) | Roles, planificación proporcional y gobierno, con su [esquema](standards/role-matrix.schema.json) y el del [plan de trabajo](standards/work-plan.schema.json), más ejemplos |
| [security](standards/security.md) y [secrets](standards/secrets.md) | Protección de datos, superficies y secretos |
| [session-progress-reconciliation](standards/session-progress-reconciliation.md) | Reportes de sesión, reconciliación de progreso, techo de autoridad y vistas derivadas del portfolio |
| [skills](standards/skills.md) | Cómo entra una skill a la biblioteca |
| [work-proportionality](standards/work-proportionality.md) | Cuánto rigor corresponde a cada cambio |

Los estándares nombran proyectos y casos del portfolio donde nacieron, como ejemplos. Los inventarios, importes y datos de infraestructura de esa instancia quedaron fuera.

## Fuentes de trabajo y dependencias

| Tema | Fuente canónica y situación |
|---|---|
| Preparación y admisión | [Ingreso de ideas](docs/idea-intake.md) y [operación documental](docs/idea-intake-operation.md): documento, OK de envío, consejo, reporte, confirmación, idempotencia y reanudación; diseño sin comandos nuevos implementados |
| Exploración y graduación | [Recorrido mínimo](docs/idea-to-project.md), propuesto; conserva decisiones humanas y preparación reanudable |
| Arquitectura y presupuesto | [Etapa FinOps](docs/architecture-and-finops.md), diseño requerido; estimar no autoriza gasto |
| Progreso de sesiones | Blends mantiene el [estándar `0.1.0`](standards/session-progress-reconciliation.md). Cellar aporta la semántica independiente del almacenamiento y los gates aplicables, sin código ejecutable nuevo para este piloto. Solera prepara en privado el primer adaptador solo tras la aprobación explícita de su carta, según la [enmienda aprobada](docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md) |
| Información que consume | [Cellar](https://github.com/denispaiva/cellar/blob/main/README.md) y su modelo; contratos todavía propuestos |
| Instrumentos que invoca | [Brix](https://github.com/denispaiva/brix/blob/main/README.md); interfaces objetivo y compatibilidad pendientes de implementación |
| Autoridad e interfaces compartidas | [Decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md), [interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md) y [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md) |
| Trabajo documental de esta etapa | [Plan de curación](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/plans/2026-10-30-blends-cellar-curation.md) y [reporte de ejecución](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/reports/2026-10-30-blends-cellar-curation.md) |

El seguimiento operativo del precursor estaba en `vc/framework/.roadmap.json` y en su rama `queue`; esas piezas no están presentes ni activas en este repositorio. Son localizaciones históricas, no dependencias de instalación ni garantías actuales. La [correspondencia fechada](https://github.com/denispaiva/vcx/blob/main/docs/architecture/current-system-mapping.md) identifica sus fuentes y límites; no es un monitor actualizado ni autoriza su traslado. La [procedencia](https://github.com/denispaiva/vcx/blob/main/docs/sources.md) conserva las rutas históricas.

Cellar custodia la información y conduce los proyectos graduados; Brix aporta instrumentos; Blends define el método y coordina el tramo de idea. Las decisiones de ingreso, presupuesto, excepciones y graduación corresponden al responsable del portfolio; las del proyecto, a su PO. La curación no asigna roles nuevos ni convierte el Kernel existente en un producto distinto.

## Entregable actual y siguiente validación

La [operación documental de ingreso y registro](docs/idea-intake-operation.md) precisa entradas, salidas, revisiones, permisos, confirmaciones humanas, identidad de operación y recuperación ante interrupciones. Su caso sintético distingue el OK para enviar al consejo de la confirmación posterior para ingresar y exige que un reintento no registre dos iniciativas.

El [ensayo sintético](docs/examples/idea-intake/README.md) permite revisar el contrato mediante artefactos con integridad comprobable, una interrupción reanudada y diez contraejemplos, sin llamadas externas ni datos reales. La siguiente decisión material es elegir si corresponde un piloto sobre un Cellar real; eso requiere identificar el consumidor y autorizar por separado datos, presupuesto y efectos. Antes de una adaptación ejecutable también habrá que resolver la compatibilidad de Brix y publicar los contratos de Brix y Cellar; este repositorio no implementa `/idea`, `/council` o una API por documentar la operación.

La [carta propuesta para el primer piloto real](docs/idea-intake-solera-pilot.md) identifica a Solera como consumidor y acota la primera fase a preparación manual hasta `review_ready`, sin consejo, ingreso ni registro. Los datos y la carta concreta de la candidata permanecen en la instancia privada; activar esa fase requiere otra decisión sobre revisión, fuentes, almacenamiento, retención y límites.

## Origen

Este repositorio nació el 2026-11-10 con **historia nueva** (VCX-D032, opción B'). El historial de los estándares en el precursor contenía identificadores de infraestructura e importes de una instancia privada, y filtrarlo por ruta los habría publicado. La procedencia es `denispaiva/blends-precursor` (privado y archivado) en `51fbd2a1`, para `standards/`, y `denispaiva/vcx` en `blends/`, para el resto. Los enlaces a archivos que no viajaron quedaron como texto con su ruta de origen.


## Licencia

MIT. Ver [LICENSE](LICENSE).
