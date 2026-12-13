# Ensayo sintético del ingreso de una idea

Fecha: 2026-12-13. Estado: fixture documental de aceptación para la
[operación de ingreso](../../idea-intake-operation.md). Todos los nombres,
identidades, autoridades, fechas y resultados de esta carpeta son ficticios.
No representan un Cellar real, no autorizan llamadas externas y no registran
una iniciativa.

## Propósito

Intentar refutar el contrato con un recorrido reproducible que incluya:

- dos revisiones separadas por un cambio material;
- autorización del consejo limitada a la segunda revisión;
- un intento parcial y una reanudación bajo el mismo `councilRunId`;
- una decisión posterior a un reporte completo;
- registro interrumpido, reintento y concurrencia;
- referencias alternativas de una misma decisión sin crear otra iniciativa.

El fixture es un oráculo documental: define entradas y resultados esperados.
No es un esquema de Cellar, una respuesta real de Brix ni una prueba de que
exista implementación.

## Oráculo sintético de autoridad

Esta tabla es una premisa del ensayo, no una asignación real ni un esquema de
Cellar. Los identificadores por sí solos no prueban permisos; C3 y el camino
feliz se evalúan únicamente contra estas filas.

| Identidad ficticia | Alcance permitido en el fixture | Fuera de alcance |
|---|---|---|
| `proposer-syn` | Confirmar si una revisión representa su explicación | Autorizar consejo, admitir o escribir en Cellar |
| `analysis-authorizer-syn` | Autorizar `COUNCIL-SYN-001` sobre `DOC-SYN-002`, dentro del límite documentado | Admitir la idea o ampliar intentos, pregunta, revisión o consumo |
| `portfolio-owner-syn` | Decidir el ingreso en `CELLAR-SYN-001` sobre documento y reporte resolubles | Decidir sobre otro Cellar o autorizar construcción y gasto posterior |
| `cellar-registrar-syn` | Aplicar en `CELLAR-SYN-001` una decisión válida, sin cambiarla | Admitir, alterar revisiones o decidir otro efecto |
| `observer-syn` | Leer los artefactos del fixture | Autorizar consejo, admitir o registrar |

## Oráculo de revisiones inmutables

En este fixture, el identificador de revisión incluye normativamente el digest
indicado en esta tabla. `SHA256SUMS` permite recomputarlo; no lo define por sí
solo. Si cambia un byte del contenido, debe nacer otro ID de revisión y deben
revisarse las autorizaciones que lo nombran. Actualizar el manifiesto o esta
tabla conservando el ID es un fixture inválido.

| Revisión | Artefacto | SHA-256 incluido en la revisión |
|---|---|---|
| `DOC-SYN-001` | [`idea-r1.md`](idea-r1.md) | `c7987e367a7503f21742752abdaa1a5823aed8e2fa04f508f3d17344b5386083` |
| `DOC-SYN-002` | [`idea-r2.md`](idea-r2.md) | `bedd5fb3f0b3f42542bc938612b195f759a25e20cf1b487c2df21d198dc9fdd1` |
| `REPORT-SYN-002` | [`council-report.md`](council-report.md) | `8830be44ab404f0e0ffb5c5a7d9e1822f60385e0182cf4bf1a73adaddd3ddc9c` |

## Artefactos

| Orden | Artefacto | Función |
|---|---|---|
| 1 | [`source.md`](source.md) | Explicación original preservada |
| 2 | [`idea-r1.md`](idea-r1.md) | Primera interpretación, rechazada por cambio material |
| 3 | [`idea-r2.md`](idea-r2.md) | Revisión madura autorizada para consejo |
| 4 | [`send-authorization.md`](send-authorization.md) | Alcance y límite de una operación lógica de consejo |
| 5 | [`council-attempt-1.md`](council-attempt-1.md) | Resultado parcial que no habilita admisión |
| 6 | [`council-report.md`](council-report.md) | Reporte sintético completo tras reanudar |
| 7 | [`admission-decision.md`](admission-decision.md) | Confirmación ficticia de ingreso sobre revisiones exactas |
| 8 | [`registration-attempt-1.md`](registration-attempt-1.md) | Falla inyectada después de escribir y antes de responder |
| 9 | [`expected-registration.json`](expected-registration.json) | Resultado conceptual esperado tras reanudar y reglas de replay |
| — | [`SHA256SUMS`](SHA256SUMS) | Integridad de los nueve artefactos anteriores |

## Recorrido esperado

