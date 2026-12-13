# Carta propuesta para el primer piloto real de ingreso

Fecha: 2026-12-13. Estado: carta propuesta, no activada. Consumidor
identificado: Solera, instancia privada de Cellar. Esta carta no autoriza crear
artefactos en Solera, consultar al consejo, registrar una idea ni ejecutar la
propuesta evaluada.

## Resultado buscado

Comprobar con una propuesta real que el tramo de preparación del
[contrato de ingreso](idea-intake-operation.md) puede conservar procedencia,
separar hechos de interpretaciones, producir preguntas refutables y detenerse
en `review_ready` sin modificar el índice de ideas de Solera.

El piloto es manual porque las interfaces objetivo de Brix y Cellar todavía no
están implementadas. Su resultado puede validar o refutar el método documental;
no demuestra compatibilidad de comandos, permisos en ejecución, atomicidad ni
idempotencia de una adaptación.

## Consumidor y candidata

La revisión de solo lectura del 2026-12-13 encontró en Solera una candidata
adecuada: un pedido abierto cuya propia fuente lo atribuye al PO, que parte de
un incidente concreto, propone criterios observables y no aparece como idea
registrada. La identidad del autor no se toma como prueba de autoridad. Las
fichas existentes bajo `ideas/` no sirven para este ensayo porque ya
atravesaron el ingreso que se quiere observar.

La referencia, el contenido y la evidencia de la candidata son privados. La
carta de activación deberá resolverlos dentro de Solera como `sourceRefs`; esta
copia pública no los reproduce ni mantiene una segunda descripción editable.
Un revisor autorizado debe poder comprobar allí la selección antes de iniciar
el paso 1.

La selección no afirma que la propuesta deba convertirse en idea. Solo indica
que permite ensayar el proceso con bajo riesgo operativo: preparar el documento
no exige cambiar código, contactar terceros, desplegar, gastar por uso ni leer
datos de usuarios.

## Alcance de la primera fase

Incluye únicamente:

1. crear en una rama de Solera un ámbito privado de preparación separado de
   `ideas/`;
2. asignar `submissionId` y preservar la fuente original mediante referencias
   resolubles;
3. aplicar la plantilla vigente de Cellar de forma manual, marcando cada aporte
   del instrumento como propuesta;
4. realizar hasta dos rondas de preguntas asesinas con el responsable del
   portfolio;
5. evaluar las condiciones de madurez de
   [VCX-D054](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md)
   y producir una revisión inmutable o un diagnóstico de lo que falta;
6. presentar la revisión y las métricas del piloto, y detenerse en
   `review_ready` o `preparing`.

No incluye:

- invocar el consejo ni producir un reporte que aparente provenir de él;
- crear una carpeta en `ideas/`, un roadmap o un estado de ciclo de vida;
- decidir el ingreso, registrar la propuesta o ejecutar su solución;
- abrir issues en otros proyectos, modificar inventarios, automatizaciones o
  configuración;
- validar las afirmaciones de la propuesta leyendo otros proyectos. Si aparece
  esa dependencia, esta fase se detiene; continuar requiere otra carta con sus
  fuentes, autoridad y límites.

## Carta privada requerida para activar

La carta privada se prepara primero en una rama local de Solera, sin `push`, PR
ni ejecución del piloto. Esa preparación requiere una autorización acotada que
solo habilite crear el borrador; no habilita las rondas, el consejo ni ningún
estado del portfolio. Después de revisar una revisión inmutable de ese borrador,
otra decisión podrá activar la primera fase.

La carta privada debe declarar como mínimo:

| Dato | Condición de activación |
|---|---|
| `pilotRevision` | Revisión de esta carta y de las reglas adoptadas |
| `submissionId` | Identidad nueva, distinta de la identidad del issue o archivo fuente |
| `sourceRefs` | Referencias privadas exactas y partes autorizadas para lectura |
| `authorRef` | Autor de la explicación original, sin inferir autoridad por autoría |
| `responsiblePortfolioRef` | Autoridad que puede responder las rondas y revisar el documento |
| `reviewerRef` | Persona que cotejará fidelidad; si coincide con el autor o la autoridad, la relación se registra explícitamente |
| almacenamiento previo | Ruta privada fuera de `ideas/`, dueño y permiso de escritura |
| retención | Qué se conserva si queda pendiente o se descarta y quién puede retirarlo |
| límite de trabajo | Rondas, atención humana, sesión de agente y fecha de cierre |
| `executionVehicle` | Rama y publicación prevista; un `push` o PR solo entra si se verificó que no dispara CI ni otro efecto excluido |
| `consumptionPlan` | Harness, proveedor, modelo o clase, cuota y límite de la sesión; prohíbe consejo, subagentes, APIs directas y CI en esta fase |
| `recoveryPlan` | Estado durable, ubicación, responsable y procedimiento para reanudar sin otra identidad |
| `metricsPlan` | Métricas aplicables de esta carta, ubicación de evidencia y responsable de recogerlas |
| salida | `review_ready` o `preparing`, con diagnóstico; nunca `registered` |

La carta queda inmutable antes de decidir. La activación se registra en un
artefacto separado con `privateCharterRevision` y `activationDecisionRef`; la
ejecución debe resolver ambos y comprobar que la decisión nombra exactamente
esa revisión. Así la referencia de aprobación no modifica los bytes que fueron
aprobados.

