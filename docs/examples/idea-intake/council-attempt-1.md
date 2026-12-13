# Intento sintético parcial del consejo

**Fixture: no es una ejecución real ni un reporte completo.**

| Dato | Valor |
|---|---|
| `councilRunId` | `COUNCIL-SYN-001` |
| `attemptId` | `COUNCIL-SYN-001-A1` |
| `attemptNumber` | `1` |
| `status` | `partial` |
| `documentRevision` | `DOC-SYN-002` |
| `sendAuthorizationRef` | `AUTH-SYN-001` |
| `startedAt` | `2026-12-13T10:05:00-03:00` |
| `interruptedAt` | `2026-12-13T10:06:00-03:00` |

## Resultado disponible

Se obtuvieron dos perspectivas sintéticas incompletas:

- simplicidad: probar primero el registro manual;
- operación: medir cumplimiento y tiempo de carga.

Falta la perspectiva sobre privacidad y autoridad. No se produjo síntesis, no
se evaluaron contradicciones y no existe `councilReportRevision` completo.

## Diagnóstico y recuperación

La interrupción se conserva como `council_incomplete`. Para reanudar se usa el
mismo `councilRunId`, se crea otro `attemptId` y se respeta el límite total de
dos intentos. Este archivo no se sobrescribe ni habilita pedir admisión.
