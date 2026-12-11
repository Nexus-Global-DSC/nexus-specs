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


## Reglas de negocio
- Solo pueden reversarse operaciones en estado `SETTLED` dentro de la ventana operativa permitida.
- Toda reversión genera un asiento compensatorio por el mismo monto y conserva el vínculo con la operación original (`TX-9001`).
- Una operación ya reversada (`REVERSED`) no admite una segunda reversión.

## Fuera de alcance
- Reversiones parciales o cambio de moneda en la operación original.
- Reembolsos en efectivo por ventanilla o conciliación manual fuera del flujo registrado.
- Rediseño de pantallas o selección de motores de base de datos.

## Preguntas abiertas
- ¿Cuál es el plazo máximo en horas o días para solicitar la reversión de una operación liquidada?
- ¿Qué roles requieren doble aprobación antes de confirmar una reversión de alto monto?
- ¿Cómo debe notificarse el resultado al sistema de conciliación cuando el evento queda en reintento?
- ¿ quéhace que una transacción se deba reversar?
- ¿Se requiere una autorización  (y de quién) para hacer una reversión)?
