# Estándar: ciclo de vida de una idea

> Cómo pasa una propuesta desde la preparación hasta una decisión de
> graduación, quién decide cada transición y qué evidencia debe conservarse.
> Versión 2.0.0 — 2026-12-12.

## Estado y precedencia

Este estándar consolida para el ingreso las reglas acordadas en VCX-D017,
VCX-D018, VCX-D029 y VCX-D054, y conserva como diseño explícito el recorrido
posterior que todavía no tiene contrato ejecutable. Reemplaza la versión 1.0.0,
derivada del precursor, en estos puntos:

- preparar una propuesta no la registra en el portfolio;
- el OK para consultar al consejo no aprueba el ingreso;
- Cellar custodia la iniciativa y conduce el proyecto después de graduar;
- graduar no crea una carpeta `vc/<nombre>` ni código por efecto implícito;
- la maquinaria del precursor (`./idea`, tablero, cola y validadores) es
  antecedente histórico, no implementación de este repositorio.

La secuencia anterior al registro se detalla en [ingreso de
ideas](../docs/idea-intake.md) y su operación reanudable en [operación de
ingreso](../docs/idea-intake-operation.md). El [recorrido mínimo de
Blends](../docs/idea-to-project.md) desarrolla las etapas posteriores. Ante una
contradicción con descripciones históricas del precursor, rigen esas fuentes y
las decisiones de VCX que enlazan.

Este documento define método. No implementa comandos, esquema de datos,
almacenamiento o una automatización.

El estado no es uniforme por sección: **Etapa 0** consolida la regla acordada
de preparación y admisión; **Etapas 1 a 5** organizan el diseño vigente de
`idea-to-project.md` sin ratificar sus detalles como regla nueva. Las reglas
transversales se limitan a los principios ya adoptados; su representación
concreta continúa pendiente de los contratos de Cellar y Brix.

## Objetivo

Permitir que el portfolio descarte temprano, explore con alcance acotado y
gradúe únicamente casos decidibles. Cada transición debe distinguir hechos,
hipótesis, recomendaciones y decisiones; conservar la revisión evaluada; y ser
reanudable sin duplicar iniciativas o proyectos.

## Vocabulario

| Concepto | Significado |
|---|---|
| **Propuesta en preparación** | Material previo al ingreso, identificado por `submissionId`; no es una iniciativa activa ni tiene estado del ciclo |
| **Pregunta abierta** | Algo que todavía no se sabe; se conserva como pregunta, no como supuesto presentado como hecho |
| **Pregunta asesina** | Pregunta cuya respuesta puede invalidar la propuesta o cambiar materialmente la inversión recomendada |
| **Presupuesto de exploración** | Timebox, esfuerzo o límite de consumo aprobado para resolver preguntas decisivas |
| **Gate de graduación** | Decisión explícita del responsable del portfolio: graduar, diferir o archivar |
| **Preparación de proyecto** | Contexto de gobierno y referencias requeridas para que Cellar pueda conducir; no incluye código ni despliegue |

## Estados del ciclo

El ciclo comienza después de la admisión. Los estados internos se escriben en
inglés; la interfaz puede presentarlos en castellano.

| Estado | Presentación | Hecho que lo sustenta |
|---|---|---|
| `registered` | Registrada | El responsable del portfolio confirmó el ingreso después del reporte y Cellar lo aplicó |
| `exploring` | En exploración | Existe presupuesto y alcance aprobado para responder las preguntas decisivas |
| `gate-ready` | Lista para gate | La definición y la evidencia permiten pedir una decisión |
| `graduated` | Graduada | La decisión se aplicó y el contexto quedó listo para la conducción en Cellar |
| `deferred` | Diferida | La autoridad decidió esperar y registró un disparador de revisión |
| `archived` | Archivada | La autoridad cerró el trabajo preservando razón, evidencia y condición de posible revisión |

`submissionState` pertenece a la preparación y no se mezcla con esta tabla. El
estado del ciclo de vida tampoco reemplaza el estado de trabajo: una iniciativa
puede estar `registered` y no tener trabajo en curso.

## Etapa 0 — Preparación y admisión

