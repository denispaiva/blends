# Session Progress Solera Pilot Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implementar en Solera un adaptador privado que reciba reportes de sesión, observe evidencia, reconcilie progreso y regenere un tablero de solo lectura sin permitir aceptación automática.

**Architecture:** Los comentarios de un issue transportan eventos append-only con identidad lógica; el reconciliador puro los deduplica, construye causalidad y deriva una instantánea. El piloto no muta GitHub Project: la instantánea es la vista canónica del piloto y el Project existente sigue siendo una fuente observada hasta que otra decisión autorice una proyección bidireccional segura. Cada comando de reporte reconcilia y regenera el artefacto local; una sesión de Conductor publica la nueva versión mediante su herramienta de artefactos, sin convertir el HTML en fuente.

**Tech Stack:** Node.js 24 ESM, Ajv 8, `node:test`, GitHub CLI (`gh`), GitHub issue comments, HTML/CSS/JavaScript estático, Conductor artifacts y Git.

**Spec:** `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md` en Blends; ejecutar este plan en un workspace de `denispaiva/solera` después de integrar el contrato `1.0.0` de Cellar.

## Global Constraints

- El piloto está limitado a una iniciativa, un sprint activo y una tarea reversible definidos en una carta privada aprobada antes de cualquier escritura real.
- La revisión Git integrada de Cellar que contiene el contrato `1.0.0` se fija por SHA completo; nunca se consume `main` mutable.
- Los eventos usan el contrato de Cellar sin agregar autoridad ni campos privados al contrato público.
- Los comentarios de GitHub son transporte append-only; la identidad lógica es `operationId + eventRevision`, no el ID del comentario.
- Un reporte de sesión puede derivar como máximo `review`; `accepted` exige `AcceptanceDecision` emitida por la autoridad configurada.
- El piloto no edita GitHub Project, roadmaps, merges, deploys, presupuestos o protecciones de rama.
- El artefacto HTML y `data.json` son vistas derivadas y pueden borrarse y reconstruirse desde eventos y evidencia.
- Las lecturas parciales producen snapshot parcial y conservan el último corte exitoso; nunca se publican como cobertura completa.
- Los tests no hacen red, no escriben comentarios reales y no usan datos del portfolio.
- No se crea servicio, daemon, cola o cron en esta fase; una nueva sesión y cada reporte ejecutan recuperación. Cualquier frecuencia independiente requiere presupuesto y autorización propios.

## Review Focus

- Dos sesiones concurrentes con resultados distintos deben producir conflicto, no elegir la más nueva; Task 2 lo prueba.
- Una respuesta incierta de GitHub al publicar puede duplicar transporte, pero no el evento lógico ni la transición; Task 3 lo prueba.
- Evidencia tardía que contradice `review` debe marcar disputa sin rollback automático; Tasks 2 y 4 lo prueban.
- Texto o URLs de comentarios no confiables deben escapar HTML y no ejecutar instrucciones; Task 5 lo prueba.
- Una identidad GitHub distinta de la autorizada debe bloquear `AcceptanceDecision` y toda escritura del piloto; Tasks 3 y 6 lo prueban.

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
- Produces: `syncContract({ cellarSha, fetchText, outputDir, check }) -> Promise<{ changed: string[], sha256: Record<string,string> }>` y una adopción local verificable.

- [ ] **Step 1: Escribir la prueba fallida de sincronización y procedencia**

Con `node:test` y un `fetchText` falso, comprobar que:

- exige SHA de 40 hexadecimales;
- escribe ambos schemas y el validador de referencia byte a byte;
- `provenance.json` contiene repositorio, SHA, tres rutas, `schemaVersion: "1.0.0"` y SHA-256 de cada archivo;
- `check: true` devuelve éxito sin escribir si coincide;
- falla si contenido o hash difieren;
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
node .github/scripts/session-progress/sync-contract.mjs --cellar-sha <40-hex>
node .github/scripts/session-progress/sync-contract.mjs --check
```

La CLI construye internamente las tres URLs raw de `denispaiva/cellar`; timeout 30 segundos; máximo 256 KiB por archivo; escritura mediante archivo temporal y rename. `--check` usa solamente `provenance.json` y archivos locales, sin red. Crear un `package.json` privado con Node `>=24`, `ajv@8.17.1` y `ajv-formats@3.0.1` fijados, y producir el lock con `npm install --package-lock-only`.

- [ ] **Step 4: Fijar el contrato integrado de Cellar**

Run:

```bash
node .github/scripts/session-progress/sync-contract.mjs --cellar-sha <SHA-integrado-producido-por-el-plan-de-Cellar>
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
  - `reconcile({ declaration, currentState, events, sourceRevisions, cutoffAt }) -> ReconciledSnapshot`.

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
- evidencia tardía contradictoria después de `review` -> `disputed: true`, sin rollback;
- intento de transición automática a `accepted` -> conflicto de autoridad;
- `AcceptanceDecision` válida -> `accepted`, preservando la referencia;
- reapertura de accepted solo con otra decisión válida.

