# Session Progress Cellar Contract Implementation Plan

> **SUPERSEDED — DO NOT EXECUTE.** Cellar `f28018f` seleccionó contratos
> semánticos independientes del almacenamiento y bloqueó schema, CLI, protocolo
> y backend hasta resolver sus gates. La [enmienda aprobada](../specs/2026-12-13-session-progress-private-adapter-boundary-design.md)
> reemplaza la suposición ejecutable de este plan; véase el [plan de reconciliación](2026-12-13-session-progress-boundary-reconciliation.md).

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publicar en Cellar un contrato portable y verificable para eventos de progreso e instantáneas reconciliadas, sin elegir el almacenamiento de las instancias.

**Architecture:** Cellar expone JSON Schema Draft 2020-12 para eventos e instantáneas, acompañado por un validador de conformidad y fixtures sintéticos. El contrato representa hechos y autoridad; no implementa el reconciliador, que permanece en el primer adaptador de Solera hasta demostrar un segundo consumidor.

**Tech Stack:** Node.js 24, ECMAScript modules, JSON Schema Draft 2020-12, Ajv 8, `node:test`, Markdown, Git y GitHub CLI (`gh`) para verificar la integración.

**Spec:** `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md` en Blends; ejecutar este plan en un workspace de `denispaiva/cellar` después de integrar el plan de método de Blends.

## Global Constraints

- El contrato pertenece a Cellar y no importa rutas internas, datos ni autoridades concretas de Solera.
- Cada evento es inmutable, tiene identidad, revisión, procedencia y `workRevision` cuando afecta trabajo.
- `SessionReport.claim` solo admite `active`, `blocked` y `ready_for_review`.
- `Transition.toState` puede ser `planned`, `active`, `blocked` o `review`; nunca `accepted`.
- `accepted` solo aparece por una `AcceptanceDecision` válida y permanece distinguido de `review`.
- El contrato no ordena eventos concurrentes por timestamp ni prescribe “último gana”.
- JSON Schema valida forma; las reglas causales, permisos y transiciones se prueban como conformidad semántica sin afirmar que el esquema demuestra identidad efectiva.
- No se seleccionan base de datos, servicio, API, cola, proveedor o despliegue.
- El contrato empieza en versión `1.0.0`; cambios incompatibles requieren otra ruta de versión.

## Review Focus

- Una sesión que intente emitir `accepted` debe ser inválida en el esquema y el validador; Task 2 lo prueba.
- Dos eventos con el mismo `operationId` y distinto `eventRevision` no pueden colapsarse como replay equivalente; Task 3 lo prueba.
- Una `ConflictResolution` debe conservar las referencias al conflicto y a la autoridad; Task 2 lo prueba.
- Una instantánea parcial no puede declarar cobertura completa ni ocultar el último corte exitoso; Task 3 lo prueba.
- Un evento con claves desconocidas, URL con credenciales o texto sobredimensionado debe fallar cerrado; Tasks 1 y 2 lo prueban.

---

### Task 1: Preparar el arnés de conformidad del contrato

**Files:**
- Create: `package.json`
- Create: `package-lock.json`
- Create: `tools/session-progress/load-contract.mjs`
- Create: `tests/session-progress/load-contract.test.mjs`

**Interfaces:**
- Consumes: Node.js 24 y archivos JSON Schema locales.
- Produces: `loadContract(schemaPath: string, limits?: { maxDocumentBytes: number, maxStringBytes: number }) -> Promise<{ validate(value: unknown): { ok: boolean, errors: string[] } }>` para Tasks 2 y 3.

- [ ] **Step 1: Escribir la prueba fallida del cargador**

Crear `tests/session-progress/load-contract.test.mjs` con `node:test`. En un directorio temporal, escribir un esquema Draft 2020-12 cerrado que requiera `{schemaVersion: "1.0.0"}` y comprobar:

- el objeto válido devuelve `{ok: true, errors: []}`;
- una versión distinta devuelve `ok: false` y un error que contiene `/schemaVersion`;
- una propiedad desconocida devuelve `ok: false`.
- un documento mayor a 64 KiB y cualquier string mayor a 2048 bytes fallan antes de Ajv.

- [ ] **Step 2: Ejecutar la prueba para comprobar el fallo inicial**

Run:

```bash
node --test tests/session-progress/load-contract.test.mjs
```

Expected: FAIL porque `tools/session-progress/load-contract.mjs` no existe.

