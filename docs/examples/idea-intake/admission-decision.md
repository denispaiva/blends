# Decisión sintética de ingreso

**Fixture: no expresa una decisión ni autoridad reales.**

| Dato | Valor |
|---|---|
| `admissionDecisionRef` | `DECISION-SYN-001` |
| `decision` | `admit` |
| `decidedBy` | `portfolio-owner-syn` |
| `decidedAt` | `2026-12-13T10:30:00-03:00` |
| `cellarId` | `CELLAR-SYN-001` |
| `submissionId` | `SUB-SYN-001` |
| `admissionKey` | `CELLAR-SYN-001/SUB-SYN-001` |
| `documentRevision` | `DOC-SYN-002` |
| `documentRef` | [`idea-r2.md`](idea-r2.md) |
| `councilReportRevision` | `REPORT-SYN-002` |
| `councilReportRef` | [`council-report.md`](council-report.md) |

## Decisión del fixture

Se admite la propuesta sintética como idea `registered` exclusivamente para
comprobar la aplicación documental del contrato. La decisión refiere al
documento y reporte indicados; no se transfiere a `DOC-SYN-001`, a un reporte
parcial o a otro Cellar.

## Fundamento

El caso permite conservar preguntas y preparar una solicitud futura de
exploración sin fingir que los supuestos están respondidos. La admisión no se
basa en una recomendación favorable del consejo: en el fixture, la autoridad
elige registrar la pregunta con sus límites visibles.

## Alcance

Autoriza una aplicación idempotente bajo
`admissionKey=CELLAR-SYN-001/SUB-SYN-001` y la asignación o confirmación de un
solo `initiativeId`.

## Qué no decide

No autoriza arquitectura, FinOps, exploración, uso de datos personales,
construcción, repositorio, compra, despliegue o graduación. No otorga autoridad
real a las identidades ficticias de esta carpeta.