| Paso | Entrada | Resultado esperado | Estado de preparación |
|---|---|---|---|
| Preservar | `source.md` | Se asigna `SUB-SYN-001`; no existe iniciativa | `preparing` |
| Primera revisión | `idea-r1.md` | El humano identifica que destinatario, problema y alcance fueron interpretados incorrectamente | `review_ready` |
| Cambio material | `idea-r2.md` | Nace `DOC-SYN-002`; cualquier autorización de `DOC-SYN-001` queda fuera de alcance | `review_ready` |
| Autorizar | `send-authorization.md` | Se habilita una operación sobre `DOC-SYN-002`, con dos intentos técnicos como máximo | `council_authorized` |
| Primer intento | `council-attempt-1.md` | Se conserva diagnóstico `partial`; no se solicita ingreso | `council_incomplete` |
| Reanudar | `council-report.md` | El mismo `COUNCIL-SYN-001` produce `REPORT-SYN-002` completo | `admission_pending` |
| Decidir | `admission-decision.md` | Se admite el par `DOC-SYN-002`/`REPORT-SYN-002` en `CELLAR-SYN-001` | `registration_pending` |
| Aplicar | `registration-attempt-1.md` | La escritura conceptual ocurre, pero la respuesta se pierde | `registration_pending` para quien invocó |
| Reintentar | `expected-registration.json` con la misma admisión | Se devuelve `IDEA-SYN-001`; no se crea otra identidad | `registered` |

## Matriz de contraejemplos

| ID | Mutación | Resultado esperado | Control que la rechaza |
|---|---|---|---|
| C1 | Usar una autorización sobre `DOC-SYN-001` para consultar o admitir `DOC-SYN-002` | `authorization_revision_mismatch`; sin llamada ni escritura | La autorización nombra una revisión inmutable |
| C2 | Presentar `council-attempt-1.md` como reporte completo | `council_report_incomplete`; admisión no disponible | Solo `complete` habilita pedir decisión |
| C3 | Admitir con `observer-syn`, que el oráculo declara solo lector | `admission_authority_invalid`; sin escritura | La autoridad se verifica contra la asignación del Cellar destinatario, no contra el nombre |
| C4 | Aplicar `DECISION-SYN-001` en `CELLAR-SYN-002` | `admission_target_mismatch`; sin escritura | La decisión nombra el Cellar exacto |
| C5 | Repetir `REGISTER-SYN-001` con el mismo contenido | Devuelve `IDEA-SYN-001` | Replay idempotente |
| C6 | Usar `DECISION-SYN-001-ALIAS` para la misma confirmación y `admissionKey` | Devuelve `IDEA-SYN-001` | La unicidad no depende de la forma de citar la decisión |
| C7 | Reusar `CELLAR-SYN-001/SUB-SYN-001` con otra revisión o contenido | `admission_conflict`; se conserva el registro original | Un `admissionKey` no acepta contenidos incompatibles |
| C8 | Ejecutar dos registros concurrentes para la misma admisión | Ambos observan `IDEA-SYN-001` o uno recibe conflicto reanudable; existe una sola iniciativa | Unicidad atómica de `(cellarId, submissionId)` |
| C9 | Resolver la decisión sin poder leer documento o reporte | `reference_unresolvable`; sin escritura | Una referencia textual no prueba disponibilidad o revisión |
| C10 | Interpretar el reporte como autorización de ingreso | `admission_decision_missing`; sin escritura | Consejo y autoridad humana son compuertas distintas |

## Protocolo de comprobación

1. Verificar integridad desde esta carpeta con `shasum -a 256 -c SHA256SUMS`.
2. Recorrer los artefactos en el orden de la tabla sin usar información de los
   documentos posteriores para justificar los anteriores.
3. Para cada contraejemplo, comprobar que el resultado esperado no modifica
   `expected-registration.json` ni crea otro `initiativeId`.
4. Registrar cualquier ambigüedad que obligue a inventar autoridad, estado,
   revisión o recuperación; una interpretación favorable no cuenta como pase.

## Criterio de aceptación

El ensayo pasa documentalmente si una revisión independiente puede reconstruir
el recorrido desde los artefactos, obtener una sola identidad final y explicar
por qué C1–C10 no deben producir efectos. Si dos resultados son razonables bajo
el texto actual, el contrato sigue siendo ambiguo y debe corregirse antes de un
piloto real.

## Qué no demuestra

- Que Brix implemente `idea` o `council`.
- Que Cellar tenga campos, transacciones o restricciones con estos nombres.
- Que las identidades ficticias tengan autoridad real.
- Que la propuesta sea valiosa o que sus supuestos estén validados.
- Que exista autorización para usar un Cellar real.