- [ ] **Step 4: Implementar `reconcile`**

La función no hace I/O. Produce snapshot determinista, lista todos los `basisRefs`, claims pendientes, warnings, conflictos y cobertura. Si alguna fuente está ausente, exige `coverage.status = "partial"` y `lastSuccessfulSnapshotRef`; no deriva nuevas transiciones.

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
  - `parseEventComments(comments) -> { events: Event[], malformed: Warning[] }`;
  - `postLogicalEvent({ repo, issue, event, gh, dryRun }) -> { status: 'existing'|'posted'|'preview', commentRef?: string }`;
  - CLI `report`, `correct`, `resolve` y `decide`.

- [ ] **Step 1: Escribir pruebas fallidas del transporte**

El marcador exacto es:

```text
<!-- cellar-session-progress:v1
{JSON de un único evento}
-->
```

Probar comentarios con texto alrededor, marcador truncado, JSON inválido, clave desconocida, dos marcadores y HTML hostil. Solo un marcador válido por comentario entra como evento; lo demás produce warning con `commentRef` y no ejecuta contenido. Cada candidato se valida con `loadContract(event.schema.json)` antes de entrar al ledger lógico; un marcador sintácticamente correcto pero fuera del contrato nunca llega al reconciliador.

- [ ] **Step 2: Escribir pruebas fallidas de publicación idempotente**

Con un `gh` falso, comprobar:

- evento lógico ya visible: no publica;
- `--dry-run`: no consulta identidad ni publica y muestra JSON;
- evento nuevo: consulta identidad, relee comentarios y publica una vez;
- timeout después de publicar: el reintento relee y devuelve `existing`;
- dos comentarios físicos equivalentes: un evento lógico y warning de duplicate;
- misma identidad con contenido distinto: no publica y devuelve conflicto.

- [ ] **Step 3: Implementar el adaptador GitHub**

`github.mjs` exporta un wrapper basado en `execFileSync`/`spawnSync`, timeout 60 segundos, argumentos como arrays y máximo 32 MiB. No usa shell ni interpola texto del evento en comandos.

- [ ] **Step 4: Implementar la CLI de eventos**

Comandos y requisitos:

```bash
node .github/scripts/session-progress/progress.mjs report --repo owner/repo --issue N --event event.json [--dry-run]
node .github/scripts/session-progress/progress.mjs correct --repo owner/repo --issue N --event event.json [--dry-run]
node .github/scripts/session-progress/progress.mjs resolve --repo owner/repo --issue N --event event.json [--dry-run]
node .github/scripts/session-progress/progress.mjs decide --repo owner/repo --issue N --event event.json [--dry-run]
```

Cada archivo contiene el evento completo y un `operationId` estable elegido por la sesión antes del primer intento. `correct` exige `SessionReport.kind=correction`; `resolve` exige `ConflictResolution`; `decide` exige `AcceptanceDecision`. La CLI verifica identidad efectiva de GitHub contra la configuración del piloto antes de cualquier escritura; `decide` exige además actor incluido en `acceptanceActors`.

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
- Create: `.github/scripts/session-progress/reconcile-cli.test.mjs`
- Create: `docs/session-progress/README.md`
- Create: `docs/session-progress/pilot.example.json`

**Interfaces:**
- Consumes: comentarios de Task 3, `reconcile` de Task 2 y configuración privada basada en `pilot.example.json`.
- Produces: `gatherInputs({ config, gh, now }) -> { declarations, events, evidence, sourceRevisions, coverage }` y CLI que escribe snapshot local atómicamente.

- [ ] **Step 1: Definir la configuración sin datos reales**

`pilot.example.json` contiene solo marcadores sintéticos y estos campos cerrados: `schemaVersion`, `contractCellarSha`, `portfolioRepo`, `projectRepo`, `issue`, `initiativeRef`, `workItemRef`, `workRevision`, `reportActors`, `acceptanceActors`, `evidencePolicy`, `artifactOutput`. Documentar que la instancia real copia el archivo a `docs/session-progress/pilot.json` únicamente después de aprobar la carta; este archivo real es privado pero versionado en Solera.

- [ ] **Step 2: Escribir pruebas fallidas de observación**

Con respuestas fake de `gh`, comprobar:

- solo se leen repo e issue declarados;
- PR/check se relacionan únicamente por `evidenceRefs` explícitos;
- título, rama, autor y proximidad temporal no crean relación;
- check pendiente no satisface evidencia; check fallido contradice;
- API parcial marca coverage parcial y conserva `lastSuccessfulSnapshotRef`;
- evidencia tardía contradictoria deja estado disputado;
- ningún camino invoca `gh project item-edit`, merge, workflow o deploy.

