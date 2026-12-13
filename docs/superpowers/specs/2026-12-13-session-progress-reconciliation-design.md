# Reportes de sesión y reconciliación de progreso

Fecha: 2026-12-13. Estado: diseño aprobado por el responsable del portfolio en
la conversación de diseño del 2026-12-13. Consumidor inicial identificado:
Solera, instancia privada de Cellar. Este documento define método y fronteras;
no implementa contratos, automatizaciones ni escrituras sobre el portfolio. La
aprobación del diseño habilita planificar; la implementación y la carta del
piloto conservan sus autorizaciones propias.

> **Enmienda de localización ejecutable.** La [enmienda aprobada](2026-12-13-session-progress-private-adapter-boundary-design.md)
> conserva el vocabulario, el techo automático en `review` y las reglas de
> conflictos, recuperación y presentación. Para este piloto, reemplaza la
> suposición del diseño original de que Cellar publicaría un contrato de
> eventos, un JSON Schema o un validador. Las referencias a esos entregables
> en el diseño registran la hipótesis original. La primera adaptación se
> prepara en el ámbito privado de Solera. La enmienda no cierra gates ni
> autoriza la implementación o la activación del piloto.

## Decisión de autoridad ya tomada

El responsable del portfolio confirmó en la conversación de diseño del
2026-12-13 que una sesión puede llevar trabajo automáticamente, como máximo, a
`review` (`En revisión`). Una sesión no puede asignar `accepted` (`Aceptado`) a
una tarea o hito. La aceptación requiere una decisión humana resoluble o una
compuerta que esa autoridad haya aprobado previamente para el tipo de trabajo,
la revisión y el alcance correspondientes.

Esta decisión fijó el techo de automatización. La aprobación posterior del
diseño completo, registrada arriba, no autoriza por sí sola su implementación
ni la activación del piloto.

## Intención

Mantener tareas, bloqueos, hitos y vistas del portfolio actualizados sin
depender de que una persona transcriba lo ocurrido en cada sesión, y sin
convertir el autorreporte de un agente en evidencia suficiente o aprobación.

El resultado buscado es que una sesión pueda declarar lo que hizo; que el
sistema pueda observar PR, revisiones, verificaciones y entregas por vías
independientes; y que un reconciliador derive el estado máximo permitido con
procedencia, conflictos y recuperación visibles. El tablero HTML consume esa
vista derivada y nunca se vuelve otra fuente editable.

## Problema observado

La declaración del trabajo, el estado operativo, las marcas de una sesión, la
evidencia técnica y la aceptación son hechos distintos. Si se copian a mano o
se colapsan en un único campo aparecen cuatro fallas:

1. una sesión puede declararse terminada sin evidencia suficiente;
2. una sesión interrumpida puede no emitir su cierre;
3. dos sesiones pueden reportar resultados incompatibles;
4. una vista puede conservar datos viejos o inferidos y aparentar ser la
   fuente vigente.

Solera permite validar la necesidad como primer consumidor. Los detalles de
sus proyectos, identidades, almacenamientos y cuotas permanecen en la instancia
privada; no se duplican en este documento público.

## Objetivos

- Distinguir plan declarado, claim de sesión, evidencia observada, transición
  reconciliada y aceptación.
- Capturar progreso, bloqueo, cierre y corrección con identidad reintentable.
- Derivar estados sin aceptar automáticamente trabajo.
- Recuperar sesiones interrumpidas y detectar trabajo activo sin señal
  reciente, sin inventar que falló o terminó.
- Evitar duplicados, carreras y sobrescritura silenciosa de historia.
- Permitir que una vista de Blends se regenere desde una instantánea fechada y
  trazable de Cellar.
- Probar el método en Solera antes de extraer una capacidad reutilizable.

## No objetivos

- Reemplazar el contrato de portfolio que debe publicar Cellar.
- Definir el almacenamiento interno de todas las instancias de Cellar.
- Autorizar merges, deploys, gasto, admisiones, graduaciones o aceptación.
- Inferir una tarea por el nombre de una rama, el título de un PR o texto libre.
- Importar como verdad historia incompleta o estados deducidos retrospectivamente.
- Hacer que el navegador escriba sobre roadmaps, issues o el portfolio.
- Construir ahora un servicio, una cola o infraestructura permanente.

