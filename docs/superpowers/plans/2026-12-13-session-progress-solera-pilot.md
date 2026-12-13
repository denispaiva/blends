# Session Progress Solera Pilot Implementation Plan

> **SUPERSEDED — DO NOT EXECUTE.** La dependencia de un contrato Cellar
> `1.0.0`, comentarios firmados y arquitectura ejecutable quedó reemplazada por
> la [enmienda aprobada](../specs/2026-12-13-session-progress-private-adapter-boundary-design.md).
> El sucesor es una carta privada sin código; véase el [plan de reconciliación](2026-12-13-session-progress-boundary-reconciliation.md).

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implementar en Solera un adaptador privado que reciba reportes de sesión, observe evidencia, reconcilie progreso y regenere un tablero de solo lectura sin permitir aceptación automática.

**Architecture:** Los comentarios de un issue transportan eventos firmados. El adaptador de la instancia de Cellar conserva los eventos verificados y las corridas en un registro privado append-only. El reconciliador puro reconstruye el estado desde ese registro y deriva una instantánea. GitHub Project sigue siendo una fuente observada. Cada reporte solicita reconciliación y regeneración del artefacto al operador autorizado. Una sesión de Conductor publica la nueva versión mediante su herramienta de artefactos, sin convertir el HTML en fuente.

**Tech Stack:** Node.js 24 ESM, Ajv 8, `node:test`, GitHub CLI (`gh`), GitHub issue comments, HTML/CSS/JavaScript estático, Conductor artifacts y Git.

**Spec:** `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md` en Blends; ejecutar este plan en un workspace de `denispaiva/solera` después de integrar el contrato `1.0.0` de Cellar.

## Global Constraints

- El piloto está limitado a una iniciativa, un sprint activo y una tarea reversible definidos en una carta privada aprobada antes de cualquier escritura real.
- La revisión Git integrada de Cellar que contiene el contrato `1.0.0` se fija por SHA completo; nunca se consume `main` mutable.
- Los eventos usan el contrato de Cellar sin agregar autoridad ni campos privados al contrato público.
- Tratar los comentarios como transporte mutable y no confiable. La identidad lógica es `operationId + eventRevision`. Conservar contenido y procedencia verificados fuera de la caché local, aunque se edite o desaparezca el comentario.
- Un reporte de sesión puede derivar como máximo `review`; `accepted` exige `AcceptanceDecision` emitida por la autoridad configurada.
- El piloto no edita GitHub Project, roadmaps, merges, deploys, presupuestos o protecciones de rama.
- El artefacto HTML y `data.json` son vistas derivadas y pueden borrarse y reconstruirse desde eventos y evidencia.
- Una lectura parcial conserva el último corte exitoso si existe. Sin corte previo solo muestra cobertura incompleta. En ambos casos se prohíben transiciones.
- Los tests no hacen red, no escriben comentarios reales y no usan datos del portfolio.
- No se crea servicio, daemon, cola o cron en esta fase. Una nueva sesión y cada reporte disparan la solicitud de recuperación. Cualquier frecuencia independiente requiere presupuesto y autorización propios.

## Review Focus

- Dos sesiones concurrentes con resultados distintos deben producir conflicto, no elegir la más nueva; Task 2 lo prueba.
- Una respuesta incierta de GitHub al publicar puede duplicar transporte, pero no el evento lógico ni la transición; Task 3 lo prueba.
- Evidencia tardía que contradice `review` debe marcar disputa sin rollback automático; Tasks 2 y 4 lo prueban.
- Texto o URLs de comentarios no confiables deben escapar HTML y no ejecutar instrucciones; Task 5 lo prueba.
- Un comentario directo sin autoridad o una `AcceptanceDecision` enviada por `report` nunca ingresan al registro. Tasks 3 y 6 prueban los límites de identidad y permisos.
- Task 4 prueba recuperación sin caché, primer corte parcial y corridas que terminan en orden inverso.

---

### Task 1: Fijar el contrato de Cellar como dependencia derivada

**Files:**
- Create: `package.json`
- Create: `package-lock.json`
- Create: `.github/scripts/session-progress/sync-contract.mjs`
- Create: `.github/scripts/session-progress/contract/event.schema.json`
- Create: `.github/scripts/session-progress/contract/snapshot.schema.json`
- Create: `.github/scripts/session-progress/contract/load-contract.mjs`
- Create: `.github/scripts/session-progress/contract/provenance.json`
- Create: `.github/scripts/session-progress/sync-contract.test.mjs`

**Interfaces:**
- Consumes: SHA integrado producido por Task 4 del plan de Cellar, schemas públicos y el validador de referencia `tools/session-progress/load-contract.mjs`.
- Produces: `syncContract({ cellarSha, expectedHashes, fetchText, outputDir, check }) -> Promise<{ changed: string[], sha256: Record<string,string> }>` y una adopción local verificable.

