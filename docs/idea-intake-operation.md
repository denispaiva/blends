# Operación documental de ingreso y registro de una idea

Fecha: 2026-12-12. Estado: contrato documental propuesto para el primer
recorrido Blends–Brix–Cellar. No implementa comandos, almacenamiento ni una
API, y no autoriza operar sobre un portfolio real.

## Resultado observable

Una propuesta aceptada queda registrada una sola vez en el Cellar elegido,
con la explicación original, el documento revisado, el reporte completo del
consejo y la decisión humana que autorizó el ingreso. Antes de completar ese
registro, la preparación sigue fuera del índice de iniciativas activas.

Esta operación instancia la secuencia de [ingreso de ideas](idea-intake.md).
Los contratos públicos de datos pertenecen a Cellar y los de las capacidades
`idea` y `council`, a Brix. Blends define y coordina la secuencia sin conservar
otra fuente editable del portfolio.

## Alcance

Incluye:

- preparar y revisar el documento de la propuesta;
- autorizar y ejecutar una corrida de consejo sobre una revisión concreta;
- entregar un reporte completo o un diagnóstico parcial o fallido;
- confirmar, rechazar o dejar pendiente el ingreso;
- registrar idempotentemente la propuesta aceptada en Cellar;
- reanudar cada interrupción sin repetir decisiones ni crear dos iniciativas.

No incluye arquitectura de referencia, FinOps, exploración, graduación,
creación de repositorios ni planificación del proyecto. Esos efectos requieren
sus etapas y autorizaciones propias.

## Identidades y revisiones

| Dato | Significado | Regla |
|---|---|---|
| `submissionId` | Identidad del proceso previo al ingreso | Nace al preservar la entrada y no cambia por editar el documento, reintentar el consejo o reanudar la operación |
| `documentRevision` | Revisión inmutable del Markdown presentado | Incluye un digest del contenido y la revisión de la plantilla; editar el contenido produce otra revisión |
| `sendAuthorizationRef` | OK humano para consultar al consejo | Identifica `submissionId`, `documentRevision`, pregunta, límite de ejecución y autoridad; vale para una sola operación lógica |
| `councilRunId` | Identidad de la operación lógica del consejo | Se conserva entre reintentos técnicos; cada intento queda relacionado sin reemplazar los anteriores |
| `councilReportRevision` | Reporte inmutable y estado de la corrida | Solo un resultado `complete` puede presentarse como reporte completo; `partial` y `failed` conservan su diagnóstico |
| `admissionDecisionRef` | Decisión posterior a la lectura del reporte | Identifica Cellar, documento y reporte exactos, autoridad, veredicto y alcance |
| `admissionKey` | Unicidad de una propuesta admitida en un Cellar | Identifica el par `cellarId`/`submissionId` y no cambia si la misma confirmación se representa con otra referencia de decisión |
| `registrationOperationId` | Intento lógico de aplicar una admisión en Cellar | Se relaciona con `admissionKey`; reintentarlo o usar otra identidad equivalente devuelve el mismo resultado o un conflicto explícito |
| `initiativeId` | Identidad estable de la iniciativa aceptada | Se asigna o confirma al registrar; el nombre visible o la ubicación no la reemplazan |

Una referencia no se considera resoluble solo porque su texto esté presente:
el ejecutor debe poder obtener el artefacto, comprobar su revisión y verificar
los permisos aplicables en el ámbito donde opera.

## Estados de la preparación

Los siguientes valores describen `submissionState`; no son estados del ciclo
de vida de una iniciativa. Antes de `registered` no existe una idea activa en
el portfolio.

| Estado | Hecho comprobable | Siguiente transición permitida |
|---|---|---|
| `preparing` | La entrada está preservada y el documento aún se completa | Producir una revisión presentable |
| `review_ready` | Existe una revisión accesible con dudas y fuentes declaradas | Corregirla o autorizar su envío |
| `council_authorized` | Existe un OK válido sobre esa revisión y dentro del límite informado | Iniciar o reanudar la corrida autorizada |
| `council_running` | La operación lógica fue iniciada y tiene identidad | Esperar resultado o conservar diagnóstico de interrupción |
| `council_incomplete` | La corrida terminó parcial o fallida | Reintentar la misma operación, autorizar otra o descartar |
| `admission_pending` | El reporte completo fue entregado y todavía no hay decisión de ingreso | Confirmar, rechazar o pedir otra revisión |
| `rejected` | La autoridad rechazó el ingreso sobre revisiones identificadas | Cerrar la preparación según retención o iniciar otra revisión explícita |
| `registration_pending` | Existe una admisión válida, pero todavía no se confirmó su aplicación en Cellar | Aplicar o reanudar el registro |
| `registered` | Cellar confirmó `initiativeId` y las referencias requeridas | Continuar con arquitectura de referencia y FinOps |