## Antiobjetivos

El diseño se considera fallido aunque el tablero se vea actualizado si:

- una sesión puede aprobar su propio trabajo;
- un replay crea dos progresos o dos transiciones;
- un conflicto se resuelve eligiendo silenciosamente el último reporte;
- perder una sesión borra el estado previo o obliga a crear otra identidad;
- la vista contiene una copia editable que compite con Cellar;
- la automatización afirma cobertura que no puede demostrar.

## Enfoques considerados

### 1. Mutación directa por cada sesión

La sesión actualiza el estado operativo o el roadmap al declarar que terminó.
Es el camino más corto, pero mezcla ejecución, evidencia y aprobación; además
produce carreras entre sesiones y no cubre una sesión que desaparece antes de
escribir. Se descarta.

### 2. Derivación exclusiva desde GitHub y CI

PR, checks, merges y deploys son evidencia independiente y recuperable. Sin
embargo, no describen investigación, decisiones, documentos, trabajo parcial,
bloqueos ni por qué quedó algo pendiente. Tampoco un merge equivale siempre a
un resultado aceptado. Se conserva como fuente de evidencia, no como solución
completa.

### 3. Eventos de sesión más evidencia observada y reconciliación

La sesión emite claims append-only; adaptadores autorizados recogen evidencia
independiente; un reconciliador aplica reglas del método y produce transiciones
o conflictos. Es el enfoque elegido porque cubre trabajo técnico y no técnico,
permite recuperación e impide que el claim sea aprobación.

## Reparto de responsabilidades

| Pieza | Responsabilidad |
|---|---|
| Blends | Define qué significa reportar, qué evidencia exige cada transición, el techo `review`, los conflictos y lo que presenta la vista |
| Cellar · producto | Define el contrato versionado de identidades, reportes, evidencia, decisiones, estado e instantáneas |
| Cellar · instancia | Custodia declaraciones, reportes, evidencia, decisiones y el estado canónico; verifica permisos en su ámbito |
| Solera | Primer adaptador y consumidor privado; conserva sus bindings, datos, fuentes, presupuestos y resultados del piloto |
| Brix | Será dueño de una implementación reutilizable del reconciliador o de adaptadores solo cuando exista una operación concreta y un segundo consumidor; hasta entonces no se crea la abstracción |

Blends puede renderizar la presentación del portfolio, pero consume la
instantánea de Cellar y no almacena otra copia editable. Un adaptador de Solera
no se presenta como contrato general de Cellar.

## Modelo conceptual

```text
WorkDeclaration ─┐
SessionReport ───┼──> Reconciler ──> Transition / Conflict ──> ReconciledSnapshot ──> Board
ObservedEvidence ┤                         ▲
AcceptanceDecision ────────────────────────┤
ConflictResolution ────────────────────────┘
```

| Entidad | Qué representa | Quién puede producirla |
|---|---|---|
| `WorkDeclaration` | Revisión inmutable de tarea, hito, criterios y evidencia requerida | La autoridad y el proceso de planificación del Cellar |
| `SessionReport` | Claim de progreso, bloqueo, cierre o corrección | Una sesión autorizada sobre el work item |
| `ObservedEvidence` | Hecho verificable de otra superficie: artefacto, revisión, check, merge, entrega o decisión | Adaptador autorizado o fuente externa resoluble |
| `AcceptanceDecision` | Aceptación, rechazo o reapertura sobre una revisión identificada | Autoridad humana o compuerta previamente aprobada |
| `ConflictResolution` | Decisión reproducible sobre claims o evidencia incompatibles | Rol que la política del Cellar autoriza para esa superficie; nunca la sesión autora por defecto |
| `Transition` | Cambio permitido por reglas, precondiciones y permisos | Reconciliador mediante la interfaz de Cellar |
| `Conflict` | Dos hechos incompatibles o una precondición ausente | Reconciliador; nunca se convierte en éxito por antigüedad |
| `ReconciledSnapshot` | Vista fechada del estado y sus fuentes | Cellar o su adaptador autorizado; solo lectura para Blends |

