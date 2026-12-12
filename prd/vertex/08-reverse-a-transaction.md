# PRD · **Módulo: 08 · Reverse a transaction - (RF-020 · RF-021)**

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Prism · Axis |
| Autores | Eduardo Rivera Sumano, José Carlos López , Juan Camilo Franco Araujo  |
| Estado | Borrador |
| Caso de uso | CU-016 |
| Requerimientos | RF-020, RF-021|
| Reglas de negocio | RN-020, RN-021, RN-022 |
| Criterios del cliente | CA-014 |

## 1. Problema
<p align="justify">
La ausencia de una funcionalidad para revertir transacciones confirmadas impide corregir oportunamente operaciones que presentan errores técnicos, inconsistencias en la autorización bancaria, falta de fondos o indicios de fraude. Esta limitación puede generar cargos indebidos, discrepancias financieras y dificultades en la conciliación de pagos, afectando la integridad, trazabilidad y confiabilidad de las operaciones. Por ello, se requiere implementar un mecanismo de reverso que permita gestionar estas situaciones de forma segura, controlada y auditable.
</p>

## 2. Usuarios
<p align="justify">

- **Administrador financiero.** *Registra y administra el manejo de los clientes, las obligaciones y pagos referentes a las cuentas, supervisando todo el flujo de transacción como la reversa de movimientos.*

- **Cliente.** *Persona o empresa con cuentas en NEXUS; opera desde su país y en su moneda.*
</p>

## 3. Historias de usuario

<p align="justify">

- **H1.** Como Cliente, quiero solicitar la reversión de una operación realizada desde mi cuenta, cuando no haya sido autorizada por mí, contenga información incorrecta o haya sido enviada a un usuario equivocado, para recuperar el control de mis recursos y corregir operaciones no reconocidas o realizadas incorrectamente.

- **H2.** Como Administrador Financiero, quiero ejecutar la reversión de una operación cuando presente inconsistencias, errores o fallas técnicas, así como atender solicitudes de reversión realizadas por los clientes que hayan sido justificadas y autorizadas, para garantizar la integridad de las operaciones y brindar una solución adecuada a las incidencias reportadas.
</p>

## 4. Criterios de aceptación

### Escenario 1 · Cliente pide la reversión de una operación con datos incorrectos

- **Dado** Que este ingresó datos erróneos o envió a un usuario distinto al que quería enviar.
- **Cuando** El cliente solicita la reversión de una operación ya confirmada esto seleccionando el motivo ya sea por datos erróneos o destinatario incorrecto.
- **Entonces** Envía la solicitud de reversión de la operación o operaciones especificas las cuales quedan en espera de respuesta ya sea de confirmación o negación.

### Escenario 2 · Cliente solicita reversión por uso de un tercero no autorizado

- **Dado** Que el cliente detecta una operación que no fue realizada por él, sino por un tercero sin su consentimiento.
- **Cuando** El cliente solicita la reversión seleccionando el motivo *"Uso de cuenta por un tercero sin autorización".*
- **Entonces** El sistema registra esta solicitud en estado *"Pendiente"*, bloquea temporalmente las transacciones salientes de la cuenta por seguridad y le solicita al cliente cambiar su contraseña.

### Escenario 3 · Cliente solicita reversión por fraude o estafa

- **Dado** Que el cliente realizó una operación a un tercero que resultó ser una estafa o engaño.
- **Cuando** Solicita la reversión seleccionando el motivo "Fraude o transferencia a cuenta sospechosa" y adjunta una descripción o evidencia de lo ocurrido.
- **Entonces** El sistema registra la solicitud en estado "Pendiente", levanta una alerta interna sobre la cuenta destino y envía un comprobante de radicado al cliente.

### Escenario 4 · Solicitud aprobada

- **Dado** Que el Administrador financiero está en el panel de gestión visualizando una solicitud de reversión en estado Pendiente.
- **Cuando** Se valida que la solicitud cumple con las políticas y este hace clic en la opción aprobar reversión de la operación específica.
- **Entonces** El sistema cambia la solicitud a aprobada y se devuelve el monto exacto de los fondos a la cuenta de origen del cliente y le envía una notificación confirmando la devolución a este.

### Escenario 5 · Solicitud rechazada

- **Dado** Que el Administrador financiero esta en el panel de gestión visualizando el apartado de detalles da la operación solicitada en estado Pendiente.
- **Cuando** Se valida que la solicitud no cumple con las políticas o condiciones, este ingresa el motivo del rechazo y hace clic en la opción denegar reversión de la operación específica.
- **Entonces** El sistema cambia la solicitud a Rechazada, los fondos siguen en la cuenta destino y se le envía una notificación informando el rechazo de la reversión e indicándole el motivo.

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-021 | ("Solo se reversa una operación confirmada, una sola vez y por un rol autorizado"):
Respalda los escenarios 1, 2 y 3 (1, 2A y 2B), donde el cliente solicita la reversión únicamente sobre una operación que ya está confirmada. Además, respalda los escenarios 4 y 5 (3 y 4), donde solo un rol autorizado (Administrador financiero) puede gestionar y ejecutar la reversión.

