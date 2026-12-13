# Reportes de sesión y reconciliación de progreso

## Alcance y estado

Versión 0.1.0 · 2026-12-13. Estándar documental de Blends para reportar y
reconciliar el progreso de tareas e hitos y mostrarlo en el portfolio. Su
publicación establece el método. La implementación y la activación del piloto
requieren autorización propia, al igual que fusionar, desplegar, gastar o
cambiar configuraciones. El razonamiento y los casos límite están en el
[diseño aprobado](../docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md).

## Vocabulario

| Término | Qué registra |
|---|---|
| `WorkDeclaration` | La revisión inmutable del trabajo previsto, sus criterios y la evidencia requerida. |
| `SessionReport` | Lo que declara una sesión mediante un claim `active`, `blocked` o `ready_for_review`. |
| `ObservedEvidence` | Un hecho verificable en una fuente independiente del reporte, como un artefacto, una revisión o un check. |
| `Transition` | Un cambio de estado reconciliado para una revisión y con fundamento verificable. |
| `AcceptanceDecision` | La aceptación, el rechazo o la reapertura que decide la autoridad válida. |
| `Conflict` y `ConflictResolution` | La incompatibilidad detectada y, respectivamente, la decisión explícita que la resuelve. |

## Responsabilidades

- Blends define las reglas del método y la presentación derivada.
- Cellar publica los contratos versionados y las instantáneas. Cada instancia
  de Cellar conserva el estado canónico y sus fuentes, declara una única fuente
  editable por dato y comprueba permisos al ejecutar.
- Solera es el primer consumidor privado. Sus datos, identidades y bindings
  se conservan en su instancia.
- La extracción de una capacidad reutilizable a Brix requiere un segundo
  consumidor de la misma operación.

## Emisión de reportes

Una sesión autorizada emite un reporte al llegar a un checkpoint relevante para
la continuidad, al bloquearse, al cerrar voluntariamente o al corregir un
reporte previo. Declara el trabajo y su revisión mediante referencias estables,
enlaza evidencia y registra lo que queda pendiente. Un bloqueo incluye causa y
condición de reanudación. Cellar verifica sesión, actor y alcance en ejecución.
El texto libre se trata como datos descriptivos. El permiso de reportar se
limita al trabajo autorizado.

## Reconciliación

Cada corrida tiene identidad propia e identifica sus entradas y revisiones. Al
reintentar la misma corrida se devuelve el resultado existente. La
reconciliación comprueba referencias y permisos, deduplica reportes y evalúa
dependencias, evidencia contradictoria y autoridad antes de producir una
transición, un conflicto o un resultado sin cambio, con su fundamento. La
evidencia se vincula explícitamente al trabajo.
La operación de Cellar aplica la transición con una comprobación atómica de la
revisión esperada o una garantía equivalente.