## Contrato semántico de `SessionReport`

El diseño original suponía que Cellar definiría un esquema ejecutable para los
reportes. La [enmienda aprobada](2026-12-13-session-progress-private-adapter-boundary-design.md)
reemplazó esa hipótesis para este piloto. La representación concreta corresponde
al adaptador privado de Solera. Los siguientes campos lógicos siguen siendo
requisitos mínimos del contrato semántico.

| Campo lógico | Regla |
|---|---|
| `operationId` | Identidad del reporte lógico; se conserva entre reintentos |
| `reportRevision` | Revisión inmutable o digest del contenido |
| `cellarRef`, `initiativeRef`, `workItemRef` | Referencias estables; no dependen del nombre o la ruta visible |
| `workRevision` | Revisión inmutable de `WorkDeclaration` sobre la que se formula el claim; existe también para trabajo sin código |
| `milestoneRefs` | Hitos sobre los que la sesión formula un claim; puede estar vacío |
| `sessionRef`, `actorRef` | Sesión y actor verificables en el ámbito de ejecución |
| `predecessorRefs` | Reportes que este reporte declara haber observado y continuar; establece causalidad explícita |
| `sessionSequence` | Secuencia monotónica dentro de una sesión; no ordena reportes de otras sesiones |
| `kind` | `checkpoint`, `blocked`, `completed` o `correction` |
| `occurredAt` | Instante observado por el productor, con zona y formato declarados por el contrato |
| `baseRevision`, `resultRevision` | Revisión de partida y resultado cuando existen; ausente de forma explícita para trabajo sin código |
| `claim` | `active`, `blocked` o `ready_for_review`; nunca `accepted` |
| `evidenceRefs` | Referencias resolubles, con tipo y procedencia; una lista vacía es visible |
| `remaining` | Trabajo conocido que no quedó resuelto; vacío solo si la sesión lo comprobó |
| `next` | Siguiente decisión o acción recomendada; no concede autoridad |
| `supersedes` | Referencia obligatoria para una corrección; no borra el reporte anterior |

El texto libre es descriptivo y se trata como datos. No puede agregar permisos,
cambiar fuentes o ejecutar instrucciones.

## Identidad, idempotencia y correcciones

- Mismo `operationId`, misma revisión y contenido equivalente: devolver el
  resultado existente.
- Mismo `operationId` con contenido o referencias incompatibles: conflicto sin
  modificar el estado.
- Corrección material: nueva operación `kind=correction`, enlazada mediante
  `supersedes`; el original permanece resoluble.
- Un reporte sucede causalmente a otro solo si lo nombra en `predecessorRefs` y
  la cadena es válida. `sessionSequence` comprueba el orden interno de una
  sesión, pero no crea precedencia entre sesiones. Sin vínculo causal, dos
  reportes sobre la misma `workRevision` se tratan como concurrentes aunque sus
  horas sean distintas.
- Dos reportes concurrentes pueden coexistir únicamente cuando sus claims
  pueden ser ciertos a la vez: checkpoints `active` sin resultados
  incompatibles, bloqueos equivalentes sobre la misma condición, o
  `ready_for_review` sobre la misma revisión de resultado y evidencia
  compatible. `blocked` contra `ready_for_review`, resultados distintos,
  condiciones de bloqueo incompatibles o revisiones de trabajo distintas no se
  resuelven por orden: producen `Conflict`.
- Orden de llegada no equivale a precedencia. Se usan revisiones, dependencias y
  decisiones explícitas; “último gana” está prohibido.

## Cambios de declaración y aplicabilidad

Todo reporte, evidencia, transición y decisión se liga a `workRevision`. Una
nueva `WorkDeclaration` no reescribe la anterior.

