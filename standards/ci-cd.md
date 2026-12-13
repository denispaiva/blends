# Integración y despliegue — estándar actual

Fecha de consolidación: 2026-12-12. Estado: regla mínima del método con
inventario de implementación local. El tren, la cola, la biblioteca reutilizable
y los validadores del precursor se conservan únicamente como
[antecedente](ci-cd-precursor.md); no están disponibles en este
repositorio.

## Principio

Una regla documentada expresa una obligación o una intención. Solo un control
ejecutable, corrido sobre el objeto correcto y con resultado verificable,
permite afirmar la garantía que ese control cubre. La ausencia, omisión o fallo
operativo de una comprobación no se interpreta como resultado limpio.

Cada repositorio consumidor declara su estrategia de verificación, integración
y despliegue según stack, riesgo y políticas adoptadas. Blends define el método;
no presume que una instancia instaló workflows, hooks o protecciones por citar
este estándar.

## Inventario local comprobado

| Control versionado | Disparador | Cobertura que permite afirmar | Límite |
|---|---|---|---|
| [`.github/workflows/secrets.yml`](../.github/workflows/secrets.yml) | `push` y `pull_request` cuando GitHub ejecuta la corrida | Escaneo del historial del checkout con Betterleaks fijado y fallo cerrado ante hallazgo o error operativo | No demuestra reglas de protección, ejecución exitosa de una corrida concreta ni otras capas de CI |
| [`.githooks/pre-commit`](../.githooks/pre-commit) | Commit local en un clon que tenga `core.hooksPath=.githooks` y Betterleaks disponible | Escaneo del contenido preparado antes del commit | Versionar el hook no demuestra que cada clon lo haya configurado; no cubre commits creados omitiéndolo |

No hay en este repositorio:

- workflow reutilizable `ci-node.yml`;
- hook previo al push;
- `verify`, validadores de gobierno o comprobación de alcance;
- cola, tren o tablero de integración;
- automatización de despliegue.

Por lo tanto, no se afirma que Blends tenga lint, pruebas, build, validación de
esquemas, integración por tren o CD. Los cuatro JSON presentes se pueden
parsear o validar en una revisión concreta, pero este repositorio no trae un
gate continuo que lo haga.

## Reglas para afirmar cobertura

Una adopción documenta por cada control:

1. consumidor y riesgo que protege;
2. objeto que inspecciona y condición que lo dispara;
3. implementación y versión fijada;
4. comportamiento ante ausencia, configuración inválida y fallo operativo;
5. evidencia de una corrida sobre la revisión evaluada;
6. contraejemplo buscado y límite de la garantía;
7. recuperación, compatibilidad y retiro.

Un control que no puede encontrar su objeto debe fallar o informar que la
cobertura es indeterminada; nunca aprobar en silencio. Las verificaciones no se
debilitan para obtener un resultado favorable.

## Integración

La estrategia concreta de integración pertenece al repositorio consumidor y
debe respetar su autoridad. Abrir un PR, obtener CI verde y recomendar merge no
autorizan por sí mismos el merge. Un repositorio que exija PR, revisión
independiente o protección de rama debe verificar esos controles en la
plataforma donde operan.

Blends no adopta en este corte una cola o un tren nuevos. Portar la maquinaria
histórica requiere consumidor identificado, presupuesto, contratos, manejo de
estados parciales y una decisión explícita; su existencia anterior no satisface
esas condiciones.

## Despliegue

Este repositorio no despliega. Para un consumidor, un despliegue es una
operación separada de la verificación y exige identidad de artefacto,
autorización, credenciales acotadas, entorno, recuperación y evidencia. Estimar
o verificar un cambio no autoriza publicarlo.

## Aceptación

Una descripción de CI/CD cumple este estándar si permite responder sin recurrir
a supuestos:

- qué control existe realmente y dónde;
- qué revisión, archivos e historia cubre;
- qué condición lo ejecuta y qué ocurre si no puede ejecutarse;
- qué clase de defecto se comprobó que detecta y qué queda fuera;
- quién puede integrar o desplegar y sobre qué objeto;
- cómo se recupera una ejecución parcial o fallida.

El [antecedente del precursor](ci-cd-precursor.md) puede aportar casos y
mediciones a una adopción futura, pero no reemplaza estas respuestas.
