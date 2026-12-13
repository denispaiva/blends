# Límite privado del adaptador de progreso de sesiones

Fecha: 2026-12-13. Estado: enmienda aprobada por el responsable del portfolio
en la conversación de diseño del 2026-12-13. Revisa la localización ejecutable del
[diseño de reconciliación](./2026-12-13-session-progress-reconciliation-design.md)
después de contrastarlo con Cellar `f28018f`. La aprobación habilita preparar
los planes documentales y la carta privada; no activa un piloto, no cierra
gates de Cellar y no autoriza código, datos reales, publicación ni gasto.

## Decisión propuesta

El método de progreso y su presentación siguen perteneciendo a Blends. Cellar
conserva su contrato semántico independiente del almacenamiento y su diseño de
conformidad; durante el primer piloto no publica JSON Schema, CLI, protocolo ni
envolvente de eventos para progreso de sesiones.

Solera, como instancia privada y primer consumidor, será dueña del adaptador,
el transporte, el journal, la reconciliación y la instantánea del piloto. Esas
piezas son privadas, reversibles y no se presentan como contrato general de
Cellar ni como capacidad reusable de Brix.

Antes de escribir código, Solera debe preparar y recibir aprobación explícita
de una carta que resuelva los gates aplicables. Aprobar esta enmienda habilita
esa preparación documental; no equivale a cerrar los gates ni a activar el
piloto.

## Motivo de la enmienda

El plan inicial suponía que Cellar publicaría un contrato ejecutable de eventos
mediante Node, Ajv y JSON Schema. Esa suposición quedó invalidada por dos
fuentes integradas posteriormente en Cellar:

