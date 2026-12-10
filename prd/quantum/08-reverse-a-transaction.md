# PRD 08 · Reversar una operación (RF-020 · RF-021)

## Problema

Los usuarios y comerciales necesitan poder anular o reversar transacciones fallidas, duplicadas o erróneas  de forma segura y consistente,
garantizando la consistencia del saldo y auditoria en Quantum Orbit.

## Usuarios
-Cliente final (usuario de cuenta)
-Operador de soporte técnico / Analista de  operaciones
-Sistema automatizado de conciliación

## Historias de usuario
-HU-01: Solicitar reversión de operación desde canal digital
-HU-02: Procesamiento y validación automática de la reversión
-HU-03: Registro de auditoria y notificación de estado de reversión

## Criterios de aceptación

### Camino principal
- **Dado** una operación completada con ID `TX-9001` por un monto de `150.00` en estado `SETTLED`
- **Cuando** se solicita su reversión por duplicidad con motivo `DUPLICATE_CHARGE`
- **Entonces** la operación pasa a estado `REVERSED`, se registra un asiento compensatorio de `150.00` y queda un evento de auditoría vinculado a `TX-9001`

### Escenarios de falla
- **Operación ya reversada:** **Dado** la operación `TX-9001` ya en estado `REVERSED`, **cuando** se solicita una segunda reversión, **entonces** se rechaza la solicitud sin crear un segundo asiento compensatorio.
- **Operación inexistente:** **Dado** el ID `TX-9999` inexistente, **cuando** se solicita su reversión, **entonces** se rechaza la solicitud y no se altera ningún saldo ni registro contable.
