# Autorización sintética de envío al consejo

**Fixture: no autoriza llamadas, consumo o decisiones reales.**

| Dato | Valor |
|---|---|
| `sendAuthorizationRef` | `AUTH-SYN-001` |
| `submissionId` | `SUB-SYN-001` |
| `documentRevision` | `DOC-SYN-002` |
| `documentRef` | [`idea-r2.md`](idea-r2.md) |
| `humanReviewRef` | `REVIEW-SYN-002` |
| `authorizerRef` | `analysis-authorizer-syn` |
| `authorizedAt` | `2026-12-13T10:00:00-03:00` |
| `councilRunId` | `COUNCIL-SYN-001` |

## Pregunta autorizada

> ¿Qué evidencia y límites deberían exigirse antes de invertir en explorar una
> herramienta distinta de un registro manual para este taller?

## Límite

- Una operación lógica sobre `DOC-SYN-002`.
- Hasta dos intentos técnicos para completar el fixture.
- Cero llamadas externas y cero gasto real: las respuestas son material
  sintético de prueba.
- Si cambia materialmente el documento o la pregunta, se necesita otra
  autorización.

La autoridad verifica que `REVIEW-SYN-002` corresponde a `DOC-SYN-002`; no
reemplaza esa revisión humana ni la decisión posterior de ingreso.

## Qué no autoriza

No autoriza ingresar la propuesta, operar un Cellar, iniciar exploración,
construir, comprar, desplegar o tratar el reporte como evidencia externa.