- [ ] **Step 1: Escribir la prueba fallida de sincronización y procedencia**

Con `node:test` y un `fetchText` falso, comprobar que:

- exige SHA de 40 hexadecimales;
- escribe ambos schemas y el validador de referencia byte a byte;
- `provenance.json` contiene repositorio, SHA, tres rutas, `schemaVersion: "1.0.0"` y SHA-256 de cada archivo;
- `check: true` devuelve éxito sin escribir si coincide;
- antes de instalar compara las tres descargas con los hashes entregados por Cellar. Si falta o difiere uno, falla sin sustituir el contrato anterior;
- no acepta redirects, ramas o URLs aportadas por el payload.

- [ ] **Step 2: Ejecutar la prueba para comprobar el fallo inicial**

Run:

```bash
node --test .github/scripts/session-progress/sync-contract.test.mjs
```

Expected: FAIL porque `sync-contract.mjs` no existe.

- [ ] **Step 3: Implementar la sincronización mínima**

Exportar la función indicada y una CLI:

```bash
node .github/scripts/session-progress/sync-contract.mjs --cellar-sha "$CELLAR_SHA" --hashes "$CELLAR_HASHES"
node .github/scripts/session-progress/sync-contract.mjs --check
```

La CLI construye internamente las tres URLs raw de `denispaiva/cellar`; timeout 30 segundos; máximo 256 KiB por archivo; escritura mediante archivo temporal y rename. `--check` usa solamente `provenance.json` y archivos locales, sin red. Crear un `package.json` privado con Node `>=24`, `ajv@8.17.1` y `ajv-formats@3.0.1` fijados, y producir el lock con `npm install --package-lock-only`.

- [ ] **Step 4: Fijar el contrato integrado de Cellar**

Tomar `CELLAR_SHA` y los tres hashes del paso posterior a la integración de Cellar. `CELLAR_HASHES` apunta a un JSON local que mapea cada ruta entregada a su SHA-256 hexadecimal. Exigir exactamente esas tres rutas. Detenerse si falta la comprobación de integración o de contenido.

Run:

```bash
node .github/scripts/session-progress/sync-contract.mjs --cellar-sha "$CELLAR_SHA" --hashes "$CELLAR_HASHES"
node .github/scripts/session-progress/sync-contract.mjs --check
npm ci
node --test .github/scripts/session-progress/sync-contract.test.mjs
```

Expected: primera corrida escribe cuatro archivos; segunda informa que hashes y revisión coinciden; la prueba pasa.

- [ ] **Step 5: Commit**

```bash
git add package.json package-lock.json .github/scripts/session-progress/sync-contract.mjs .github/scripts/session-progress/sync-contract.test.mjs .github/scripts/session-progress/contract
git commit -m "build: fija contrato de progreso de Cellar"
```

### Task 2: Implementar el reconciliador puro

**Files:**
- Create: `.github/scripts/session-progress/core.mjs`
- Create: `.github/scripts/session-progress/core.test.mjs`
- Create: `.github/scripts/session-progress/fixtures/pilot.json`

**Interfaces:**
- Consumes: eventos conformes al contrato fijado en Task 1.
- Produces:
  - `logicalEvents(events: unknown[]) -> { events: Event[], duplicates: string[], identityConflicts: Conflict[] }`;
  - `causalOrder(events: Event[]) -> { ordered: Event[], concurrent: [string,string][], conflicts: Conflict[] }`;
  - `replay({ declaration, runs }) -> { currentState, appliedRevision, lastSuccessfulSnapshotRef }`;
  - `reconcile({ declaration, currentState, appliedRevision, events, sourceRevisions, coverage, lastSuccessfulSnapshotRef, cutoffAt, runId }) -> { snapshot: ReconciledSnapshot, newEvents: Event[] }`.

- [ ] **Step 1: Escribir pruebas fallidas de identidad y causalidad**

Usar identidades sintéticas y comprobar:

- replay byte-equivalente: un solo evento lógico y un duplicate warning;
- mismo `operationId` con otra revisión o contenido: `Conflict` sin transición;
- `sessionSequence` ordena solo dentro de la misma `sessionRef`;
- `predecessorRefs` construye precedencia entre sesiones;
- timestamps distintos sin predecessor: concurrencia;
- predecessor inexistente o ciclo: conflicto.

- [ ] **Step 2: Implementar identidad y grafo causal mínimo**

Canonicalizar objetos ordenando claves recursivamente antes de comparar contenido. No normalizar textos, referencias o timestamps más allá de lo que valida el contrato. Ordenar topológicamente con desempate estable por `operationId` solo para reproducibilidad de salida, nunca para decidir precedencia.