- [ ] **Step 3: Declarar dependencias y script de prueba**

Crear `package.json` privado (`"private": true`, `"type": "module"`) con engine `node >=24`, script `test:session-progress` igual a `node --test tests/session-progress/` y dependencias de desarrollo fijadas a `ajv@8.17.1` y `ajv-formats@3.0.1`. Ejecutar `npm install --package-lock-only` para producir `package-lock.json` sin flexibilizar versiones.

- [ ] **Step 4: Implementar el cargador mínimo**

Implementar y exportar:

```js
export async function loadContract(schemaPath)
```

Debe usar Ajv 2020, `allErrors: true`, `strict: true`, límites predeterminados de 64 KiB por documento y 2048 bytes por string, y convertir cada error de Ajv en un texto estable `${instancePath || '/'}: ${message}`. Registrar los formatos locales `utc-date-time` —RFC 3339 con sufijo `Z` y fecha existente— y `secure-https-url` —HTTPS absoluto, sin username ni password—. No debe hacer red ni resolver esquemas fuera del árbol local.

- [ ] **Step 5: Ejecutar la prueba y fijar el arnés**

Run:

```bash
npm ci
npm run test:session-progress
```

Expected: PASS, 0 tests fallidos.

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json tools/session-progress/load-contract.mjs tests/session-progress/load-contract.test.mjs
git commit -m "test: prepara conformidad de progreso"
```

### Task 2: Definir el contrato versionado de eventos

**Files:**
- Create: `contracts/session-progress/v1/event.schema.json`
- Create: `contracts/session-progress/v1/README.md`
- Create: `tests/session-progress/event-contract.test.mjs`

**Interfaces:**
- Consumes: `loadContract(schemaPath)` de Task 1 y la semántica del estándar de Blends `0.1.0`.
- Produces: contrato `cellar.session-progress.event/1.0.0` para `WorkDeclaration`, `SessionReport`, `ObservedEvidence`, `AcceptanceDecision`, `ConflictResolution`, `Transition` y `Conflict`.

- [ ] **Step 1: Escribir pruebas fallidas para un evento válido por tipo**

Crear builders sintéticos dentro del test, sin nombres de Solera, y una prueba por tipo. Todos los eventos comparten:

- `schemaVersion: "1.0.0"`;
- `eventType` con el discriminador exacto;
- `operationId`, `eventRevision`, `cellarRef`, `occurredAt`, `producerRef`;
- referencias con strings no vacíos de máximo 512 bytes;
- `occurredAt` RFC 3339 UTC.

Fijar además:

- `WorkDeclaration`: `initiativeRef`, `workItemRef`, `workRevision`, `entityKind` en `work_item|milestone`, criterios, evidencia requerida, autoridad aplicable y, para hitos, `requiredWorkItemRefs` no vacío;
- `SessionReport`: campos del diseño, `milestoneRefs`, `sessionSequence >= 1`, `kind`, `claim`, `evidenceRefs`, `remaining`, `next` y `supersedes` solo para `correction`;
- `ObservedEvidence`: `workRevision`, `evidenceType`, `subjectRef`, `outcome`, `sourceRef` y `observedAt`;
- `AcceptanceDecision`: `workRevision`, `decision` en `accepted|rejected|reopened`, `authorityRef` y `evidenceRefs` no vacío;
- `ConflictResolution`: `workRevision`, `conflictRef`, `resolution` en `keep_review|return_active|return_blocked|require_revision`, `authorityRef` y fundamento;
- `Transition`: `workRevision`, `fromState`, `toState`, `basisRefs` no vacío y `appliedRevision`;
- `Conflict`: `workRevision`, `factRefs` con al menos dos referencias, `reason` y `status: open|resolved`.

Expected initial result: FAIL porque el schema no existe.

- [ ] **Step 2: Escribir los contraejemplos de autoridad y seguridad**

Agregar tests que exijan rechazo para:

- `SessionReport.claim = "accepted"`;
- `Transition.toState = "accepted"`;
- corrección sin `supersedes` y reporte normal con `supersedes`;
- `AcceptanceDecision` sin `authorityRef` o sin evidencia;
- `ConflictResolution` sin `conflictRef`;
- fecha no UTC, clave desconocida, URL no HTTPS o con credenciales;
- string mayor a 2048 bytes y evento serializado mayor a 64 KiB.

- [ ] **Step 3: Implementar `event.schema.json`**

Usar `$schema` Draft 2020-12, `$id` `https://cellar.local/contracts/session-progress/v1/event.schema.json`, `oneOf` por `eventType`, `$defs` para campos compartidos y `unevaluatedProperties: false` en cada variante. Todos los instantes usan `format: utc-date-time` y todas las referencias URL usan `format: secure-https-url`. Los timestamps no establecen precedencia causal; documentarlo en `README.md` junto con invariantes, límites de validación y reglas de versionado.