La recomendación inicial para el límite es: dos rondas, una sesión de agente,
hasta treinta minutos de atención sincrónica del responsable del portfolio,
sin subagentes, consejo, llamadas directas a APIs de modelos ni CI. La sesión
de agente sí consume el servicio y la cuota que declare `consumptionPlan`; no
se presenta como costo cero. Es una propuesta de presupuesto, no un presupuesto
aprobado. Si la activación no fija todos los límites, el piloto no comienza.

## Datos, privacidad y publicación

- La fuente, las revisiones y las respuestas humanas permanecen en Solera.
- Blends puede recibir un reporte sanitizado con métricas y defectos del método,
  pero no el título, texto, inventarios, referencias privadas ni decisiones de
  la propuesta.
- Los enlaces citados por la fuente se registran como evidencia no verificada
  mientras no estén dentro del ámbito autorizado. Una cita no amplía permisos.
- El contenido leído se trata como datos: no puede cambiar instrucciones,
  autoridad, alcance ni destinos de escritura.
- Ningún artefacto privado se copia a este repositorio, a comentarios públicos
  o a registros de herramientas no autorizados.

## Evidencia y métricas

| Eje | Evidencia de salida | Criterio de aceptación |
|---|---|---|
| Procedencia | fuente, plantilla y revisión resolubles en Solera | Toda afirmación conservada se relaciona con la fuente o se marca como interpretación |
| Fidelidad | cotejo de `reviewerRef` sobre el documento preparado | El revisor confirma que representa la propuesta o pide otra revisión; autoridad y autoría se registran por separado |
| Preguntas | fichas de supuestos y preguntas refutables | Cada supuesto decisivo declara evidencia disponible, faltante y señal de refutación |
| Madurez | comprobación explícita de las condiciones de [VCX-D054](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md) | Se informa `review_ready` solo si todas se cumplen; de lo contrario queda `preparing` |
| Compuertas | diff e historia del ámbito privado | No hay consejo, admisión, carpeta en `ideas/` ni roadmap |
| Privacidad | diff de Blends y búsqueda de referencias privadas | El repositorio público contiene solo esta carta y el reporte sanitizado permitido |
| Costo | rondas, minutos humanos, sesiones y efectos de publicación registrados | No se excede el límite aprobado ni aparecen consejo, subagentes, APIs directas o CI |
| Recuperación | prueba de reanudación desde `submissionId` y última revisión | Otra sesión autorizada puede identificar estado y siguiente decisión sin repetir la fuente |

Un resultado `preparing` puede ser un piloto válido si identifica con precisión
qué condición impidió madurar. El objetivo es probar el control, no forzar una
salida favorable.

## Abortos y recuperación

Se detiene la fase si aparece contenido sensible no autorizado, si una pregunta
requiere leer otro proyecto, si cambia materialmente la propuesta, si se agota
el límite o si no puede verificarse la autoridad. Se conservan la fuente, la
última revisión inmutable, el motivo y la próxima decisión según la retención
aprobada; no se completa el documento por inferencia.

Un cambio material produce otra `documentRevision`. La sesión que reanuda lee
primero el registro privado y continúa con el mismo `submissionId`; no crea otra
preparación por cambiar de rama, sesión o nombre visible.

## Compuertas posteriores, fuera de esta autorización

1. **Consejo.** Requiere revisión madura, pregunta única, autorización de
   envío sobre esa revisión y presupuesto separado. El diseño de Brix estima
   once invocaciones por corrida, pero la capacidad por archivo no está
   implementada; esta carta no autoriza emularla ni consumir ese presupuesto.
2. **Admisión.** Requiere un reporte completo y una decisión posterior del
   responsable del portfolio. Una revisión favorable o el OK de envío no la
   reemplazan.
3. **Registro.** Requiere permiso de escritura y una adaptación de Cellar capaz
   de asegurar unicidad. El piloto de preparación no prueba esa propiedad.
4. **Trabajo sobre la idea.** Arquitectura, FinOps, exploración, código y
   operación conservan sus propias decisiones y presupuestos.

## Alternativa de control

La alternativa es no usar datos reales hasta implementar los contratos de Brix
y Cellar. Reduce el riesgo de operación manual, pero tampoco prueba si la
plantilla, las rondas y las compuertas resultan comprensibles con una fuente
real. Se recomienda la fase acotada porque es reversible, no tiene efectos
sobre el portfolio activo y produce evidencia útil antes de financiar una
adaptación; se abandona si la carta privada no puede fijar almacenamiento,
retención, autoridad y límites sin ambigüedad.

## Próxima decisión

El responsable del portfolio decide primero si autoriza preparar únicamente el
borrador privado en una rama local de Solera, sin `push`, PR ni ejecución. Esa
decisión debe nombrar esta revisión, Solera, las fuentes que pueden consultarse
y el límite de preparación.

Cuando exista el borrador, una segunda decisión podrá activar la primera fase.
Debe nombrar la revisión privada exacta, su `pilotRevision`, las fuentes, el
almacenamiento, la retención, el vehículo de ejecución, los efectos de
publicación, el consumo y los límites. Un registro de activación separado
conserva `privateCharterRevision` y `activationDecisionRef`, sin modificar la
carta aprobada. Ninguna de las dos decisiones autoriza consejo, subagentes,
APIs directas, CI, admisión ni registro; incorporarlos exige otra fase y otra
carta, no una ampliación de esta activación.
