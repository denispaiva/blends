# Gestión de secretos — estándar actual

Fecha de consolidación: 2026-12-12. Estado: regla del método con implementación
local parcial. El procedimiento completo del sistema anterior se conserva como
[antecedente](secrets-precursor.md); no activa hooks, workflows, credenciales o
servicios en este repositorio.

## Principio

Preferir identidad efímera a clave almacenada. Cuando una credencial sea
inevitable, se limita por consumidor, entorno, alcance y tiempo; nunca se
incluye en repositorio, documentación, logs o conversaciones. Un secreto que
llegó a una historia publicada se considera comprometido y se rota: borrarlo de
la revisión actual no lo retira de commits anteriores.

La existencia de una política no demuestra cobertura. Cada repositorio declara
los puntos donde escanea, verifica que están activos en el entorno de la
operación y mantiene visibles los huecos restantes.

## Jerarquía

En orden de preferencia:

1. identidad federada o credencial efímera;
2. almacén administrado con acceso por identidad para secretos de runtime;
3. propiedades protegidas del entorno de ejecución;
4. archivo local ignorado, limitado a desarrollo y acompañado por un ejemplo
   sin valores reales;
5. gestor de contraseñas para secretos introducidos por una persona.

Descargar una clave persistente exige demostrar que las alternativas anteriores
no sirven y registrar ubicación fuera del repositorio, responsable, rotación y
fecha de baja. Estimar que un proveedor «probablemente» restringe la clave no
reemplaza comprobar sus permisos.

## Controles versionados en Blends

| Punto | Implementación presente | Cobertura | Límite |
|---|---|---|---|
| Antes del commit | [`.githooks/pre-commit`](../.githooks/pre-commit) | Betterleaks 2.0.0-rc.1 sobre el contenido preparado, con fallo cerrado ante hallazgo, versión ausente o error | Requiere `core.hooksPath=.githooks`; se puede omitir con `--no-verify` y no cubre commits producidos en otro clon |
| Push y pull request en GitHub | [`.github/workflows/secrets.yml`](../.github/workflows/secrets.yml) | Betterleaks sobre la historia completa del checkout cuando GitHub ejecuta la corrida | No es un hook local, no impide publicar antes del resultado y este archivo no demuestra protección de rama |

No existe `.githooks/pre-push` en este repositorio. Por eso Blends no afirma
tener una compuerta local previa al push ni cumplir el antiguo esquema de dos
hooks. El workflow remoto reduce otros huecos, pero no es equivalente: ocurre
después de publicar y depende de que la plataforma lo ejecute.

## Configuración y exclusiones

La compuerta local y el workflow usan [`.betterleaks.toml`](../.betterleaks.toml)
y fijan Betterleaks 2.0.0-rc.1. Cambiar herramienta, versión, configuración o
exclusiones es un cambio de política de seguridad y requiere revisión
proporcional. Una exclusión conserva huella y justificación; no incluye el valor
secreto en claro.

Una configuración o ignore leídos desde el árbol de trabajo pueden cambiar la
cobertura de la misma revisión que los modifica. Por eso un resultado limpio no
autoriza por sí solo esos cambios: se revisan también las reglas que decidieron
qué buscar y qué omitir.

## Respuesta a un hallazgo

1. Detener la publicación o integración que todavía pueda frenarse.
2. Identificar el proveedor, alcance y revisiones expuestas sin copiar el valor
   a otro canal.
3. Revocar o rotar la credencial en su fuente de autoridad.
4. Corregir el almacenamiento y el mecanismo de entrega.
5. Evaluar la historia publicada y las acciones de recuperación con autoridad
   explícita; reescribir historia es una operación separada y material.
6. Conservar evidencia redactada del hallazgo, respuesta y límite de la
   verificación.

Un falso positivo se resuelve con una excepción mínima y revisable. Desactivar
el control completo, aceptar un error operativo como limpio o debilitarlo para
obtener verde no son correcciones.

## Aceptación

Antes de afirmar que un repositorio tiene guardia de secretos se comprueba:

- qué puntos de commit, publicación e integración están cubiertos realmente;
- que cada control falla como se documentó ante un hallazgo sintético y ante
  herramienta o configuración ausente;
- que las exclusiones no permiten autoaprobar un secreto en la misma revisión;
- qué historia inspecciona y qué huecos permanecen;
- cómo se rota y recupera una credencial real sin exponerla de nuevo.

En Blends, la cobertura demostrable se limita al hook previo al commit cuando
está configurado y al workflow remoto cuando se ejecuta. El
[antecedente](secrets-precursor.md) puede aportar casos para una evolución, pero
no amplía esa garantía.
