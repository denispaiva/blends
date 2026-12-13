# Session Progress Boundary Reconciliation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reconciliar la documentación pública de progreso de sesiones con la frontera aprobada: Blends conserva el método, Cellar conserva semántica y gates sin recibir código, y Solera prepara privadamente el primer adaptador.

**Architecture:** Una enmienda aprobada corrige solo la localización ejecutable del diseño original. Los dos planes que suponían un contrato JSON público de Cellar se conservan como antecedentes, pero quedan marcados inequívocamente como reemplazados y no ejecutables. La tabla de estado enlaza la frontera vigente sin afirmar que los gates estén cerrados o que exista un control.

**Tech Stack:** Markdown, enlaces relativos, Git y utilidades POSIX disponibles en macOS (`grep`, `find`).

**Spec:** `docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md`

## Global Constraints

- No modificar Cellar, Solera, Brix ni datos privados desde este plan.
- Conservar el estándar público `0.1.0`, su techo automático en `review` y la separación entre claim, evidencia, transición y aceptación.
- La enmienda reemplaza la suposición de propiedad ejecutable; no borra el razonamiento semántico ni la aprobación histórica del diseño original.
- Cellar no recibe por este piloto JSON Schema, CLI, backend, protocolo, esquema de eventos ni paquete ejecutable.
- Los planes reemplazados permanecen versionados como antecedentes y deben decir `SUPERSEDED` y `DO NOT EXECUTE` antes de cualquier instrucción operativa.
- La aprobación de la enmienda habilita planificación y preparación de una carta privada; no cierra `H-01` a `H-04` ni `T-01` a `T-02`, no activa un piloto y no autoriza código, datos reales, publicación o gasto.
- Solera solo puede evaluar escritura de `workStatus` para una tarea si una revisión posterior de su carta lo autoriza expresamente; en caso contrario, el único modo permitido es sombra.
- No publicar tarea, identidad, bindings, almacenamiento, presupuesto ni otra información privada de Solera.
- Brix permanece sin cambios hasta demostrar un segundo consumidor de la misma operación.
- Preparar rutas explícitas, revisar el diff staged y no usar `git add -A`.

## Review Focus

- Un lector no debe poder iniciar el antiguo plan de Cellar creyéndolo vigente; Task 1 comprueba el aviso antes del bloque de ejecución.
- El antiguo plan de Solera no debe conservar como prerrequisito un contrato ejecutable de Cellar; Task 1 declara reemplazada esa arquitectura completa.
- El diseño original debe conservar su semántica aprobada y enlazar la enmienda sin afirmar que Cellar publicará eventos; Task 2 comprueba esa frontera.
- La tabla de estado no debe presentar gates cerrados, piloto activo ni control implementado; Task 2 comprueba términos positivos y negaciones explícitas.
- El diff público no debe contener identificadores ni decisiones privadas de Solera; Task 3 inspecciona el alcance y ejecuta la guardia de secretos.

---

### Task 1: Marcar los planes ejecutables reemplazados

**Files:**
- Modify: `docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md`
- Modify: `docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md`

**Interfaces:**
- Consumes: la enmienda aprobada y Cellar `f28018f` como evidencia de que la suposición ejecutable quedó invalidada.
- Produces: dos antecedentes inequívocos que conservan trazabilidad pero no pueden confundirse con instrucciones vigentes.

- [ ] **Step 1: Anteponer el estado al plan de Cellar**

Inmediatamente después del título, agregar un bloque visible con los tokens exactos `SUPERSEDED` y `DO NOT EXECUTE`. Explicar que Cellar `f28018f` seleccionó contratos semánticos independientes del almacenamiento y bloqueó schema, CLI, protocolo y backend hasta resolver sus gates. Enlazar la enmienda y este plan de reconciliación. No reescribir ni borrar las instrucciones históricas posteriores.

- [ ] **Step 2: Anteponer el estado al plan de Solera**

Agregar el mismo bloqueo antes de la cabecera para trabajadores. Declarar que su dependencia de un contrato Cellar `1.0.0`, comentarios firmados y arquitectura ejecutable quedó reemplazada. Enlazar la enmienda y señalar que el sucesor es una carta privada sin código; no describir su tarea, identidades o tecnología.

- [ ] **Step 3: Comprobar que ambos avisos preceden a cualquier ejecución**

Run:

```bash
for file in \
  docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md \
  docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md
do
  head -n 14 "$file" | grep -F 'SUPERSEDED'
  head -n 14 "$file" | grep -F 'DO NOT EXECUTE'
  head -n 14 "$file" | grep -F 'session-progress-private-adapter-boundary-design.md'
done
```

Expected: las seis búsquedas encuentran el bloqueo y salen con `0`; ningún comando operativo aparece antes del aviso.

- [ ] **Step 4: Commit de los antecedentes**

```bash
git add -- \
  docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md \
  docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md
git diff --cached
git commit -m "docs: retire obsolete session progress plans" -- \
  docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md \
  docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md
```

### Task 2: Publicar la frontera vigente en el mapa del método