- la [especificación de contratos independientes del almacenamiento](https://github.com/denispaiva/cellar/blob/f28018f/docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md)
  prohíbe todavía fijar serialización, protocolo, esquema, CLI o backend y
  selecciona comandos y consultas semánticos en lugar de un libro público de
  eventos;
- el [diseño de evidencia de conformidad](https://github.com/denispaiva/cellar/blob/f28018f/docs/storage-independent-conformance.md)
  bloquea planes ejecutables hasta resolver los gates humanos y tecnológicos
  aplicables.

La aprobación del diseño de Blends no cierra esos gates ni transfiere autoridad
a Cellar o Solera. La corrección mínima es conservar pública la semántica ya
acordada y localizar la primera adaptación concreta en la instancia que la
consume.

## Objetivos

- Mantener el techo automático en `review` sin crear una vía indirecta a
  `accepted`.
- Probar si los reportes de sesión reducen transcripción humana y mejoran la
  frescura del portfolio.
- Conservar claims, evidencia, decisiones, transiciones y conflictos como
  hechos distintos y reconstruibles.
- Permitir que el tablero privado se regenere sin convertirse en otra fuente
  editable.
- Respetar los gates y límites de afirmación de Cellar.
- Evitar que una solución para Solera se generalice antes de demostrar otro
  consumidor y una operación equivalente.

## No objetivos

- Crear ahora un contrato ejecutable, esquema o paquete público de Cellar.
- Demostrar `E1` o `E2` de Cellar mediante el piloto de progreso.
- Reemplazar las operaciones semánticas aprobadas de Cellar por event sourcing.
- Elegir en este documento lenguaje, biblioteca, almacenamiento, firma,
  proveedor, frecuencia, timeout o retención.
- Mutar GitHub Project, roadmaps, merges, deploys, presupuestos o protecciones
  de rama durante el primer piloto.
- Hacer público el journal, las identidades, los bindings, la tarea o el
  presupuesto de Solera.

## Antiobjetivos

La adaptación se considera fallida aunque el HTML se actualice si:

- un payload puede declarar su propia identidad o autoridad sin comprobación;
- una sesión puede aceptar su trabajo o resolver silenciosamente su conflicto;
- perder la caché local pierde evidencia, decisiones o transiciones aplicadas;
- una lectura parcial inventa estado o reemplaza un último corte completo;
- dos corridas en orden inverso publican una vista anterior como vigente;
- GitHub Project y el journal quedan como dos fuentes editables equivalentes;
- el resultado se presenta como contrato, conformidad o portabilidad de Cellar;
- una herramienta privada pasa a Brix sin segundo consumidor.

## Enfoques considerados

### 1. Contrato ejecutable público en Cellar

Cellar publicaría esquemas y un validador de eventos, y Solera los consumiría
por revisión. Ofrece una interfaz común desde el inicio, pero contradice el
estado aprobado de Cellar: congela tecnología y un modelo de hechos antes de
cerrar `T-01`, y convierte una adaptación de un solo consumidor en contrato de
producto. Se descarta para esta etapa.

### 2. Adaptador y journal privados en Solera — seleccionado

Blends mantiene el método; Cellar mantiene semántica y gates; Solera adopta una
versión exacta del método y define privadamente su representación y operación.
Es la alternativa de menor alcance que puede validar el resultado buscado sin
afirmar generalidad. Su costo es que el primer artefacto no es reusable y debe
retirarse o rediseñarse si aparece otro consumidor.

### 3. Solo inferencia desde GitHub y CI

Evita journal y reportes propios, pero no representa trabajo no técnico,
bloqueos, correcciones, autoridad ni sesiones interrumpidas. Además transforma
el estado actual de una fuente mutable en historia. Se conserva como fuente de
evidencia observada, no como arquitectura.

## Frontera de responsabilidades

| Pieza | Responsabilidad durante esta etapa |
|---|---|
| Blends | Método `0.1.0`, techo de autoridad, reglas de reconciliación y presentación |
| Cellar · producto | Semántica independiente del almacenamiento, gates y reglas de evidencia; sin implementación nueva para este piloto |
| Solera · instancia | Carta privada, representación concreta, journal, adaptadores, reconciliación, snapshot y publicación privada |
| Proyecto observado | Código, PR, checks y evidencia propios; no absorbe el journal del portfolio |
| Brix | Sin cambio; no recibe esta capacidad durante el primer piloto |

El perfil adoptado por Solera referencia la revisión integrada de Blends que
contiene el estándar y esta enmienda. Una actualización de Blends no cambia la
interpretación de eventos ya registrados.

Cellar puede ser una fuente semántica y de gates sin recibir código. La carta
puede designar al journal privado como fuente editable del `workStatus` de la
única tarea incluida en el piloto. En ese alcance, la confirmación condicional
de una `Transition` en el journal es una operación privada de la instancia de
Cellar y satisface la regla de aplicación atómica del método solo para ese
estado y revisión. No se presenta como interfaz pública, adaptador conforme o
evidencia `E1` de Cellar.

Esa operación no modifica `lifecycleState`, identidad, revisión activa de la
iniciativa ni puntero de planificación activa. Si el piloto necesita una de
esas operaciones semánticas y Cellar todavía no tiene un adaptador autorizado,
queda bloqueada; Solera no la simula ni presenta su journal como sustituto.

Si la carta no autoriza que el journal sea la única fuente editable del
`workStatus` acotado, el piloto funciona únicamente en modo sombra: produce
una proyección y un tablero comparativo, no cambia estado y no puede afirmar
transición automática. Pasar de sombra a escritura exige revisar la carta y
sus criterios de éxito.

## Arquitectura conceptual privada

```text
sesión autorizada ──────┐
fuentes observadas ─────┼─> ingreso autenticado ─> journal privado
decisión de autoridad ──┘                              │
                                                      v
                                           reconciliador privado
                                             │             │
                                             v             v
                                      snapshot fechado   conflicto
                                             │
                                             v
                                      artefacto privado
```

Los nombres `SessionReport`, `ObservedEvidence`, `AcceptanceDecision`,
`ConflictResolution`, `Transition` y `ReconciledSnapshot` conservan la
semántica de Blends. Su representación concreta pertenece a Solera y no es una
interfaz pública de Cellar.

## Fuente, transporte y reconstrucción

La carta del piloto debe declarar por separado:

1. **Transporte:** cómo llega un claim o una observación. Puede ser reintentable
   y contener duplicados; no es la fuente canónica.
2. **Journal durable:** única fuente editable del piloto para hechos de
   progreso y, solo si la carta lo autoriza, para el `workStatus` de la tarea
   acotada. Conserva identidad lógica, revisión, productor comprobado,
   procedencia y orden causal explícito.
3. **Caché y snapshot:** salidas reemplazables y reconstruibles. Nunca son la
   única copia de una decisión, evidencia o transición.
4. **Vista:** HTML de solo lectura derivado del snapshot.

El journal conserva también las observaciones históricas de fuentes mutables.
Un check que fue verde y luego falla produce dos observaciones; no reescribe la
primera. Una transición aplicada se registra antes de publicar el snapshot.

Cada corrida tiene identidad y revisiones de entrada. Antes de confirmar una
transición y antes de reemplazar una vista, relee o compara la punta del
journal. Una corrida vieja no puede publicar después de una nueva. Perder todos
los archivos de caché debe permitir reconstruir el mismo estado desde el
journal.

Una primera lectura parcial sin corte exitoso produce cobertura incompleta,
listas de estado vacías y ninguna transición. Si existe un corte completo
anterior, la vista parcial lo conserva y muestra las fuentes ausentes; no lo
reemplaza como completo.

## Autoridad e identidad

La identidad escrita dentro del evento es una afirmación, no una prueba. El
ingreso verifica, mediante el mecanismo que apruebe `T-01`:

- autor o principal efectivo;
- vínculo con la sesión y delegación aplicable;
- iniciativa, work item, revisión y destino permitidos;
- tipo de evento autorizado para ese rol;
- integridad y procedencia del contenido.

Los permisos se separan al menos entre reportar, corregir, observar, resolver
conflictos, reconciliar y decidir aceptación. El transporte directo y cada
comando atraviesan la misma validación. Un evento inválido queda como entrada
rechazada con diagnóstico; no entra al journal lógico.

Una sesión produce como máximo `ready_for_review`. `accepted`, `rejected` y la
reapertura posterior a aceptación exigen una decisión de autoridad aplicable a
objeto, revisión y alcance. La sesión autora no resuelve su propio conflicto por
defecto.

## Gates previos a cualquier código

La carta privada registra autoridad, objeto, revisión, alcance, decisión y lo
que cada gate no autoriza:

| Gate | Resolución necesaria para este piloto |
|---|---|
| `H-01` | Custodia, recuperación, respaldo, restauración y evidencia del journal |
| `H-02` | Competencias entre responsable del portfolio, PO, sesiones, revisor y operador |
| `H-03` | Declarar que el piloto no cambia el contrato público; cualquier cambio incompatible futuro conserva este gate abierto hasta decisión propia |
| `H-04` | Solera como primera instancia, tarea reversible, fuentes, datos permitidos, modo sombra o escritura de `workStatus`, y revisión independiente |
| `T-01` | Tecnología, almacenamiento, transporte, autenticación, integridad, CLI o interfaz y proveedor |
| `T-02` | Deadlines, reintentos, resultado incierto, deduplicación, frecuencia, retención y retiro |

Un gate puede quedar no aplicable solo mediante decisión de su autoridad, con
fundamento y límite. La recomendación de este documento no lo cierra.

## Afirmaciones permitidas

Antes del piloto solo puede afirmarse coherencia documental del método. Si el
piloto pasa sus criterios, la afirmación máxima es:

> El adaptador privado de Solera mantuvo progreso de sesiones conforme al
> método de Blends dentro de la tarea, fuentes, tecnología, periodo y fallos
> probados.

No constituye `E1` de Cellar porque no evalúa por sí solo toda su matriz de
operaciones e invariantes. Tampoco demuestra portabilidad, reusabilidad o
independencia del almacenamiento.

## Secuencia de adopción

1. Integrar y aprobar esta enmienda como corrección de frontera.
2. Preparar en Solera una carta privada que cierre o trate explícitamente los
   gates aplicables, sin código.
3. Obtener aprobación humana de la carta sobre revisiones exactas.
4. Escribir un plan técnico privado con archivos, interfaces, pruebas,
   presupuesto y recuperación.
5. Implementar primero contra fixtures sintéticos y revisión independiente.
6. Activar una única tarea reversible en el modo autorizado —sombra o escritura
   de `workStatus`— mediante otra comprobación de aplicabilidad de la carta.
7. Medir frescura, transcripción humana, conflictos, costo y fallos.
8. Adoptar, corregir o retirar. No extraer a Brix sin segundo consumidor.

## Recuperación y retiro

La carta define cómo exportar o leer el journal sin el reconciliador, cómo
restaurarlo y cómo verificar la restauración. La recuperación no depende del
HTML ni de archivos locales de caché.

Si el piloto se retira:

- se desactiva el ingreso antes de retirar lectores;
- se conserva el journal durante la retención aprobada;
- se elimina la publicación derivada y cualquier credencial según la carta;
- no se reinterpretan eventos históricos con reglas nuevas;
- GitHub Project y las demás fuentes observadas conservan su autoridad previa;
- el reporte final registra resultado, costo, límites y decisión de retiro.

## Criterios de aceptación del diseño implementado

1. Cellar no recibe esquema, CLI, backend ni código nuevo por este piloto.
2. Solera no escribe código antes de una carta aprobada que resuelva los gates.
3. El ingreso rechaza autoridad autoafirmada y tipos no permitidos por rol.
4. El journal es durable, privado, reconstruible y único para los hechos del
   piloto; transporte, snapshot y HTML son derivados o entradas.
5. Replay, carreras y orden inverso no duplican transiciones ni publican estado
   anterior.
6. Evidencia tardía contradictoria marca disputa y no revierte silenciosamente.
7. Lecturas parciales nunca producen transiciones ni cobertura completa falsa.
8. Ninguna sesión o reconciliador asigna `accepted` sin decisión válida.
9. El artefacto distingue backlog, tareas, bloqueos, hitos, `review` y
   `accepted`, con corte, fuentes y cobertura.
10. El reporte del piloto limita su afirmación a Solera y no usa `E1`, `E2`,
    portabilidad o reusabilidad sin evidencia adicional.
11. El retiro conserva historia y permite verificar qué se eliminó y qué sigue
    siendo fuente.

## Decisiones dejadas a la carta privada

La carta, no este repositorio público, debe proponer para aprobación:

- tarea, hito, sprint, fuentes y revisiones exactas;
- autoridades y bindings concretos;
- tecnología, almacenamiento, transporte e integridad;
- plazos, reintentos, locks o fencing, frecuencia y retención;
- presupuesto de ejecución y atención humana;
- recuperación, respaldo, restauración y retiro;
- criterio cuantitativo de éxito y resultado que cambiaría la decisión.

Si una elección exige modificar el contrato público de Cellar, operar otra
instancia, agregar infraestructura permanente o ampliar efectos, vuelve a
diseño y autorización antes de implementarse.
