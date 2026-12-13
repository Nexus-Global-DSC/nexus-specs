# PRD 08 · Reversar una operación (RF-020 · RF-021)

| Campo | Valor |
| --- | --- |
| Equipo · squad · célula | Quantum · Orbit |
| Autores | Edison Alberto Noreña, Helga Duarte |
| Estado | Borrador |
| Caso de uso | CU-08 Reversar una operación |
| Requerimientos | RF-020, RF-021 |
| Reglas de negocio | RN01–RN14 |
| Criterios del cliente | CA-01, CA-02 |

## Problema

Los usuarios y comerciales necesitan poder anular o reversar transacciones fallidas, duplicadas o erróneas  de forma segura y consistente,
garantizando la consistencia del saldo y auditoria en Quantum Orbit.

## Usuarios

- Cliente final (usuario de cuenta)
- Operador de soporte técnico / Analista de operaciones
- Sistema automatizado de conciliación

### Usuarios y actores involucrados

Es importante diferenciar entre los usuarios que interactúan directamente con el sistema y los actores que participan en el proceso bancario.

| Usuario / actor | Responsabilidad |
| --- | --- |
| Cliente (ordenante) | Solicita la reversión de una transacción. |
| Asesor de servicio al cliente | Recibe la solicitud, valida información y registra el caso. |
| Analista de operaciones bancarias | Investiga la transacción y determina si procede la reversión. |
| Analista de fraude | Investiga operaciones posiblemente fraudulentas. |
| Supervisor o funcionario autorizado | Aprueba las reversiones que requieren autorización. |
| Sistema bancario (Core Banking) | Consulta las transacciones, valida saldos y registra los movimientos financieros. |
| Sistema de pagos / entidad intermediaria | Gestiona las solicitudes que requieren interacción con otros participantes del sistema financiero. |
| Auditor interno | Consulta la trazabilidad y verifica el cumplimiento de los controles. |

### Clasificación de usuarios

- **Usuario primario:** cliente que solicita la reversión.
- **Usuarios operativos:** asesor, analista de operaciones y analista de fraude.
- **Usuario autorizador:** supervisor o funcionario con permisos especiales.
- **Sistemas externos e internos:** Core Banking, sistema de pagos y plataformas de gestión de reclamaciones.
- **Usuario de control:** auditor.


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
- Las reglas de negocio determinan las condiciones que deben cumplirse para que el banco autorice, rechace o gestione una reversión.
- RN01 Toda solicitud debe estar asociada a una transacción bancaria previamente registrada.
- RN02 La transacción debe identificarse mediante un código único o número de referencia.
- RN03 Solo se podrán reversar transacciones cuyo estado permita esta operación (`SETTLED` dentro de la ventana operativa permitida), según el tipo de transacción y las reglas del sistema de pagos.
- RN04 El solicitante debe estar autenticado y autorizado para realizar la solicitud.
- RN05 El solicitante debe ser titular de la cuenta o estar debidamente autorizado.
- RN06 La solicitud debe incluir un motivo de reversión.
- RN07 El sistema debe verificar que la transacción no haya sido reversada anteriormente (`REVERSED`).
- RN08 No se permitirá reversar un valor distinto al monto total original de la transacción.
- RN09 La reversión debe mantener la integridad contable: todo débito debe tener su correspondiente crédito (asiento compensatorio vinculado a `TX-9001`).
- RN10 Toda reversión debe generar un registro de auditoría que identifique quién la solicitó, quién la autorizó, cuándo se realizó y cuál fue su resultado.
- RN11 Las transacciones que requieran autorización especial deben ser aprobadas por un funcionario con los permisos correspondientes.
- RN12 El banco debe notificar al cliente el resultado de la solicitud.
- RN13 Si la transacción no puede reversarse directamente, debe generarse un caso de investigación o reclamación.
- RN14 Una transacción en proceso, pendiente o liquidada debe tratarse de acuerdo con las reglas particulares del mecanismo de pago utilizado.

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