- [ ] **Step 4: Ejecutar pruebas del contrato de eventos**

Run:

```bash
node --test tests/session-progress/event-contract.test.mjs
```

Expected: PASS, incluidos todos los contraejemplos.

- [ ] **Step 5: Commit**

```bash
git add contracts/session-progress/v1/event.schema.json contracts/session-progress/v1/README.md tests/session-progress/event-contract.test.mjs
git commit -m "feat: define contrato de eventos de progreso"
```

### Task 3: Definir la instantánea reconciliada y replays

**Files:**
- Create: `contracts/session-progress/v1/snapshot.schema.json`
- Create: `tests/session-progress/snapshot-contract.test.mjs`
- Create: `docs/examples/session-progress/events.jsonl`
- Create: `docs/examples/session-progress/snapshot.json`
- Create: `docs/examples/session-progress/README.md`

**Interfaces:**
- Consumes: eventos válidos de Task 2.
- Produces: contrato `cellar.session-progress.snapshot/1.0.0` y caso sintético que Solera usará como prueba de interoperabilidad.

- [ ] **Step 1: Escribir pruebas fallidas de instantánea completa y parcial**

La instantánea válida debe exigir:

- `schemaVersion`, `snapshotId`, `generatedAt`, `cutoffAt` y `reconcilerRevision`;
- `sourceRevisions` con las revisiones comprobadas, no vacío salvo en un primer corte parcial sin fuentes legibles;
- `coverage` con `status: complete|partial` y `unavailableSources`;
- `items` con `workItemRef`, `workRevision`, `state`, `disputed`, `basisRefs`, claims pendientes, warnings y conflictos;
- `milestones` con `milestoneRef`, `workRevision`, `requiredWorkItemRefs`, `state`, `disputed`, `basisRefs` y decisión de aceptación cuando corresponda;
- estados `planned|active|blocked|review|accepted`;
- `accepted` acompañado por `acceptanceDecisionRef`;
- `partial` con al menos una fuente ausente y el campo obligatorio `lastSuccessfulSnapshotRef`. Si existe un corte completo, usar su referencia no vacía y conservar sus estados sin transiciones nuevas. Si nunca hubo uno, exigir `lastSuccessfulSnapshotRef: null`, `items: []` y `milestones: []`. Ningún parcial habilita transiciones;
- `complete` con `unavailableSources` vacío.

Probar el primer parcial válido sin revisiones legibles y el parcial posterior con referencia al último éxito. Rechazar el campo omitido en un parcial, una referencia vacía y estados inventados con referencia nula. La instancia comprueba si existe un corte anterior. Agregar contraejemplos para `accepted` sin decisión, hito en `review` con un work item requerido fuera de `review|accepted`, hito `accepted` sin decisión propia, snapshot parcial presentado como completo, conflicto abierto con `disputed: false` y referencia fuente vacía.

- [ ] **Step 2: Implementar `snapshot.schema.json` y pasar las pruebas**

Run:

```bash
node --test tests/session-progress/snapshot-contract.test.mjs
```

Expected: PASS, 0 tests fallidos.

- [ ] **Step 3: Crear el caso sintético interoperable**

Crear `events.jsonl` con identidades ficticias que cubran: declaración, checkpoint, evidencia, `ready_for_review`, transición a `review`, replay lógico, conflicto concurrente, resolución y aceptación humana. Crear `snapshot.json` como resultado esperado y `README.md` con el orden causal explícito, las revisiones y la advertencia de que el ejemplo no prueba permisos reales.

- [ ] **Step 4: Probar replays y reconstrucción determinista**

Agregar al test una función local que lea el JSONL y compruebe:

- mismo `operationId` + mismo `eventRevision` + mismo JSON canónico: replay equivalente;
- mismo `operationId` con revisión o contenido distinto: conflicto de identidad;
- todas las referencias de `basisRefs`, `factRefs`, `conflictRef` y `acceptanceDecisionRef` existen;
- reordenar líneas sin relación causal no cambia el conjunto de eventos ni el snapshot esperado.