No se infiere una transición por silencio, recomendación favorable, tiempo
transcurrido o existencia de un archivo. Cada transición conserva el hecho que
la habilitó.

## Secuencia y responsabilidades

| Paso | Precondiciones | Operación | Resultado |
|---|---|---|---|
| 1 · Preservar | Ámbito de lectura y salida declarado | El ámbito de preparación indicado por el consumidor preserva la entrada bajo `submissionId`; Brix procesa solo las fuentes autorizadas y Cellar puede custodiar el ámbito previo sin admitirlo | Fuente original y diagnóstico de extracción |
| 2 · Preparar | Plantilla y límites identificados | Brix aplica la plantilla, conduce hasta tres rondas de preguntas y produce `documentRevision` | Markdown revisable; la madurez indica que puede debatirse, no que esté validado |
| 3 · Revisar | Documento accesible con fuentes y pendientes | El humano corrige o confirma que la revisión representa la propuesta | OK o solicitud de otra revisión |
| 4 · Autorizar consejo | Pregunta, revisión, consumo y límites informados | La autoridad aplicable emite `sendAuthorizationRef` | Una operación lógica del consejo queda habilitada; el ingreso todavía no |
| 5 · Obtener reporte | Autorización vigente y revisión sin cambio material | Blends coordina la capacidad de Brix con `councilRunId` | Reporte `complete` o diagnóstico `partial`/`failed`, nunca éxito inferido |
| 6 · Decidir ingreso | Reporte completo entregado y Cellar elegido | El responsable del portfolio confirma, rechaza o pide cambios | `admissionDecisionRef` o preparación pendiente; el consejo no decide |
| 7 · Registrar | Decisión válida sobre las revisiones vigentes y permiso de escritura | Cellar aplica `registrationOperationId` bajo la unicidad de `admissionKey` | `initiativeId`, estado de ciclo `registered` y procedencia enlazada una sola vez |

Blends comprueba precondiciones y presenta decisiones; no se autoautoriza.
Brix produce documentos y asesoría; no registra iniciativas. Cellar verifica y
custodia el cambio; guardar una referencia a una decisión no crea la decisión.

## Validez de revisiones y autorizaciones

Un cambio material altera el problema, destinatario, alcance, supuestos
decisivos, pregunta del consejo, evidencia o riesgo. Produce otra
`documentRevision` y deja sin efecto el OK de envío para una corrida nueva. Si
cambia el caso evaluado, la admisión exige un reporte correspondiente a la
nueva revisión.

Una corrección no material, como formato o enlace sin cambio de contenido,
también produce una revisión identificable, pero puede conservar una relación
verificable con la evaluada. La clasificación y su fundamento quedan
registrados; no se infiere por comparar nombres o fechas. Ante duda material,
se trata como cambio material y se pide la decisión que corresponda.

La admisión es válida únicamente si:

- la emitió el responsable del portfolio del Cellar elegido;
- nombra `documentRevision` y `councilReportRevision` resolubles;
- el reporte es `complete` y corresponde al documento nombrado;
- el contenido no cambió materialmente después del consejo;
- identifica alcance y efectos, incluido lo que no autoriza.

## Idempotencia, concurrencia y reanudación

`councilRunId` identifica la consulta autorizada, no cada llamada técnica. Un
timeout o respuesta interrumpida se reanuda consultando primero el estado de
esa identidad. Si hace falta repetir trabajo, el nuevo intento se enlaza a la
misma operación y conserva los resultados anteriores. Nunca se sobrescribe un
reporte parcial para hacerlo parecer completo.

`admissionKey` se deriva del Cellar destinatario y de `submissionId`, no del
nombre o la ubicación de la propuesta ni de la forma de citar la decisión.
Cellar debe aplicar una restricción de unicidad o una operación atómica
equivalente para que un par `(cellarId, submissionId)` se relacione con un solo
`initiativeId`:

- mismo `admissionKey`, revisiones y contenido equivalentes: devuelve el
  `initiativeId` ya creado, aunque cambien `admissionDecisionRef` o
  `registrationOperationId`;
- mismo `admissionKey` con Cellar, revisiones o contenido incompatibles:
  devuelve conflicto sin modificar el registro existente;
- otra identidad que intenta aplicar concurrentemente la misma admisión:
  devuelve el resultado ya asociado o un conflicto verificable, nunca crea
  otra iniciativa.

