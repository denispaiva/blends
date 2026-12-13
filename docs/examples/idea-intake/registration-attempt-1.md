# Intento sintético interrumpido de registro

**Fixture: describe una falla inyectada; no escribe en un Cellar real.**

| Dato | Valor |
|---|---|
| `registrationOperationId` | `REGISTER-SYN-001` |
| `admissionKey` | `CELLAR-SYN-001/SUB-SYN-001` |
| `admissionDecisionRef` | `DECISION-SYN-001` |
| `executedBy` | `cellar-registrar-syn` |
| `attemptId` | `REGISTER-SYN-001-A1` |
| `statusObservedByCaller` | `unknown` |
| `faultInjectedAt` | después de confirmar la escritura y antes de entregar la respuesta |
| `interruptedAt` | `2026-12-13T10:31:00-03:00` |

## Estado conocido y estado del oráculo

Quien invocó solo sabe que envió una solicitud válida y no recibió respuesta;
no puede inferir si existe una iniciativa. El oráculo del fixture fija que la
escritura conceptual produjo `IDEA-SYN-001` antes de la interrupción. Esa
información sirve para evaluar la recuperación, pero no estaría disponible para
el llamador en una falla real.

## Recuperación esperada

Se consulta o reaplica `REGISTER-SYN-001` con el mismo `admissionKey`, decisión
y contenido. No se crea otra operación para «empezar de cero». Cellar devuelve
`IDEA-SYN-001`; cualquier intento equivalente observa la misma identidad.