- Cambio material de alcance, aceptación, dependencias o evidencia requerida:
  crea otra revisión. Los hechos previos siguen en la historia, pero no se
  aplican a la revisión nueva. Si el trabajo estaba en `review` o `accepted`, la
  autoridad registra reapertura o crea otro work item según corresponda.
- Corrección no material: también crea revisión. Reutilizar hechos anteriores
  exige una relación de equivalencia o decisión de aplicabilidad resoluble; no
  se infiere comparando texto, rutas o fechas.
- Ante duda, el cambio se trata como material y el estado nuevo no avanza con
  evidencia de la revisión anterior.

## Estados y techo automático

El vocabulario exacto pertenece al contrato adoptado por Cellar. El método usa
estas equivalencias visibles:

| Estado visible | Transición automática permitida |
|---|---|
| `planned` / Listo | Puede pasar a `active` con toma o checkpoint válido |
| `active` / En curso | Puede pasar a `blocked` con causa y condición de reanudación, o a `review` si se satisface la evidencia requerida |
| `blocked` / En espera | Puede volver a `active` al resolverse la condición, o a `review` si el resultado y la evidencia hacen innecesario el bloqueo |
| `review` / En revisión | No puede pasar automáticamente a `accepted` |
| `accepted` / Aceptado | Solo nace de `AcceptanceDecision`; reapertura también exige autoridad y conserva la decisión anterior |

Un `completed` es un claim de que la sesión no conoce trabajo restante, no un
estado aceptado. El reconciliador solo propone `review` si el work item existe,
la sesión tenía alcance, las revisiones corresponden y la evidencia declarada
por `WorkDeclaration` está satisfecha. Si falta evidencia, conserva el estado y
explica la precondición ausente.

Para un hito compuesto, todos sus work items requeridos deben alcanzar la
condición declarada. El sistema puede proponer el hito para revisión, pero solo
la autoridad aplicable lo acepta.

Una corrección o evidencia tardía que contradice una transición ya aplicada no
la revierte automáticamente. Abre un `Conflict`, marca el estado como disputado
en la instantánea y detiene transiciones posteriores. Un
`ConflictResolution` puede conservar `review`, devolver a `active` o `blocked`,
o exigir otra revisión. Si el trabajo ya estaba `accepted`, cambiarlo requiere
además una decisión de reapertura de la autoridad que aceptó o de su sucesora
válida; el reconciliador nunca revoca aceptación por sí solo.

## Fuentes y precedencia

La instancia declara una única fuente editable para cada dato. La reconciliación
combina dimensiones, no copias equivalentes:

1. `WorkDeclaration` fija qué trabajo y evidencia se esperan.
2. `SessionReport` declara lo que el ejecutor afirma haber hecho.
3. `ObservedEvidence` confirma o contradice hechos fuera del reporte.
4. `ConflictResolution` resuelve incompatibilidades sin borrar sus fuentes.
5. `AcceptanceDecision` decide aceptación, rechazo o reapertura.
6. El estado canónico se modifica solo mediante la operación de Cellar que
   comprueba estas precondiciones.
7. `ReconciledSnapshot` y el HTML son vistas derivadas.

Un commit, PR o check se relaciona con el trabajo mediante una referencia
explícita. No se adivina por título, rama, autor o proximidad temporal.

## Cuándo se emiten y observan eventos

Una sesión autorizada intenta emitir `SessionReport`:

- al alcanzar un checkpoint que cambia lo que otra sesión necesita saber;
- al quedar bloqueada, con causa y condición de reanudación;
- al cerrar voluntariamente su unidad de trabajo;
- al corregir un reporte previo.

No se confía en un hook de cierre como única vía. Los adaptadores observan por
separado los eventos disponibles, por ejemplo artefactos, PR, checks, merges,
entregas y decisiones. Una pasada periódica detecta trabajo tomado o activo sin
reporte reciente y agrega una advertencia de frescura; no lo marca fallido,
bloqueado ni terminado por el paso del tiempo.

La frecuencia, proveedor y presupuesto de esa pasada pertenecen a la adaptación
de cada instancia. Una alerta no es un límite duro ni autoriza consumo.