Si el almacenamiento elegido no puede ofrecer esa propiedad, la adaptación
ejecutable no está lista. Comprobar después que «parecen iguales» no evita una
carrera entre dos escritores.

| Interrupción | Estado conservado | Reanudación |
|---|---|---|
| Antes del OK de envío | Última revisión y pendientes | Retomar la revisión; no existe llamada autorizada |
| Después del OK y antes de invocar | `council_authorized` | Usar la misma autorización si revisión, alcance y presupuesto siguen vigentes |
| Durante el consejo | `councilRunId` y diagnóstico conocido | Consultar el estado y reanudar la misma operación antes de iniciar otra |
| Con resultado parcial o fallido | Intentos y artefactos parciales | Informar límites; reintentar o pedir otra autorización según cambie el alcance |
| Después del reporte y antes de decidir | Reporte entregado y revisiones | Volver a presentar la decisión pendiente; no registrar por silencio |
| Después de admitir y antes de confirmar registro | Decisión y `registrationOperationId` | Reaplicar idempotentemente hasta obtener resultado verificable |
| Después del registro | `initiativeId` y procedencia | Devolver el resultado existente; no repetir la creación |

No hay reintentos ilimitados. La adaptación ejecutable deberá declarar límite,
espera y diagnóstico por capacidad. Agotar intentos conserva el estado
reanudable y eleva la decisión; no habilita saltar la compuerta.

## Caso sintético de aceptación

1. Se preserva una propuesta como `submissionId=SUB-001` y se produce la
   revisión `DOC-001`, digest `A`.
2. El humano pide un cambio material. `DOC-001` se conserva y nace `DOC-002`,
   digest `B`; ningún OK sobre `DOC-001` autoriza usar `DOC-002`.
3. La autoridad aprueba una consulta sobre `DOC-002`. Se crea
   `councilRunId=COUNCIL-001`.
4. El primer intento queda parcial. La preparación pasa a
   `council_incomplete`; no se solicita ingreso.
5. La reanudación conserva `COUNCIL-001` y entrega `REPORT-002` como
   `complete`, enlazado a `DOC-002`. El resultado parcial anterior permanece
   en la historia.
6. El responsable del portfolio admite el par `DOC-002`/`REPORT-002` en
   `CELLAR-001`; queda fijada `admissionKey=CELLAR-001/SUB-001`. La decisión no
   autoriza construcción, despliegue ni gasto de otra fase.
7. La primera aplicación se interrumpe después de escribir. Al reintentar el
   mismo `registrationOperationId`, Cellar devuelve `initiativeId=IDEA-001`.
   El índice contiene una iniciativa, no dos.

## Contraejemplos obligatorios

La operación no cumple el contrato si alguno de estos casos atraviesa sus
controles:

- un OK sobre `DOC-001` permite consultar o admitir `DOC-002` después de un
  cambio material;
- un reporte `partial` se presenta como completo o habilita ingreso automático;
- una recomendación favorable del consejo se interpreta como confirmación;
- una persona sin autoridad sobre el Cellar elegido puede admitir;
- una decisión sobre otro Cellar o sobre revisiones no resolubles modifica el
  portfolio;
- repetir o ejecutar concurrentemente el registro crea dos `initiativeId`;
- dos referencias de decisión que representan la misma confirmación crean dos
  admisiones para el mismo par `(cellarId, submissionId)`;
- la misma identidad de operación acepta contenido diferente en silencio;
- reanudar borra el intento anterior o pierde su relación con las fuentes.

## Criterios de salida para una adaptación ejecutable

Antes de implementar o declarar compatible una adaptación deben existir:

1. contratos públicos versionados de Brix y Cellar para las operaciones que
   realmente ofrecen;
2. reglas de compatibilidad y migración para el `brix idea` actual y su destino
   acordado `brix spec`;
3. almacenamiento declarado para la preparación y política de retención;
4. verificación de permisos en ejecución, no solo campos que dicen quién
   aprobó;
5. pruebas de contrato del caso sintético y de todos los contraejemplos;
6. un consumidor identificado y autorización separada para operar sobre sus
   datos.

Hasta entonces, este documento permite revisar el método y ensayarlo con
artefactos sintéticos; no demuestra una implementación.

## Fixture de aceptación

El [ensayo sintético](examples/idea-intake/README.md) instancia este contrato
con dos revisiones, un consejo parcial y reanudado, decisión posterior,
registro esperado y diez contraejemplos. Sus artefactos y hashes permiten
revisar integridad y trazabilidad sin llamadas externas ni datos reales. Es una
prueba documental del contrato, no evidencia de una implementación de Brix o
Cellar.