- [ ] **Step 3: Escribir pruebas fallidas de transiciones y conflictos**

Cubrir exactamente:

- `planned -> active` con checkpoint autorizado;
- `active -> blocked` y reanudación;
- `ready_for_review` + evidencia requerida satisfecha -> `review`;
- evidencia faltante -> sin cambio y precondición visible;
- `blocked` concurrente con `ready_for_review` -> conflicto;
- dos `ready_for_review` con distinta `resultRevision` -> conflicto;
- cambio de `workRevision` -> hechos anteriores no aplicables;
- hito compuesto -> `review` solo cuando todos sus work items requeridos están en `review|accepted`, y nunca `accepted` por agregación;
- evidencia tardía contradictoria después de `review` -> `disputed: true`, sin rollback ni avance hasta `ConflictResolution`, incluso al reproducir el historial;
- lectura parcial inicial sin línea de base y lectura parcial posterior -> ninguna transición en ambos casos;
- intento de transición automática a `accepted` -> conflicto de autoridad;
- `AcceptanceDecision` válida -> `accepted`, preservando la referencia;
- reapertura de accepted solo con otra decisión válida.

- [ ] **Step 4: Implementar `reconcile`**

Ambas funciones son puras. `replay` parte de la declaración aprobada en `planned` y sigue la cadena de corridas confirmadas de Task 4. Verifica identidad, revisión anterior, `fromState`, `basisRefs` y decisiones aplicables antes de reproducir cada cambio una sola vez. Una cadena incompleta o divergente detiene la reconstrucción. `accepted` y su reapertura solo proceden de `AcceptanceDecision`. Evaluar evidencia nueva **después** de reconstruir lo ya aplicado.

`reconcile` devuelve los nuevos `Transition` y `Conflict` junto con la vista determinista, sus fundamentos, pendientes, warnings y cobertura. Ante una fuente ausente exigir `coverage.status = "partial"`, listar las fuentes ausentes y conservar el último corte completo con su referencia. Sin corte previo usar `lastSuccessfulSnapshotRef: null`, `items: []`, `milestones: []` y solo revisiones verificadas, incluso ninguna si no hubo lecturas. Un parcial nunca aplica cambios de estado.

- [ ] **Step 5: Ejecutar el núcleo completo**

Run:

```bash
node --test .github/scripts/session-progress/core.test.mjs
```

Expected: PASS, incluidos los casos de Review Focus asignados a Task 2.

- [ ] **Step 6: Commit**

```bash
git add .github/scripts/session-progress/core.mjs .github/scripts/session-progress/core.test.mjs .github/scripts/session-progress/fixtures/pilot.json
git commit -m "feat: reconcilia progreso de sesiones"
```

### Task 3: Capturar eventos mediante comentarios idempotentes

**Files:**
- Create: `.github/scripts/session-progress/github.mjs`
- Create: `.github/scripts/session-progress/progress.mjs`
- Create: `.github/scripts/session-progress/progress-cli.test.mjs`

**Interfaces:**
- Consumes: contrato de Task 1, reconciliador de Task 2 y GitHub CLI inyectable.
- Produces:
  - `signEnvelope({ command, event, destination, policyRevision, keyId, sign }) -> { command, event, proof }` con firmante inyectable de la instancia;
  - `authorize({ command, event, principal, destination, config, proof }) -> VerifiedEvent` o rechazo;
  - `parseEventComments({ comments, destination, config }) -> { verified: VerifiedEvent[], rejected: Warning[] }`;
  - `postLogicalEvent({ command, config, envelope, gh, dryRun }) -> { status: 'existing'|'posted'|'preview', commentRef?: string }`;
  - CLI `report`, `correct`, `resolve` y `decide`.

- [ ] **Step 1: Escribir pruebas fallidas del transporte**

El marcador exacto es:

```text
<!-- cellar-session-progress:v1
{JSON de un único sobre privado con command, event y proof}
-->
```

Probar ida y vuelta con claves efímeras y `sign` de `node:crypto`, y rechazo si se altera el contenido firmado. Probar texto alrededor, marcador truncado, JSON inválido, clave desconocida, dos marcadores y HTML hostil. Exigir un solo sobre cerrado y validar `event` con `loadContract(event.schema.json)`. Probar además un comentario directo con `AcceptanceDecision` conforme al esquema que suplanta a la autoridad, otro editado, otra sesión, destino distinto y firma inválida. Cada rechazo produce un warning con `commentRef`, cero eventos verificados y cero efectos sobre deduplicación, estado y permisos.

- [ ] **Step 2: Escribir pruebas fallidas de publicación idempotente**

Con un `gh` falso, comprobar:

- `report` con `AcceptanceDecision` incluso de un decisor válido, corrección por `report`, tipo cruzado en cada comando y actor sin el rol exigido devuelven error sin publicar;
- evento lógico ya visible y autorizado: no publica;
- `--dry-run`: no consulta identidad ni publica y muestra JSON;
- evento nuevo: consulta identidad, relee comentarios y publica una vez;
- timeout después de publicar: el reintento relee y devuelve `existing`;
- dos comentarios físicos equivalentes: un evento lógico y warning de duplicate;
- misma identidad con contenido distinto: no publica y devuelve conflicto.

- [ ] **Step 3: Implementar el adaptador GitHub**

`github.mjs` exporta un wrapper basado en `execFileSync`/`spawnSync`, timeout 60 segundos, argumentos como arrays y máximo 32 MiB. No usa shell ni interpola texto del evento en comandos.

En `progress.mjs` aplicar la misma lista cerrada en publicación e ingestión, antes de deduplicar. Rechazar todos los demás pares, incluidos eventos internos de observación y transición.

| Comando | Único evento permitido | Rol configurado |
|---|---|---|
| `report` | `SessionReport` de tipo `checkpoint`, `blocked` o `completed` | `reportActors` |
| `correct` | `SessionReport` de tipo `correction` con `supersedes` resoluble en el alcance | `correctionActors` |
| `resolve` | `ConflictResolution` sobre el conflicto indicado | `resolutionActors` |
| `decide` | `AcceptanceDecision` sobre el objeto y revisión autorizados | `acceptanceActors` |

Obtener el ID estable de GitHub con `gh api user` antes del envío. Al leer, tomar `user.id`, destino, ID y fechas del comentario de la API paginada del issue autorizado. Rechazar ediciones, autor ausente y procedencia incierta. Verificar el rol y la correspondencia con `producerRef`, `actorRef` o `authorityRef` según el tipo. Resolver todas las referencias contra la declaración y la política aprobadas, incluidos Cellar, iniciativa, tarea, hitos, revisión, repositorio e issue. Exigir independencia del autor para resolver y decidir. La aceptación y reapertura exigen autoridad humana aplicable o compuerta previamente aprobada con evidencia resoluble.

El sobre privado usa `proof: { keyId, signature }`. Verificar con `verify` de `node:crypto` (algoritmo `null`) y la clave pública Ed25519 del rol la firma en base64 de los bytes UTF-8 del JSON canónico de `{ command, event, destination, policyRevision }`. `signEnvelope` envía esos mismos bytes al firmante del rol y devuelve el sobre. El firmante de la instancia conserva la clave fuera del repositorio y del alcance de otros roles. Para reportes y correcciones, `sessionBindings` asocia una clave exclusiva de la sesión a `sessionRef`, actor, ID de GitHub y alcance permitido. Una cuenta compartida o una referencia escrita en el evento por sí sola no prueba la sesión. Exigir firma y correspondencia tanto en CLI como en lectura. Conservar evento, sobre, metadatos de origen y revisión de la política como `VerifiedEvent`. Si falta un vínculo comprobable, rechazar.

- [ ] **Step 4: Implementar la CLI de eventos**

Comandos y requisitos:

```bash
node .github/scripts/session-progress/progress.mjs report --config docs/session-progress/pilot.json --event envelope.json [--dry-run]
node .github/scripts/session-progress/progress.mjs correct --config docs/session-progress/pilot.json --event envelope.json [--dry-run]
node .github/scripts/session-progress/progress.mjs resolve --config docs/session-progress/pilot.json --event envelope.json [--dry-run]
node .github/scripts/session-progress/progress.mjs decide --config docs/session-progress/pilot.json --event envelope.json [--dry-run]
```

Exigir coincidencia entre subcomando y `command` firmado. Usar solo la configuración privada aprobada y fijada por revisión para el destino y la política. Reutilizar el sobre con su `operationId` en reintentos. `--dry-run` verifica forma, comando y firma localmente. La vista previa no acredita identidad efectiva ni permite escribir.

- [ ] **Step 5: Ejecutar pruebas de CLI**

Run:

```bash
node --test .github/scripts/session-progress/progress-cli.test.mjs
```

Expected: PASS y el fake `gh` demuestra cero escrituras en todos los rechazos.

- [ ] **Step 6: Commit**

```bash
git add .github/scripts/session-progress/github.mjs .github/scripts/session-progress/progress.mjs .github/scripts/session-progress/progress-cli.test.mjs
git commit -m "feat: captura reportes de sesión"
```

### Task 4: Observar evidencia y reconstruir snapshots