**Todavía no existe una idea registrada.**

Estado de esta sección: regla acordada; el contrato documental que la instancia
continúa propuesto hasta que Brix y Cellar publiquen interfaces ejecutables.

La preparación preserva la explicación original, aplica la plantilla de
Cellar, formula preguntas asesinas y produce un Markdown revisable. Cuando la
propuesta puede debatirse, el humano revisa una revisión concreta y decide si
autoriza una corrida del consejo dentro de los límites informados.

Un reporte completo habilita pedir la decisión de ingreso al responsable del
portfolio. El OK anterior, el reporte favorable, una recomendación o el
silencio no sustituyen esa decisión. Solo después de una confirmación válida
Cellar registra la iniciativa como `registered`, relaciona `submissionId` con
`initiativeId` y conserva una única fuente activa.

La preparación rechazada o pendiente se conserva según su política de
retención, pero no recibe `deferred` o `archived`: esos estados pertenecen a
iniciativas que ya ingresaron.

## Diseño vigente del recorrido posterior

Estado de esta sección y sus etapas: propuesta de proceso para revisión. Las
fronteras de autoridad y la secuencia FinOps posterior al ingreso provienen de
decisiones acordadas, pero los detalles operativos de exploración, definición,
gate y preparación no se consideran implementados ni ratificados por aparecer
en este estándar.

### Etapa 1 — Registro y base de exploración

**Estado resultante: `registered`.**

La iniciativa conserva como mínimo:

- identidad estable y Cellar propietario;
- explicación original y fuentes;
- documento de idea y revisión evaluada;
- reporte completo del consejo y revisión de entrada;
- decisión humana de ingreso;
- autoridad responsable y referencias resolubles.

Después del ingreso se prepara una arquitectura de referencia orientativa y el
documento FinOps. Sirven para decidir cuánto invertir en exploración; no
aprueban construcción, operación o despliegue. La iniciativa continúa
`registered` hasta que exista presupuesto de exploración autorizado.

### Etapa 2 — Exploración

**Estado resultante: `exploring`.**

Se trabaja sobre las preguntas que pueden cambiar la decisión. Cada respuesta
distingue evidencia verificable, inferencia y opinión. Una respuesta sin
evidencia suficiente mantiene abierta la pregunta; no se completa el documento
para que parezca más maduro.

Antes de consumir recursos se registra el alcance autorizado: límite, período,
moneda cuando corresponda, autoridad y qué no cubre. Un ejecutor puede preparar
la solicitud, pero no inventar o ampliar el presupuesto.

Reclasificar una pregunta como decisiva es un cambio explícito. Si altera
materialmente alcance, costo o riesgo, se revisa la autorización antes de
continuar. El presupuesto propio de la exploración funciona como vencimiento;
agotarlo mantiene el trabajo pendiente y exige una decisión, no consumo
adicional por inferencia.

### Etapa 3 — Definición

**Estado resultante: `gate-ready`.**

La autoridad recibe un caso decidible, no un compromiso de construcción. La
definición contiene:

- propuesta de valor y destinatarios;
- alternativas consideradas y motivo de la recomendación;
- vía de validación propuesta, con MVP cuando aporte valor pero sin imponerlo;
- evidencia, incertidumbres y riesgos abiertos;
- capacidad real del portfolio y costos por fase;
- revisión exacta sobre la que se solicita decisión.

En un caso brownfield, la evidencia puede incluir un inventario y una evaluación
del estado existente. En ningún caso la etapa autoriza modificar ese sistema
sin el alcance correspondiente.

### Etapa 4 — Gate de graduación

**Decide el responsable del portfolio.** Blends comprueba criterios y presenta
una recomendación; Brix puede producir análisis; ninguno aprueba.

El gate ordinario exige:

1. preguntas decisivas respondidas con evidencia suficiente para decidir;
2. ausencia de un bloqueo para operar dentro del alcance propuesto;
3. capacidad real del portfolio para asumir la iniciativa;
4. costos, riesgos, autoridad y revisión identificados.