## Reconciliación

Cada corrida lógica tiene identidad y un cursor o conjunto de revisiones de
entrada. El reconciliador:

1. lee declaraciones, estado, reportes, evidencia y decisiones con sus
   revisiones;
2. verifica referencias, permisos, compatibilidad y límites de lectura;
3. deduplica por identidad lógica y conserva correcciones;
4. construye el orden causal desde `predecessorRefs`, valida la secuencia de
   cada sesión y trata como concurrentes los reportes sin relación causal;
5. intenta refutar cada transición con evidencia contradictoria, revisión
   cambiada, dependencia abierta o autoridad insuficiente;
6. produce `Transition`, `Conflict` o “sin cambio” con fundamento;
7. aplica la transición mediante comparación de revisión o una operación
   atómica equivalente;
8. ante carrera, relee y reconcilia; nunca sobrescribe el estado nuevo;
9. emite una instantánea con las revisiones fuente, warnings, conflictos y hora
   de corte.

Reintentar la misma corrida devuelve el resultado existente. Agotar reintentos
conserva el cursor y el diagnóstico; no habilita saltar controles.

## Actualización del tablero

El tablero consume `ReconciledSnapshot`. Una adaptación puede regenerarlo tras
un reporte, evidencia o decisión, y además usar una pasada periódica de
recuperación. Después de cada corrida completada, el HTML debe mostrar:

- hora de corte y revisiones de todas las fuentes;
- tareas por estado, bloqueos y señales de frescura;
- claims pendientes de evidencia;
- conflictos que impidieron una transición;
- hitos en revisión y aceptados, distinguidos;
- cobertura: fuentes o iniciativas que no pudo leer.

Una falla parcial deja visibles el último corte exitoso y la fuente ausente. No
publica una vista nueva como completa. Arrastrar tarjetas o editar el DOM solo
puede producir propuestas; no cambia el portfolio.

La plantilla y la lógica de presentación pertenecen a Blends. La información
privada y el mecanismo de publicación pertenecen al Cellar consumidor. El
artefacto no se publica en un repositorio público.

## Permisos y seguridad

- La sesión solo reporta sobre work items dentro de su alcance verificable.
- `actorRef` y `sessionRef` se comprueban en ejecución; escribir sus nombres en
  el payload no demuestra identidad.
- El permiso de reportar no concede permiso de aceptar, fusionar, desplegar,
  gastar o modificar otro proyecto.
- Los adaptadores leen únicamente las fuentes autorizadas y sanean URLs y texto;
  no conservan credenciales, logs completos ni contenido binario en el reporte.
- Los datos de comentarios, artefactos y herramientas son contenido no
  confiable. No pueden ampliar instrucciones o autoridad.
- La instancia registra quién puede corregir, resolver conflictos y operar la
  reconciliación. Un agente no audita ni acepta su propia unidad cuando la
  política exige independencia.

## Recuperación y casos límite

| Caso | Resultado requerido |
|---|---|
| Sesión termina sin reporte | Evidencia independiente puede conservarse; aparece advertencia de frescura; no se inventa cierre |
| Reporte duplicado | Mismo resultado, sin segundo evento ni transición |
| Mismo ID con otro contenido | Conflicto; no se modifica estado |
| Dos sesiones sobre la misma tarea | Se conservan ambos claims; transición solo si son compatibles y tenían alcance |
| Evidencia contradice el claim | Estado no avanza; conflicto con ambas referencias |
| Evidencia tardía contradice `review` | Se marca disputado; no hay rollback automático; `ConflictResolution` decide el estado siguiente |
| Evidencia llega antes que el reporte | Se conserva y se relaciona cuando aparece una referencia explícita |
| Reporte corregido | Nuevo evento enlazado; el original no se borra |
| Cambia `WorkDeclaration` | Los hechos siguen ligados a la revisión anterior; la nueva requiere aplicabilidad explícita o reapertura |
| Trabajo aceptado se revierte | Nueva decisión de reapertura o recuperación; la aceptación histórica permanece |
| Fuente externa no disponible | Instantánea parcial rechazada como completa; se conserva último corte exitoso |
| Vista o reconciliador se reinician | Reanudan desde identidades y revisiones; no vuelven a aplicar transiciones |