**Files:**
- Create: `.github/scripts/session-progress/reconcile.mjs`
- Create: `.github/scripts/session-progress/journal.mjs`
- Modify: `.github/scripts/session-progress/progress.mjs`
- Modify: `.github/scripts/session-progress/progress-cli.test.mjs`
- Create: `.github/scripts/session-progress/reconcile-cli.test.mjs`
- Create: `docs/session-progress/README.md`
- Create: `docs/session-progress/pilot.example.json`

**Interfaces:**
- Consumes: comentarios de Task 3, `reconcile` de Task 2 y configuración privada basada en `pilot.example.json`.
- Produces:
  - `gatherInputs({ config, gh, now }) -> { declaration, verified, evidence, sourceRevisions, coverage }`;
  - `readJournal(config) -> { head, runs }` y `commitRun({ config, expectedHead, run }) -> 'committed'|'existing'|'stale'` en `journal.mjs`;
  - CLI de reconciliación, reanudación y reconstrucción local.

- [ ] **Step 1: Definir la configuración sin datos reales**

Definir en `pilot.example.json` y documentar en `docs/session-progress/README.md` una configuración cerrada y sintética:

- `schemaVersion`, `blendsMethodVersion`, `contractCellarSha`, `policyRevision`, `declarationRef` a una `WorkDeclaration` inmutable aprobada;
- `cellarRef`, `portfolioRepo`, `issue` (estos dos últimos forman `destination`), `projectRepo`, `initiativeRef`, `workItemRef`, `workRevision`;
- `reportActors`, `correctionActors`, `resolutionActors`, `acceptanceActors`, `reconciliationActors` con ID de GitHub, referencia de rol, claves públicas y alcance, más `sessionBindings` y `evidencePolicy`;
- `journalRoot` en almacenamiento privado persistente de la instancia, fuera del workspace y común a los operadores autorizados, y `artifactOutput` local.

Solo tras aprobar la carta se versiona `docs/session-progress/pilot.json` en Solera. Verificar su revisión contra la autorización independiente de la instancia antes de usarla. No aceptar rutas, claves ni destinos sustituidos por un evento. El piloto sigue apagado si faltan custodia de claves, exclusión mutua o almacenamiento autorizado.

- [ ] **Step 2: Escribir pruebas fallidas de observación**

Con respuestas fake de `gh`, comprobar:

- solo se leen repo e issue declarados;
- PR/check se relacionan únicamente por `evidenceRefs` explícitos;
- título, rama, autor y proximidad temporal no crean relación;
- check pendiente no satisface evidencia; check fallido contradice;
- desde un directorio de salida vacío con registro inicial vacío, operador verificado y API de evidencia caída, `partial.json` pasa el esquema con referencia nula, fuentes ausentes y listas de trabajo vacías. No existe `snapshot.json` ni se aplica una transición;
- una lectura parcial posterior conserva `lastSuccessfulSnapshotRef` y el último corte completo;
- tras guardar un check favorable y una transición a `review`, eliminar toda caché local y reconstruir sin red a partir del registro. Comparar estado, revisión aplicada, identidad y snapshot completos. Un check posterior fallido conserva la observación anterior y `review`, abre conflicto, marca disputa e impide más transiciones incluso tras otro reinicio;
- iniciar A y B con la misma base y finalizar B antes de A. A no reemplaza el corte de B ni duplica su transición. Repetir con A ya confirmada y su publicación demorada hasta después de B;
- un fallo tras confirmar y antes del rename local se recupera con el mismo `runId` sin anexar otra corrida. Un operador sin permiso de reconciliación no escribe en el registro;
- ningún camino invoca `gh project item-edit`, merge, workflow o deploy.

- [ ] **Step 3: Implementar recolección y snapshot atómico**

La CLI es:

```bash
node .github/scripts/session-progress/reconcile.mjs --config docs/session-progress/pilot.json --output .context/session-progress/snapshot.json
```

En `reconcile.mjs` y `journal.mjs` implementar este orden:

1. Para anexar corridas, comprobar el ID efectivo del operador contra `reconciliationActors` y exigir permiso de escritura en el almacenamiento de la instancia. Para `--resume` y `--rebuild` usar solo los permisos locales de lectura del registro. Leer la cadena inmutable de `journalRoot/runs/<secuencia>.json` y reconstruir con `replay`. El primer registro incorpora la declaración y su revisión aprobada. Distinguir un registro inicializado vacío de uno inaccesible o corrupto. Ante este último, detenerse y conservar la vista previa.
2. Ingerir comentarios paginados mediante Task 3. Resolver solo referencias HTTPS/GitHub permitidas. Por cada revisión distinta de una fuente producir un `ObservedEvidence` con identidad estable derivada del objeto, `workRevision`, fuente y revisión observada. Conservar resultados previos y su procedencia aunque cambie el check. Advertir edición o desaparición de un comentario ya registrado sin borrar su original.
3. Calcular `runId` como SHA-256 del JSON canónico de la revisión base, declaración, versiones de método, contrato, política y reconciliador, revisiones fuente y eventos ordenados por identidad, cobertura y corte lógico fijo. El reintento reutiliza el corte y las entradas originales. Usar `runId` como `snapshotId` y derivar de él y del objeto el ID de cada transición. Registrar `appliedRevision` como la nueva revisión de estado ligada a esa transición o decisión válida. Una corrida sin cambio mantiene la revisión aplicada.
4. Llamar a `reconcile` con el estado reconstruido, los hechos anteriores y las entradas nuevas. Validar los eventos y el snapshot con los dos esquemas de Cellar. Guardar por corrida `runId`, hash del registro previo, cursor, corte, instantes originales, revisiones, entradas nuevas con procedencia, `ObservedEvidence`, decisiones, conflictos y `Transition` con fundamentos, revisión aplicada y referencia al último éxito. Preservar los datos necesarios para reproducir la vista, incluidos warnings. Una corrida parcial registra observaciones verificadas pero deja pendientes las decisiones y transiciones. No usar un snapshot local ni el check actual como historial.
5. Bajo bloqueo exclusivo común mediante `mkdir journalRoot/write.lock`, releer la punta. Si la corrida ya existe devolver su resultado sin reaplicar. Si cambió `expectedHead` o una revisión fuente, descartar la propuesta y releer antes de reconciliar. Limitar a tres intentos, conservar cursor y diagnóstico al agotarlos. Confirmar el registro completo mediante archivo temporal, sincronización y rename en el mismo volumen. Liberar en `finally`. Ante bloqueo abandonado detenerse hasta que el operador compruebe ausencia de escritor y valide la cadena para recuperarlo.
6. Antes de sustituir la vista, comparar otra vez bajo el mismo bloqueo la revisión y `runId` vigentes. Publicar solo la punta validada por temporal y rename. Un parcial va a `.context/session-progress/partial.json` sin sobrescribir `snapshot.json`. Una salida inválida conserva el último corte y termina con diagnóstico. La CLI acepta además `--resume "$RUN_ID"` para recuperar una corrida confirmada y `--rebuild` para reconstruir el último corte y, si corresponde, su parcial desde el registro sin red ni nuevas transiciones. En ambos modos exigir permiso local de lectura y verificar la procedencia almacenada sin consultar fuentes externas. Nunca publicar una revisión anterior sobre una posterior.

- [ ] **Step 4: Encadenar reconciliación después de una publicación**

Cuando `progress.mjs` devuelve `posted` o `existing`, invoca la misma función de reconciliación con la configuración explícita si el operador está habilitado. En caso contrario indica el comando al operador autorizado. Un permiso de reporte nunca otorga el de reconciliar. Si reconciliar falla, el evento permanece publicado y la CLI sale con diagnóstico y comando exacto de reanudación; no vuelve a publicar.

- [ ] **Step 5: Ejecutar pruebas de integración sin red**

Run:

```bash
node --test .github/scripts/session-progress/reconcile-cli.test.mjs .github/scripts/session-progress/progress-cli.test.mjs
```

Expected: PASS con transporte simulado y directorios temporales separados para registro y caché. El único efecto permitido en GitHub es publicar comentarios autorizados.

- [ ] **Step 6: Commit**

```bash
git add .github/scripts/session-progress/reconcile.mjs .github/scripts/session-progress/journal.mjs .github/scripts/session-progress/reconcile-cli.test.mjs docs/session-progress/README.md docs/session-progress/pilot.example.json .github/scripts/session-progress/progress.mjs .github/scripts/session-progress/progress-cli.test.mjs
git commit -m "feat: reconstruye progreso observado"
```

### Task 5: Regenerar el artefacto visual de solo lectura

**Files:**
- Create: `.github/scripts/session-progress/render.mjs`
- Create: `.github/scripts/session-progress/render.test.mjs`
- Modify: `.github/scripts/session-progress/reconcile.mjs`
- Modify: `.github/scripts/session-progress/reconcile-cli.test.mjs`
- Generated, gitignored: `.context/artifacts/current-portfolio-board/index.html`
- Generated, gitignored: `.context/artifacts/current-portfolio-board/data.json`

**Interfaces:**
- Consumes: snapshot completo o parcial producido por Task 4.
- Produces: `renderBoard(snapshot) -> { html: string, data: object }` y artefacto local reconstruible.

- [ ] **Step 1: Escribir pruebas fallidas del tablero**

Comprobar en HTML generado:

- corte, revisiones de fuente y cobertura visibles;
- backlog `planned`, tareas, bloqueos e hitos visibles sin mezclar ciclo de vida con estado de trabajo;
- estados `review` y `accepted` visualmente distintos;
- claims pendientes, warnings y conflictos visibles;
- un parcial muestra la referencia al último corte exitoso o «sin corte exitoso previo» si es nula, sin inventar enlace ni estado;
- render demorado de una corrida anterior no sustituye HTML ni datos de la vigente;
- texto `</script><script>alert(1)</script>` aparece escapado y no crea otro nodo script;
- no hay formularios, inputs, `contenteditable`, drag-and-drop, fetch, CDN ni botones de escritura.

- [ ] **Step 2: Implementar el renderer estático**

Exportar `renderBoard(snapshot)` y CLI:

```bash
node .github/scripts/session-progress/render.mjs --config docs/session-progress/pilot.json --snapshot .context/session-progress/snapshot.json --output .context/artifacts/current-portfolio-board
```

Usar CSS y JS inline mínimos, sin red. `data.json` contiene el snapshot derivado exacto; `index.html` lo embebe como JSON escapado. La CLI prepara ambos archivos temporalmente y los instala bajo el bloqueo de Task 4 solo si el `snapshotId` sigue siendo el de la punta. Verificar que ambos correspondan al mismo corte antes de publicar y regenerar ambos si se interrumpe la escritura.

- [ ] **Step 3: Integrar render después de reconciliar**

`reconcile.mjs` llama al renderer solo después de escribir un snapshot. Para cobertura parcial, renderiza la advertencia pero no reemplaza `snapshot.json`; usa `partial.json` como entrada y conserva el enlace al último corte completo solo si existe.

- [ ] **Step 4: Ejecutar pruebas del artefacto**

Run:

```bash
node --test .github/scripts/session-progress/render.test.mjs .github/scripts/session-progress/reconcile-cli.test.mjs
```

Expected: PASS y los archivos generados se mantienen fuera de Git.

- [ ] **Step 5: Commit**

```bash
git add .github/scripts/session-progress/render.mjs .github/scripts/session-progress/render.test.mjs .github/scripts/session-progress/reconcile.mjs .github/scripts/session-progress/reconcile-cli.test.mjs
git commit -m "feat: renderiza tablero de progreso"
```

### Task 6: Integrar el protocolo con las sesiones de Solera

**Files:**
- Modify: `AGENTS.md`
- Modify: `.github/scripts/resume/README.md`
- Modify: `.github/scripts/resume/resume.mjs`
- Modify: `.github/scripts/resume/resume-cli.test.mjs`
- Modify: `docs/session-progress/README.md`

**Interfaces:**
- Consumes: CLI y artefacto de Tasks 3–5.
- Produces: entrada de sesión que detecta el piloto, muestra claims/evidencia pendientes y entrega comandos exactos de checkpoint, bloqueo, cierre y corrección.

- [ ] **Step 1: Escribir pruebas fallidas de integración con `resume`**

Agregar fixtures fake para comprobar:

- sin `pilot.json`, el comportamiento actual no cambia;
- con piloto, la salida JSON agrega `sessionProgress` sin reemplazar estado, sprint u orden existentes;
- snapshot vencido o ausente recomienda reconciliar, no inventa estado;
- conflicto abierto aparece antes de recomendar trabajo sobre el mismo ítem;
- identidad incompatible impide recomendar un comando de escritura;
- `--no-ci` no desactiva la lectura local del snapshot.

- [ ] **Step 2: Implementar lectura del snapshot como vista**

Agregar una función pequeña `readSessionProgress(configPath, snapshotPath)` en `resume.mjs` o en un módulo enfocado si el archivo excede su responsabilidad. No importar reglas del reconciliador dentro de `resume`; solo presentar su salida y comandos.

- [ ] **Step 3: Documentar el protocolo obligatorio de sesión**

En `AGENTS.md`, bajo una sección limitada al piloto aprobado, indicar:

- ejecutar `resume` al comenzar;
- emitir checkpoint solo si cambia lo que otra sesión necesita saber;
- emitir `blocked` al detenerse y `completed/ready_for_review` al cerrar la unidad;
- conservar `operationId` en reintentos;
- solicitar reconciliación y render después del reporte, automáticamente si el operador está autorizado;
- si corre en Conductor, el operador autorizado publica `current-portfolio-board` mediante la herramienta de artefactos solo si verifica bajo exclusión de Task 4 que la revisión y el `snapshotId` siguen vigentes durante la publicación. Si no puede garantizarlo, conserva el artefacto anterior y registra el diagnóstico;
- una falla de publicación visual no revierte ni duplica el evento;
- una sesión nunca emite aceptación ni resuelve su propio conflicto. Las decisiones se tramitan por separado con el rol correspondiente.

- [ ] **Step 4: Ejecutar pruebas de regresión y del nuevo flujo**

