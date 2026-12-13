# Estado de las fuentes del método

Fecha de corte: 2026-12-13. Esta página permite distinguir reglas, diseños,
pilotos, antecedentes e implementaciones. No cambia por sí sola la autoridad de
una decisión ni convierte documentación en un control ejecutable.

## Cómo se leen los estados

| Estado | Significado |
|---|---|
| **Regla acordada** | La conducta fue decidida por la autoridad citada; puede requerir todavía contrato o implementación |
| **Diseño vigente** | Es la fuente de trabajo actual para desarrollar el contrato, pero sus detalles siguen sujetos a revisión y no prueban ejecución |
| **Diseño aprobado** | Habilita la planificación. La implementación y la activación de un piloto requieren autorizaciones propias |
| **Piloto adoptado** | Rige en el consumidor y alcance nombrados; no se generaliza sin revisar los resultados |
| **Control implementado** | Existe una pieza ejecutable en este repositorio; su garantía se limita a lo que se verificó |
| **Heredado para conciliar** | Conserva método y precedentes del precursor, pero contiene supuestos, rutas o maquinaria que no se trasladaron |
| **Antecedente histórico** | Explica procedencia; no se sigue como instrucción operativa actual |

Una página puede combinar estados por sección. En ese caso debe identificar el
límite y no usar la existencia de una parte implementada como prueba de las
demás.

## Recorrido de idea

| Fuente | Estado | Alcance vigente |
|---|---|---|
| [`idea-intake.md`](idea-intake.md) | Regla acordada con detalles de diseño | La propuesta no ingresa hasta el reporte del consejo y la confirmación humana posterior |
| [`idea-intake-operation.md`](idea-intake-operation.md) | Diseño vigente con fixture de aceptación | Contrato documental, reanudación e idempotencia del primer recorrido, ejercitado por un [caso sintético](examples/idea-intake/README.md); todavía sin API ni comandos implementados |
| [`idea-to-project.md`](idea-to-project.md) | Diseño vigente | Exploración, definición, gate y preparación; no autoriza operar el portfolio actual |
| [`architecture-and-finops.md`](architecture-and-finops.md) | Regla acordada con detalles de diseño | Arquitectura y FinOps posteriores al ingreso; estimar no autoriza gasto |
| [`../standards/idea-lifecycle.md`](../standards/idea-lifecycle.md) | Estado mixto declarado por sección | Consolida la regla acordada de preparación y admisión; las etapas posteriores organizan el diseño vigente sin ratificarlo |

La cadena de precedencia para este recorrido es: decisiones de VCX y matriz de
responsabilidades → estándar consolidado → operación y diseños de etapa. Brix
es dueño del contrato de capacidades y Cellar, del de datos; Blends no redefine
sus campos ejecutables.

## Progreso de sesiones

| Fuente | Estado | Alcance vigente |
|---|---|---|
| [Estándar de progreso de sesiones](../standards/session-progress-reconciliation.md) (0.1.0) | Regla acordada | Distingue reportes, evidencia, transiciones y aceptación. Una sesión puede llevar el trabajo automáticamente hasta `review` como máximo |
| [Diseño de reconciliación de progreso](superpowers/specs/2026-12-13-session-progress-reconciliation-design.md) | Diseño aprobado | Documenta el razonamiento y los casos límite del método. La enmienda conserva su semántica y reemplaza su localización ejecutable |
| [Enmienda de localización ejecutable](superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md) | Diseño aprobado | Habilita preparar el charter privado de Solera. Cellar no recibe código. Los gates siguen abiertos y no hay piloto activo ni control ejecutable |

La existencia del estándar no demuestra que una sesión, Cellar o Solera emitan o reconcilien eventos.

## Estándares heredados y controles reales

| Fuente | Estado en este repositorio | Límite comprobado |
|---|---|---|
| [`../standards/backlog-and-sprint-planning.md`](../standards/backlog-and-sprint-planning.md) | Piloto adoptado | Método de Vendimia para Teyst; el propio estándar declara que no crea herramienta ni automatización |
| [`../standards/ci-cd.md`](../standards/ci-cd.md) | Regla mínima con inventario local | Distingue los dos controles versionados de la maquinaria ausente y limita cada afirmación a su evidencia |
| [`../standards/ci-cd-precursor.md`](../standards/ci-cd-precursor.md) | Antecedente histórico | Conserva biblioteca, tren, cola, validadores, mediciones y despliegues del precursor; sus comandos no están activos aquí |
| [`../standards/conventions.md`](../standards/conventions.md) | Heredado para conciliar | Conserva reglas y ejemplos, pero sus rutas `vc/`, tablero y validador de alcance pertenecen al precursor salvo adopción explícita |
| [`../standards/role-matrix.md`](../standards/role-matrix.md) | Heredado para conciliar | Los esquemas y ejemplos sí están presentes; los validadores y bindings del precursor no. La matriz compartida de VCX decide la frontera entre productos |
| [`../standards/security.md`](../standards/security.md) | Heredado para conciliar | Varias compuertas y el validador se describen como propuestos; no se presume cobertura automática |
| [`../standards/secrets.md`](../standards/secrets.md) | Regla con implementación parcial | Hay hook previo al commit y escaneo de historia en push/PR. No hay hook previo al push en este repositorio, por lo que esa parte no es una garantía local |
| [`../standards/secrets-precursor.md`](../standards/secrets-precursor.md) | Antecedente histórico | Conserva el procedimiento de dos hooks, workflow reutilizable, credenciales e instancias del precursor; no describe disponibilidad local |
| [`../standards/skills.md`](../standards/skills.md) | Heredado para conciliar | Define una política; este repositorio no trae el inventario ni el pipeline del precursor |
| [`../standards/work-proportionality.md`](../standards/work-proportionality.md) | Regla de proceso | Rige mediante instrucciones de trabajo; las referencias a validadores del precursor son antecedentes, no controles locales |

Controles ejecutables observados en este corte:

| Control | Fuente ejecutable | Qué permite afirmar |
|---|---|---|
| Secretos antes del commit | [`.githooks/pre-commit`](../.githooks/pre-commit) | Si el hook está configurado y Betterleaks fijado está disponible, bloquea el contenido preparado que detecta; el archivo no demuestra instalación en cada clon |
| Secretos en push y pull request | [`.github/workflows/secrets.yml`](../.github/workflows/secrets.yml) | El workflow escanea el historial del checkout con Betterleaks cuando la plataforma ejecuta esa corrida |

No se observan en este repositorio `ci-node.yml`, `verify`, tren, cola, tablero,
validadores de gobierno, hook previo al push ni automatización del ciclo de
ideas. Nombrarlos en un estándar no permite afirmar que estén activos.

## Regla para evolucionar

Un estándar o una herramienta ejecutable entra con:

1. consumidor y necesidad identificados;
2. decisión o estado de propuesta explícito;
3. contrato y dueño según interoperabilidad;
4. criterio observable de aceptación;
5. evidencia que distinga la regla declarada del control implementado;
6. compatibilidad, recuperación y retiro cuando correspondan.

Portar una pieza solo porque existía en el precursor no satisface estos
criterios. Si una referencia histórica se vuelve necesaria para un consumidor,
se revisa su aplicabilidad y se adopta o reemplaza de forma explícita.