¿Qué pasa si no se cumple?
• Operación no confirmada: Si la transacción está en estado "Pendiente" o "Rechazada", el sistema oculta o deshabilita el botón de "Solicitar reversión" para el cliente.
• Doble reversión: Si una operación ya pasó a estado "Reversada", el sistema bloquea cualquier nuevo intento de solicitud o ejecución e informa que la transacción ya fue revertida anteriormente.
• Rol no autorizado: Si un usuario sin el rol de Administrador financiero intenta acceder al panel de gestión o ejecutar una reversión, el sistema deniega el acceso y bloquea la acción.|

| Regla | Qué exige |
|---|---|
| RN-022 | ("Una operación nace pendiente y termina confirmada o rechazada; una confirmada puede pasar a reversada"):
Define el ciclo de vida exacto de los estados de la transacción utilizados en los escenarios 4 y 5 (3 y 4): una operación nace Pendiente, pasa a Confirmada (o Rechazada), y únicamente desde Confirmada puede pasar a Reversada si el administrador aprueba la solicitud.

¿Qué pasa si no se cumple?
• Salto de estados inválidos: Si se intenta cambiar una operación en estado "Pendiente" o "Rechazada" directamente a "Reversada" (sin haber sido confirmada previamente), el sistema bloquea la transición e informa que la operación aún no ha sido confirmada.
• Alteración de estado final: Una vez que una operación confirmada pasa al estado "Reversada", el sistema bloquea cualquier intento de regresarla a estado "Pendiente" o "Confirmada", manteniendo la trazabilidad definitiva de la transacción.|

## 6. Fuera de alcance

- **Notificaciones por SMS o WhatsApp:** En esta primera versión, las notificaciones se enviarán únicamente dentro de la aplicación y al correo electrónico registrado por el cliente. No se contemplan avisos por SMS ni WhatsApp.

- **Devoluciones parciales:** No será posible devolver solo una parte del dinero de una operación. Cuando una reversión sea aprobada, se devolverá el monto total de la transacción.

- **Reversiones automáticas:** Las devoluciones no se realizarán de manera automática ni inmediata. Todas las solicitudes deberán ser revisadas y aprobadas previamente por un Administrador Financiero.

- **Chat entre cliente y administrador:** No se contará con un chat o servicio de mensajería en tiempo real para que el cliente y el administrador se comuniquen durante la atención de una solicitud de reversión.

- Se considera toda aquella que no este dentro del documento  **BUSINESS ANALYSIS & SOFTWARE REQUIREMENTS SPECIFICATION**

## 7. Preguntas abiertas

1. Plazo para solicitar una reversión: ¿Cuánto tiempo tendrá el cliente, a partir de la confirmación de una operación, para solicitar su reversión? ¿Se establecerá un límite en horas o días hábiles?
- Lo decide Negocio / Administrador Financiero.

2. Tiempo de atención del Administrador Financiero: ¿Cuál será el tiempo máximo para revisar y aprobar o rechazar una solicitud de reversión?
- Lo decide Negocio / Administrador Financiero.

3. Evidencia en casos de fraude o estafa: ¿Qué formatos de archivos se permitirán adjuntar, cuál será el tamaño máximo y será obligatorio presentar evidencia para iniciar la solicitud?
- Lo decide Negocio / Seguridad de la Información.

4. Límite de solicitudes por cliente: ¿Existirá un número máximo de solicitudes de reversión que un cliente podrá realizar durante un periodo determinado para prevenir el uso indebido de la funcionalidad?
- Lo decide Negocio / Administrador Financiero.

5. Desbloqueo de cuenta por uso no autorizado: Cuando se bloqueen las operaciones salientes por seguridad, ¿la cuenta se desbloqueará automáticamente después de cambiar la contraseña o será necesaria una validación adicional del administrador?
- Lo decide Negocio / Seguridad de la Información.

6. Criterios para aprobar o rechazar una reversión: ¿Qué condiciones deberá validar el Administrador Financiero para aprobar o rechazar una solicitud (monto, tipo de cuenta, historial de operaciones, motivo y evidencia presentada)?
- Lo decide Negocio / Administrador Financiero.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| [2026-12-11] | Primera versión, escrita en la sesión F0·2 | Eduardo Rivera, José Carlos López, Juan Camilo Franco Araujo |