Run:

```bash
node --test .github/scripts/resume/ .github/scripts/session-progress/
```

Expected: todas las pruebas existentes y nuevas pasan.

- [ ] **Step 5: Commit**

```bash
git add AGENTS.md .github/scripts/resume/README.md .github/scripts/resume/resume.mjs .github/scripts/resume/resume-cli.test.mjs docs/session-progress/README.md
git commit -m "docs: integra reportes al ciclo de sesión"
```

### Task 7: Probar el piloto sintético y preparar la carta privada

**Files:**
- Create: `.github/scripts/session-progress/pilot.test.mjs`
- Create after read-only selection: `docs/session-progress/pilot-charter.md`
- Create only after separate approval: `docs/session-progress/pilot.json`

**Interfaces:**
- Consumes: implementación completa y fuentes operativas de Solera en modo lectura.
- Produces: evidencia sintética de siete escenarios y una carta concreta que separa preparación de activación.

- [ ] **Step 1: Automatizar los siete escenarios del diseño**

En una prueba totalmente sintética, ejecutar:

1. checkpoint, evidencia y paso a `review`;
2. replay idéntico sin segundo evento lógico;
3. sesión interrumpida con evidencia posterior y warning de frescura;
4. claim contradicho por verificación fallida;
5. dos sesiones con claims incompatibles;
6. intento de `accepted` desde sesión rechazado;
7. aceptación humana y reapertura preservadas.

Dentro de los escenarios 1 y 7, agregar un hito compuesto: queda fuera de
`review` mientras falte un work item requerido, pasa a `review` al satisfacerse
todos y solo pasa a `accepted` mediante su propia decisión de autoridad.

Agregar reconstrucción desde eventos reordenados y exigir deep equality del snapshot.

- [ ] **Step 2: Ejecutar toda la suite y el escaneo**

Run:

```bash
node --test .github/scripts/session-progress/ .github/scripts/resume/
git diff origin/main...HEAD --check
.githooks/pre-commit
```

Expected: 0 tests fallidos, diff sin errores y `no leaks found`.

- [ ] **Step 3: Seleccionar por lectura una tarea reversible**

Usar `resume.mjs --json --no-ci` y fuentes declaradas para proponer una tarea del sprint activo que cumpla: alcance pequeño, sin merge/deploy/gasto, evidencia observable y posibilidad de abandono sin migración. No escribir todavía comentarios, configuración ni estado.

- [ ] **Step 4: Escribir la carta privada para aprobación**

Registrar en `pilot-charter.md` antes de solicitar activación:

- versión adoptada del método de Blends, versión y SHA integrado del contrato de Cellar y revisión del adaptador;
- iniciativa, sprint, tarea reversible, declaración y revisión, repos e issue permitidos, evidencia requerida y correspondencia con las fuentes operativas;
- actores y alcances separados para reporte, corrección, resolución, reconciliación y aceptación, revisión independiente, verificación de sesión y custodia de claves;
- almacenamiento autorizado del registro y de las vistas, acceso, retención, recuperación y retiro;
- frecuencia de reconciliación y de regeneración y publicación, con disparadores explícitos incluso si son por evento o bajo demanda. Presupuestar y limitar sesiones, atención humana, almacenamiento y runner para esa frecuencia;
- criterio de éxito, criterio de retiro, fecha de cierre y constancia de que aprobar el diseño público no activó el piloto.

- [ ] **Step 5: Detenerse para autorización de activación**

Presentar la carta y el diff. No crear `pilot.json`, no publicar eventos reales y no cambiar instrucciones activas hasta que la autoridad apruebe objeto, revisiones, alcance, presupuesto y actores de la carta.

- [ ] **Step 6: Tras aprobación separada, activar una sola tarea**

Copiar los valores aprobados a `pilot.json`. Comprobar el registro autorizado, identidad, fuentes y revisión aplicable. Si alguna revisión cambió desde la carta, detenerse y pedir renovación de aplicabilidad. Preparar con `signEnvelope` el único checkpoint firmado por la sesión en `envelope.json`.

```bash
set -e
node .github/scripts/session-progress/progress.mjs report --config docs/session-progress/pilot.json --event envelope.json --dry-run
node .github/scripts/session-progress/progress.mjs report --config docs/session-progress/pilot.json --event envelope.json
```

Verificar la reconciliación y el render del checkpoint y publicar el artefacto desde Conductor según Task 6.

- [ ] **Step 7: Medir y cerrar el piloto**

Registrar: demora entre evidencia y snapshot, eventos/replays/conflictos, intervenciones humanas de transcripción, costo de ejecución, fallas parciales y si el tablero permitió decidir algo. Recomendar adoptar, corregir o retirar; no extraer a Brix sin segundo consumidor.