Reportes sin relación causal explícita y válida son concurrentes aunque sus
timestamps difieran. Se conservan los claims concurrentes y solo permiten una
transición si cumplen los [criterios de compatibilidad del diseño](../docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md#identidad-idempotencia-y-correcciones)
y las sesiones tenían alcance. La secuencia de una sesión solo ordena esa sesión.

Los reportes, la evidencia, las transiciones y las decisiones se ligan a una
`workRevision`. Una declaración revisada conserva su historial. Si el cambio
es material, los hechos previos siguen ligados a la revisión anterior y la
nueva requiere evidencia propia. Si el cambio es no material, reutilizar los
hechos previos requiere una equivalencia registrada o una decisión explícita
de aplicabilidad. Ante la duda, el cambio se trata como material.

Si un cambio material de `WorkDeclaration` afecta trabajo en `review` o
`accepted`, la autoridad registra la reapertura del ítem para continuar sobre
él o crea otro ítem de trabajo, según corresponda.

## Estados y autoridad

| Estado visible mínimo | Condición de cambio |
|---|---|
| `planned` | Pasa a `active` con toma o checkpoint válido. |
| `active` | Pasa a `blocked` con causa y condición de reanudación, o a `review` con evidencia suficiente. |
| `blocked` | Vuelve a `active` al resolverse la condición o pasa a `review` si el resultado y la evidencia hacen innecesario el bloqueo. |
| `review` | Requiere trabajo identificado, sesión con alcance, revisiones aplicables y evidencia que satisfaga la declaración. |
| `accepted` | La aceptación y la reapertura posterior a la aceptación requieren una `AcceptanceDecision` de autoridad válida. |

Una sesión puede llevar el trabajo automáticamente, como máximo, a `review`.
`completed` es el tipo de reporte de cierre en el que la sesión declara que
cerró su unidad sin pendientes conocidos.
El paso a `review` depende de las precondiciones de la tabla. Cuando falta
alguna, la reconciliación conserva el estado e identifica la precondición
pendiente. Para proponer un hito compuesto para revisión, sus tareas requeridas
deben cumplir la condición declarada.

La autoridad válida es la autoridad humana competente o la compuerta que esta
aprobó previamente para el tipo de trabajo, la revisión y el alcance de la
decisión. Reabrir trabajo aceptado conserva la aceptación histórica y exige
una nueva decisión de la autoridad que aceptó o de su sucesora válida.

## Conflictos y correcciones

Un reintento conserva la identidad de operación y devuelve el resultado
existente si la revisión y el contenido son equivalentes. Reutilizar una
identidad con contenido incompatible abre un conflicto y conserva el estado.
Una corrección material es una nueva operación enlazada al reporte original,
que sigue siendo consultable.

Los claims incompatibles o la evidencia contradictoria abren un conflicto.
Resolverlo exige una `ConflictResolution` del rol autorizado y conserva las
fuentes en disputa. El orden de llegada y la regla «último gana» quedan
excluidos. Si una corrección o evidencia tardía contradice una transición
aplicada, la instantánea marca el estado como disputado y se detienen las
transiciones posteriores. El estado vigente se conserva hasta la resolución
explícita. Si el trabajo estaba `accepted`, reabrirlo exige además su propia
`AcceptanceDecision`.

## Instantánea y presentación

El HTML de Blends se deriva de una `ReconciledSnapshot` de solo lectura
publicada por Cellar. Muestra hora de corte, fuentes y sus revisiones, cobertura
con las fuentes o iniciativas ausentes, advertencias (warnings) y conflictos.
Distingue claims pendientes de evidencia, tareas por estado y bloqueos, e
hitos en revisión y aceptados. Editar el HTML deja intacto el portfolio.
La instancia de Cellar consumidora controla la publicación de la vista y la
mantiene fuera de repositorios públicos.

## Recuperación

- Si falta el cierre de una sesión, se conserva la evidencia independiente. El
  trabajo activo sin señal reciente muestra una advertencia de frescura y
  mantiene su estado hasta contar con fundamento para una transición. El paso
  del tiempo solo indica falta de señal reciente.
- La evidencia que llega antes del reporte se conserva y se vincula al trabajo
  cuando existe una referencia explícita.
- Ante una carrera, se relee el estado y se reconcilia contra sus nuevas
  revisiones. Un reinicio reanuda desde la identidad y el cursor o las
  revisiones de entrada, sin aplicar dos veces una transición. Al agotar los
  reintentos se conservan el punto de reanudación y el diagnóstico.
- Si falta una fuente, la vista conserva el último corte exitoso e identifica
  la cobertura faltante. Una lectura parcial queda visible como incompleta.

## Adopción y retiro

La instancia adopta explícitamente una versión del método y otra del contrato
de Cellar. La activación empieza deshabilitada y la historia previa conserva
su interpretación. Los adaptadores existentes siguen siendo fuentes
independientes hasta que una migración autorizada verifique la correspondencia
y la recuperación. Si el piloto no mejora la frescura ni reduce la
transcripción, se retira el adaptador y se conservan sus eventos como evidencia
fechada. El estado de Cellar debe poder leerse y recuperarse sin ejecutar
Blends o Brix.