Run:

```bash
npm run test:session-progress
```

Expected: PASS, 0 tests fallidos.

- [ ] **Step 5: Commit**

```bash
git add contracts/session-progress/v1/snapshot.schema.json tests/session-progress/snapshot-contract.test.mjs docs/examples/session-progress
git commit -m "test: prueba snapshot reconciliado de Cellar"
```

### Task 4: Publicar el contrato sin afirmar almacenamiento

**Files:**
- Modify: `README.md`
- Modify: `contracts/session-progress/v1/README.md`

**Interfaces:**
- Consumes: contratos y caso sintético de Tasks 1–3.
- Produces: entrada pública estable, `CELLAR_SHA` integrado en la rama predeterminada y SHA-256 de los tres archivos que consumirá Solera.

- [ ] **Step 1: Enlazar el contrato desde Cellar**

Agregar al README raíz una sección de contratos implementados que enlace `contracts/session-progress/v1/README.md`, describa exactamente qué valida y separe: contrato ejecutable, ejemplo sintético y almacenamiento todavía no elegido.

- [ ] **Step 2: Documentar adopción y compatibilidad**

En el README del contrato, agregar cómo una instancia declara la versión adoptada, cómo fija la revisión Git de Cellar, cómo conserva eventos desconocidos sin aplicarlos y cómo migra solo mediante una decisión explícita. Prohibir que actualizar Cellar reinterprete historia de una instancia.

- [ ] **Step 3: Confirmar la documentación**

```bash
git add README.md contracts/session-progress/v1/README.md
git diff --cached --check
git diff --cached
.githooks/pre-commit
git commit -m "docs: publica adopción del contrato de progreso"
```

- [ ] **Step 4: Verificar la rama candidata**

Run:

```bash
npm ci
npm run test:session-progress
git diff origin/main...HEAD --check
git status --short
test -z "$(git status --porcelain)"
git rev-parse HEAD
```

Expected: el índice del paso anterior pasó la guardia de secretos, todas las pruebas pasan y el árbol está limpio. Registrar el SHA candidato para revisión.

- [ ] **Step 5: Entregar para revisión independiente**

La revisión intenta romper autoridad, límites de tamaño, timestamps, claves desconocidas, referencias inexistentes, snapshot parcial y replay. Resolver hallazgos bloqueantes y repetir la verificación sobre el candidato final. La integración requiere autorización propia.

- [ ] **Step 6: Verificar la revisión integrada antes de entregarla a Solera**

Tras la integración, usar el número del PR en `CELLAR_PR` y el SHA completo revisado en `REVIEWED_SHA`. Consultar el resultado de la integración, incluido un squash merge, y verificar su pertenencia a la rama predeterminada y el contenido exacto de los tres archivos.

```bash
set -euo pipefail
repo=denispaiva/cellar
default_branch=$(gh api "repos/$repo" --jq '.default_branch')
pr="repos/$repo/pulls/${CELLAR_PR:?}"
test "$(gh api "$pr" --jq '.base.ref')" = "$default_branch"
test "$(gh api "$pr" --jq '.head.sha')" = "${REVIEWED_SHA:?}"
CELLAR_SHA=$(gh api "$pr" --jq 'select(.merged == true) | .merge_commit_sha')
printf '%s\n' "$CELLAR_SHA" | grep -Ex '[0-9a-f]{40}'
git fetch origin "refs/heads/$default_branch"
git merge-base --is-ancestor "$CELLAR_SHA" FETCH_HEAD
for file in contracts/session-progress/v1/{event,snapshot}.schema.json tools/session-progress/load-contract.mjs; do
  git cat-file -e "$CELLAR_SHA:$file"
  git diff --exit-code "$REVIEWED_SHA" "$CELLAR_SHA" -- "$file"
  printf '%s ' "$file"
  git show "$CELLAR_SHA:$file" | shasum -a 256
done
printf 'CELLAR_SHA=%s\n' "$CELLAR_SHA"
```

Expected: solo si todas las comprobaciones pasan, entregar el SHA integrado y los tres hashes a Solera. Una diferencia exige revisar los archivos integrados antes de continuar. Ni la punta de la rama candidata ni una rama mutable sirven como procedencia.