- [ ] **Step 3: Implementar recolección y snapshot atómico**

La CLI es:

```bash
node .github/scripts/session-progress/reconcile.mjs --config docs/session-progress/pilot.json --output .context/session-progress/snapshot.json
```

Leer comentarios paginados, resolver solamente referencias HTTPS/GitHub permitidas por la política y registrar revisiones fuente. Validar la salida con `loadContract(snapshot.schema.json)` antes de escribir mediante archivo temporal y rename. Una salida inválida conserva el último snapshot y termina con diagnóstico. Un snapshot parcial va a `.context/session-progress/partial.json`; no reemplaza el último snapshot completo.

- [ ] **Step 4: Encadenar reconciliación después de una publicación**

Cuando `progress.mjs` devuelve `posted` o `existing`, invoca la misma función de reconciliación con la configuración explícita. Si reconciliar falla, el evento permanece publicado y la CLI sale con diagnóstico y comando exacto de reanudación; no vuelve a publicar.

- [ ] **Step 5: Ejecutar pruebas de integración sin red**

Run:

```bash
node --test .github/scripts/session-progress/reconcile-cli.test.mjs .github/scripts/session-progress/progress-cli.test.mjs
```

Expected: PASS y cero mutaciones fuera de comentarios de eventos autorizados.

- [ ] **Step 6: Commit**

```bash
git add .github/scripts/session-progress/reconcile.mjs .github/scripts/session-progress/reconcile-cli.test.mjs docs/session-progress/README.md docs/session-progress/pilot.example.json .github/scripts/session-progress/progress.mjs .github/scripts/session-progress/progress-cli.test.mjs
git commit -m "feat: reconstruye progreso observado"
```

### Task 5: Regenerar el artefacto visual de solo lectura

**Files:**
- Create: `.github/scripts/session-progress/render.mjs`
- Create: `.github/scripts/session-progress/render.test.mjs`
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
- snapshot parcial conserva referencia al último corte exitoso;
- texto `</script><script>alert(1)</script>` aparece escapado y no crea otro nodo script;
- no hay formularios, inputs, `contenteditable`, drag-and-drop, fetch, CDN ni botones de escritura.

- [ ] **Step 2: Implementar el renderer estático**

Exportar `renderBoard(snapshot)` y CLI:

```bash
node .github/scripts/session-progress/render.mjs --snapshot .context/session-progress/snapshot.json --output .context/artifacts/current-portfolio-board
```

Usar CSS y JS inline mínimos, sin red. `data.json` contiene el snapshot derivado exacto; `index.html` lo embebe como JSON escapado. La CLI escribe ambos archivos atómicamente.

- [ ] **Step 3: Integrar render después de reconciliar**

`reconcile.mjs` llama al renderer solo después de escribir un snapshot. Para cobertura parcial, renderiza la advertencia pero no reemplaza `snapshot.json`; usa `partial.json` como entrada y conserva el enlace al último corte completo.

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
- reconciliar y renderizar automáticamente después del reporte;
- si corre en Conductor, publicar el artefacto `current-portfolio-board` después de una reconciliación exitosa usando la herramienta de artefactos;
- una falla de publicación visual no revierte ni duplica el evento;
- una sesión nunca emite aceptación ni resuelve su propio conflicto salvo autoridad explícita distinta.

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

`pilot-charter.md` identifica revisión de este adaptador, revisión del contrato Cellar, iniciativa/tarea/revisión, repos e issue permitidos, actores de reporte, autoridad de aceptación, evidencia requerida, presupuesto de sesiones/atención/runner, retención, recuperación, criterio de éxito, criterio de retiro y fecha de cierre. Incluir explícitamente que aprobar el diseño público no activó este piloto.

- [ ] **Step 5: Detenerse para autorización de activación**

Presentar la carta y el diff. No crear `pilot.json`, no publicar eventos reales y no cambiar instrucciones activas hasta que la autoridad apruebe objeto, revisiones, alcance, presupuesto y actores de la carta.

- [ ] **Step 6: Tras aprobación separada, activar una sola tarea**

Copiar los valores aprobados a `pilot.json`, ejecutar primero `progress.mjs ... --dry-run`, comprobar identidad y fuentes, y luego emitir un único checkpoint real. Reconciliar, renderizar y publicar el artefacto desde Conductor. Si alguna revisión cambió desde la carta, detenerse y pedir renovación de aplicabilidad.

- [ ] **Step 7: Medir y cerrar el piloto**

Registrar: demora entre evidencia y snapshot, eventos/replays/conflictos, intervenciones humanas de transcripción, costo de ejecución, fallas parciales y si el tablero permitió decidir algo. Recomendar adoptar, corregir o retirar; no extraer a Brix sin segundo consumidor.