**Files:**
- Modify: `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md`
- Modify: `docs/method-status.md`

**Interfaces:**
- Consumes: el diseño original, la enmienda aprobada y el estándar `0.1.0` sin cambiar su semántica.
- Produces: una cadena pública de precedencia: estándar → razonamiento original → enmienda de localización, con estado y límites verificables.

- [ ] **Step 1: Agregar una nota de localización al diseño original**

Después del párrafo de estado inicial, agregar un bloque `Enmienda de localización ejecutable` que enlace `2026-12-13-session-progress-private-adapter-boundary-design.md`. Declarar:

- continúan vigentes el vocabulario, el techo en `review`, las reglas de conflictos, recuperación y presentación;
- queda reemplazada la suposición de que Cellar publicaría para este piloto un contrato de eventos, JSON Schema o validador;
- la enmienda no cierra gates ni autoriza implementación o activación.

No cambiar la decisión histórica ni presentar la corrección como retroactiva.

- [ ] **Step 2: Actualizar `docs/method-status.md`**

En `Progreso de sesiones`, ajustar el alcance del diseño original para indicar que la enmienda conserva su semántica y reemplaza su localización ejecutable. Agregar una fila para la enmienda con estado `Diseño aprobado` y este alcance: habilita preparar el charter privado de Solera; Cellar no recibe código; los gates siguen abiertos y no hay piloto activo ni control ejecutable.

Mantener la frase que niega que la existencia del estándar pruebe emisión o reconciliación reales.

- [ ] **Step 3: Verificar precedencia y afirmaciones negativas**

Run:

```bash
grep -F 'Enmienda de localización ejecutable' docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md
grep -F 'session-progress-private-adapter-boundary-design.md' \
  docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md \
  docs/method-status.md
grep -F 'Cellar no recibe código' docs/method-status.md
grep -F 'gates siguen abiertos' docs/method-status.md
grep -F 'no hay piloto activo' docs/method-status.md
grep -F 'no demuestra' docs/method-status.md | grep -E '(emit|reconcil)'
```

Expected: todas las comprobaciones salen con `0`; el texto distingue aprobación documental de implementación.

- [ ] **Step 4: Commit del mapa público**

```bash
git add -- \
  docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md \
  docs/method-status.md
git diff --cached
git commit -m "docs: reconcile session progress ownership" -- \
  docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md \
  docs/method-status.md
```

### Task 3: Verificar y entregar la reconciliación pública

**Files:**
- Verify: `docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md`
- Verify: `docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md`
- Verify: `docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md`
- Verify: `docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md`
- Verify: `docs/method-status.md`

**Interfaces:**
- Consumes: Tasks 1 y 2.
- Produces: una revisión pública que Solera puede citar por SHA integrado sin confundirla con contrato ejecutable o gate aprobado.

- [ ] **Step 1: Buscar contradicciones ejecutables residuales**

Revisar todas las coincidencias de `Cellar`, `contrato`, `schema`, `CLI`, `backend`, `1.0.0`, `activo`, `vigente` e `implementado` en los cinco archivos. Las instrucciones históricas pueden conservar esos términos solo detrás del aviso `SUPERSEDED / DO NOT EXECUTE`; las fuentes vigentes deben negar que existan o estén autorizadas.

Run:

```bash
grep -nE 'Cellar|contrato|schema|CLI|backend|1\.0\.0|activo|vigente|implementado' \
  docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md \
  docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md \
  docs/superpowers/plans/2026-12-13-session-progress-cellar-contract.md \
  docs/superpowers/plans/2026-12-13-session-progress-solera-pilot.md \
  docs/method-status.md
```

Expected: cada afirmación ejecutable del plan antiguo queda subordinada al aviso de reemplazo; no queda una afirmación positiva vigente de activación.

- [ ] **Step 2: Revisar límites públicos y enlaces**

Run:

```bash
git diff origin/main...HEAD --check
test -f docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md
test -f docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md
test -f standards/session-progress-reconciliation.md
if git diff origin/main...HEAD -- \
  docs/superpowers/specs/2026-12-13-session-progress-private-adapter-boundary-design.md \
  docs/superpowers/specs/2026-12-13-session-progress-reconciliation-design.md \
  docs/method-status.md | \
  grep -E '(sessionActor|reportActors|acceptanceActors|projectNumber|ACTIONS_OVERAGE|/Users/)'; then exit 1; fi
.githooks/pre-commit
```

Expected: diff sin errores, enlaces locales presentes, ninguna coincidencia privada y `no leaks found`.

- [ ] **Step 3: Revisión independiente y PR**

Solicitar una revisión sobre la revisión final que intente encontrar: un camino que todavía ordene ejecutar el plan Cellar, cierre implícito de gates, escritura de Solera habilitada por defecto, afirmación de conformidad `E1` o filtración privada. Resolver hallazgos bloqueantes antes de abrir el PR.

El cuerpo del PR debe declarar: corrección documental de frontera; no modifica Cellar, Solera o Brix; no cierra gates; no activa piloto; no autoriza código, publicación, gasto ni escrituras reales.