Una desviación deliberada puede aprobarse únicamente si la autoridad registra
qué criterio exceptúa, por qué, sobre qué revisión y con qué riesgo. La
excepción no convierte el criterio en cumplido ni autoriza efectos fuera de su
alcance.

Los veredictos son:

- **Graduar:** autoriza preparar el contexto de proyecto. No autoriza el primer
  plan de construcción, gasto futuro o despliegue.
- **Diferir:** conserva contexto y evidencia con un disparador explícito de
  revisión. «Cuando haya tiempo» no es un disparador verificable.
- **Archivar:** preserva razón, evidencia y condición de posible revisión; no
  borra la iniciativa.
- **Sin respuesta:** mantiene `gate-ready`; el tiempo no aprueba.

Una decisión identifica autoridad, objeto, revisión, alcance y lo que no
autoriza. Un cambio material posterior exige revisar su aplicabilidad antes de
ejecutarla.

### Etapa 5 — Preparación y graduación aplicada

**Estado resultante: `graduated`.**

Blends coordina la preparación y Cellar custodia el resultado. Antes de publicar
la transición deben existir:

- identidad estable, misión, visión y alcance;
- acta de graduación y revisión decidida;
- PO del proyecto asignado y autoridad delimitada;
- perfil de método adoptado y referencias de continuidad;
- historia de la propuesta, exploración y evidencia;
- ubicación canónica del código, si ya existe, sin copiarlo al Cellar;
- pendientes y riesgos abiertos visibles.

La aplicación usa una identidad de operación estable. Reintentar la misma
graduación no crea otro proyecto, contexto o acta. Si la preparación se
interrumpe, se conserva «graduación aprobada, preparación pendiente» y el ciclo
permanece `gate-ready` hasta que el contexto esté verificable. No se informa
éxito parcial como graduación aplicada.

Después de publicar `kind=project` y `lifecycleState=graduated`, Cellar conduce
con el PO asignado bajo el método adoptado. Blends mantiene el método y puede
presentar vistas derivadas; no conserva otro backlog editable del proyecto.

## Reglas transversales

### Una fuente activa y procedencia preservada

El índice de Cellar localiza la iniciativa; no duplica todo su estado. Las
vistas, reportes y tableros derivan de fuentes declaradas. Mover o renombrar un
documento conserva identidad y procedencia; no crea una iniciativa nueva.

### Interrupciones y reintentos

Toda operación con efectos tiene identidad y resultado consultable. Una
interrupción conserva el último estado comprobado, el pendiente y la forma de
reanudar. Los resultados parciales no se presentan como completos y un
reintento no sobrescribe la evidencia anterior.

### Archivar preserva

Archivar conserva fecha, autoridad, razón, evidencia y condición de posible
revisión. Eliminar material se rige por una política de retención separada; no
se usa el archivo para borrar una historia incómoda.

### Estados visibles, pero separados

La representación de Cellar debe permitir consultar el estado del ciclo y el
estado de trabajo como dimensiones diferentes. Este estándar no prescribe
frontmatter, tags de tablero ni un esquema concreto hasta que Cellar publique
su contrato.

### Código y gasto no nacen por transición implícita

La preparación de una propuesta, su admisión y su graduación no crean código,
entornos, compras o despliegues. Cada efecto requiere la etapa, autoridad y
presupuesto aplicables.

## Aceptación

Una adopción de este estándar debe demostrar, con un caso sintético antes de
operar datos reales, que:

- una propuesta no aparece como iniciativa activa antes de la confirmación
  posterior al consejo;
- el OK de envío y la decisión de ingreso son autorizaciones distintas;
- un cambio material invalida la autorización sobre otra revisión;
- un reporte parcial no habilita ingreso;
- reintentar el ingreso no duplica identidades;
- una decisión inválida no modifica Cellar;

Como aceptación propuesta del recorrido posterior, una futura adopción deberá
demostrar además que reintentar la graduación no duplica el proyecto y que, al
graduar, queda una sola fuente activa desde la que Cellar puede continuar sin
cargar toda la conversación previa.

La [operación documental de ingreso](../docs/idea-intake-operation.md) define el
primer caso de aceptación. Las etapas posteriores requieren sus propios
contratos antes de una adaptación ejecutable.