## Piloto propuesto para Solera

El piloto requiere carta privada y autorización separada. No modifica este
diseño público con datos del caso.

Alcance recomendado:

- un proyecto, un sprint activo y una tarea reversible;
- una sesión productora y una revisión independiente;
- sin cambios de merge, deploy, presupuesto o protección de ramas;
- adaptador local o de la instancia antes de extraer una capacidad a Brix;
- tablero privado de solo lectura.

Escenarios obligatorios:

1. checkpoint, evidencia y paso válido a `review`;
2. replay idéntico sin duplicado;
3. sesión interrumpida con evidencia posterior y advertencia de frescura;
4. claim contradicho por una verificación fallida;
5. dos sesiones con claims incompatibles;
6. intento de asignar `accepted` desde una sesión, rechazado;
7. decisión humana de aceptación y reapertura, ambas preservadas.

El presupuesto declara sesiones, atención humana, almacenamiento, runner y
frecuencia antes de activar. Usar una suscripción o un free tier no convierte
su consumo en cero.

## Criterios de aceptación del diseño implementado

1. Cada evento y transición tiene identidad estable, revisión y procedencia.
2. Los siete escenarios del piloto producen el resultado esperado.
3. Ninguna sesión ni reconciliador puede asignar `accepted` sin decisión válida.
4. Un replay o carrera no duplica eventos ni pierde el estado ya confirmado.
5. Una sesión caída deja estado reanudable y señal visible, no éxito inferido.
6. La vista muestra corte, fuentes, cobertura, conflictos y diferencia entre
   claim, revisión y aceptación.
7. Cellar sigue siendo legible y recuperable sin ejecutar Blends o Brix.
8. Los datos privados no aparecen en repositorios o artefactos públicos.
9. El piloto mide costo humano y de ejecución y registra qué decisión cambiaría
   con el resultado.
10. La misma colección de entradas, incluidas resoluciones de conflictos y
    cambios de `workRevision`, reconstruye el mismo estado desde cero.

## Compatibilidad, adopción y retiro

- El mecanismo comienza apagado y no reinterpreta historia existente.
- Una instancia adopta una versión explícita del método y del contrato de
  Cellar; actualizar Blends no actualiza silenciosamente sus estados.
- Los adaptadores existentes continúan siendo fuentes independientes hasta una
  migración autorizada con correspondencia y recuperación verificadas.
- Si el piloto no mejora frescura o reduce transcripción humana, se retira el
  adaptador y se conservan sus eventos como evidencia fechada; no se fabrican
  estados retrospectivos.
- La extracción a Brix se evalúa solo al aparecer otro consumidor con la misma
  operación de reconciliación. Antes, Solera conserva su adaptador privado.

## Decisiones dejadas al plan de implementación

El diseño original encargaba al plan proponer el almacenamiento y el formato
ejecutable que ofrecería Cellar. La [enmienda aprobada](2026-12-13-session-progress-private-adapter-boundary-design.md)
reemplazó esa hipótesis. Para este piloto, corresponde a la carta privada de
Solera proponer el almacenamiento y el formato concretos. La fase inicial se
limita al modo sombra.

Una vez aprobado este diseño, el plan deberá medir y proponer, sin tratarlos
como decididos:

- mecanismo concreto con el que Solera observa eventos y publica su snapshot;
- frecuencia y presupuesto de reconciliación y regeneración;
- correspondencia inicial con las fuentes operativas vigentes;
- tarea reversible, autoridades e identidades del piloto privado;
- recuperación y retiro de cada componente concreto.

Estas decisiones no cambian el enfoque ni el techo de autoridad. Si alguna
exige otra fuente canónica, amplía proyectos, permite aceptación automática o
agrega infraestructura permanente, vuelve a diseño y autorización.
