# Session Progress Blends Method Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Adoptar en Blends el método aprobado para reportes de sesión, reconciliación de progreso y presentación derivada del portfolio.

**Architecture:** El diseño aprobado se convierte en un estándar breve y versionado, mientras el documento de diseño conserva el razonamiento y los casos límite. Blends define semántica, autoridad y presentación; no incorpora contratos ejecutables, datos de Solera ni un reconciliador.

**Tech Stack:** Markdown, enlaces relativos, Git y utilidades POSIX disponibles en macOS (`grep`, `find`).

**Spec:** `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md`

## Global Constraints

- Una sesión puede llevar trabajo automáticamente, como máximo, a `review`; nunca a `accepted`.
- Los claims de sesión, la evidencia observada, las transiciones y la aceptación son hechos distintos.
- Cellar conserva el estado canónico y publica contratos e instantáneas; Blends no mantiene otra copia editable.
- Solera es el primer consumidor privado; ningún dato, identidad o binding concreto suyo entra en el estándar público.
- Brix no recibe una capacidad reusable hasta que exista un segundo consumidor de la misma operación.
- La vista HTML es derivada, fechada y de solo lectura; editarla no modifica el portfolio.
- Este plan no activa el piloto ni autoriza merges, deploys, gasto o cambios de configuración en otros repositorios.

## Review Focus

- Una redacción ambigua no puede convertir `completed` en `accepted`; Task 1 lo comprueba con búsquedas explícitas.
- El estándar no puede asignar a Blends la custodia del estado o los contratos de Cellar; Tasks 1 y 2 lo comprueban.
- Las correcciones tardías no pueden producir rollback silencioso ni “último gana”; Task 1 lo comprueba.
- La tabla de estado no puede presentar el estándar como control implementado; Task 2 lo comprueba.
- Ningún ejemplo público puede copiar datos privados del piloto; Task 2 revisa el diff completo y el hook de secretos.

---

### Task 1: Publicar el estándar del método

**Files:**
- Create: `standards/session-progress-reconciliation.md`

**Interfaces:**
- Consumes: decisiones, vocabulario, invariantes y escenarios del diseño aprobado.
- Produces: estándar público `0.1.0` que los contratos de Cellar y adaptadores de instancia pueden adoptar por versión.

- [ ] **Step 1: Crear el estándar con alcance y autoridad cerrados**

Crear `standards/session-progress-reconciliation.md` con versión `0.1.0` y estas secciones: alcance y estado; vocabulario; responsabilidades; emisión de reportes; reconciliación; estados y autoridad; conflictos y correcciones; instantánea y presentación; recuperación; adopción y retiro.

Fijar estos valores exactos:

- claims de sesión: `active`, `blocked`, `ready_for_review`;
- estados visibles mínimos: `planned`, `active`, `blocked`, `review`, `accepted`;
- techo automático: `review`;
- `accepted` y reapertura posterior a aceptación: solo `AcceptanceDecision` de autoridad válida;
- reportes no relacionados causalmente: concurrentes, aunque sus timestamps difieran;
- resolución de incompatibilidades: `ConflictResolution`, nunca orden de llegada;
- evidencia sobre otra `workRevision`: no aplicable sin equivalencia o decisión explícita;
- vista: `ReconciledSnapshot` de solo lectura con corte, fuentes, cobertura, warnings y conflictos.

Enlazar el diseño como fuente de razonamiento. No copiar el contrato lógico completo ni elegir almacenamiento.

- [ ] **Step 2: Comprobar los invariantes de autoridad y recuperación**

Run:

```bash
grep -F 'Versión 0.1.0' standards/session-progress-reconciliation.md
grep -F 'como máximo' standards/session-progress-reconciliation.md | grep -F '`review`'
grep -F '`accepted`' standards/session-progress-reconciliation.md | grep -F 'AcceptanceDecision'
grep -F 'último gana' standards/session-progress-reconciliation.md
grep -F 'workRevision' standards/session-progress-reconciliation.md
grep -F 'ReconciledSnapshot' standards/session-progress-reconciliation.md
```

Expected: las seis comprobaciones devuelven al menos una línea y exit `0`.

- [ ] **Step 3: Comprobar que el estándar no se apropia de datos ni implementación**

Run:

```bash
grep -F 'Cellar' standards/session-progress-reconciliation.md | grep -F 'canónic'
grep -F 'Solera' standards/session-progress-reconciliation.md | grep -F 'privad'
! grep -E '(projectNumber|sessionActor|reportActors|acceptanceActors|[[:alnum:]_-]+-bot|ACTIONS_OVERAGE)' standards/session-progress-reconciliation.md
```

Expected: las dos búsquedas positivas encuentran la frontera y la búsqueda negativa devuelve exit `0`. Las comprobaciones con identidades concretas quedan en la instancia privada.

- [ ] **Step 4: Commit**

```bash
git add standards/session-progress-reconciliation.md
git commit -m "docs: adopta método de progreso de sesiones"
```

### Task 2: Incorporar el estándar al mapa público de Blends

**Files:**
- Modify: `README.md`
- Modify: `docs/method-status.md`

**Interfaces:**
- Consumes: el estándar `0.1.0` de Task 1.
- Produces: descubribilidad desde el README y una declaración honesta de que la regla está acordada pero su control ejecutable vive fuera de Blends.

- [ ] **Step 1: Agregar el estándar al README**

Agregar una fila a `Estándares del método` que enlace `standards/session-progress-reconciliation.md` y lo describa como reportes, reconciliación, techo de autoridad y vistas derivadas. En `Fuentes de trabajo y dependencias`, agregar una fila que indique que el contrato ejecutable pertenece a Cellar y que el primer adaptador se valida en Solera.

- [ ] **Step 2: Registrar el estado sin afirmar implementación**

Agregar a `docs/method-status.md` una sección `Progreso de sesiones` con dos filas:

- estándar: `Regla acordada`, alcance semántico y de autoridad;
- diseño: `Diseño aprobado`, base para contratos y piloto, sin control ejecutable en Blends.

Agregar una frase explícita: la existencia del estándar no demuestra que una sesión, Cellar o Solera emitan o reconcilien eventos.

- [ ] **Step 3: Verificar enlaces, estados y ausencia de afirmaciones falsas**

Run:

```bash
test -f standards/session-progress-reconciliation.md
grep -F '[session-progress-reconciliation](standards/session-progress-reconciliation.md)' README.md
grep -F 'Regla acordada' docs/method-status.md | grep -F 'session-progress-reconciliation'
grep -F 'Diseño aprobado' docs/method-status.md
grep -F 'no demuestra' docs/method-status.md | grep -E '(emit|reconcil)'
git diff --check
```

Expected: todas las comprobaciones devuelven exit `0`.

- [ ] **Step 4: Ejecutar la guardia de secretos y revisar el alcance**

Run:

```bash
git diff -- README.md docs/method-status.md standards/session-progress-reconciliation.md
.githooks/pre-commit
```

Expected: el diff contiene solo método y enlaces públicos; Betterleaks informa `no leaks found`.

- [ ] **Step 5: Commit**

```bash
git add README.md docs/method-status.md
git commit -m "docs: registra método de progreso de sesiones"
```

### Task 3: Verificar el entregable público antes del contrato

**Files:**
- Verify only: `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md`
- Verify only: `standards/session-progress-reconciliation.md`
- Verify only: `README.md`
- Verify only: `docs/method-status.md`

**Interfaces:**
- Consumes: Tasks 1 y 2.
- Produces: revisión pública estable que el plan de Cellar puede citar sin tratarla como implementación.

- [ ] **Step 1: Comprobar cobertura contra el diseño**

Releer en paralelo las secciones `Objetivos`, `Antiobjetivos`, `Reparto de responsabilidades`, `Estados y techo automático`, `Recuperación y casos límite` y `Compatibilidad, adopción y retiro`. Registrar como hallazgo cualquier regla material ausente o contradictoria en el estándar; corregirla antes de continuar.

- [ ] **Step 2: Ejecutar la verificación final**

Run:

```bash
git diff origin/main...HEAD --check
git status --short
.githooks/pre-commit
```

Expected: diff sin errores, árbol limpio y `no leaks found`.

- [ ] **Step 3: Entregar para revisión independiente**

Solicitar una revisión que intente demostrar: aceptación automática, doble fuente editable, rollback silencioso, generalización prematura a Brix o filtración de datos de Solera. No abrir el plan de Cellar como aprobado hasta resolver hallazgos bloqueantes.
