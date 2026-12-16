# PRD · Lock, Reactivate, and Close an Account

| Campo                   | Valor                                                        |
| ----------------------- | ------------------------------------------------------------ |
| Equipo · squad · célula | Vertex · Node · Mesh                                         |
| Autores                 | Cristian Vivas, Sebastian Vallejo, Juliana Benavides, Ehinar |
| Estado                  | En revisión                                                  |
| Caso de uso             | No aplica                                                    |
| Requerimientos          | RF-009, RF-012                                               |
| Reglas de negocio       | RN-005, RN-006, RN-007, RN-014, RN-045, RN-047, RN-049       |
| Criterios del cliente   | CA-020                                                       |

## 1. Problema

Hay momentos en que el banco necesita que una cuenta deje de moverse, a veces por un tiempo y a veces para siempre. Si eso no existe, una cuenta que debería estar quieta sigue recibiendo depósitos, retiros y transferencias, una cuenta cerrada podría volver a usarse y nadie sabría quién cambió su estado ni cuándo. El banco necesita poder bloquear una cuenta y reactivarla, cerrarla solo cuando ya no tiene saldo, y que cada cambio quede registrado sin borrar la historia de la cuenta.

## 2. Usuarios

- **Administrador financiero.** Bloquea, reactiva y cierra cuentas.
- **Cliente.** Consulta su cuenta aunque esté bloqueada o cerrada, y no puede operar con ella.
- **Administrador de plataforma.** Consulta en el registro de eventos quién cambió el estado de una cuenta y cuándo.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero bloquear una cuenta activa, para que no entre ni salga dinero de ella mientras se revisa su situación.
- **H2.** Como administrador financiero, quiero reactivar una cuenta bloqueada, para que el cliente vuelva a operar sin tener que abrir una cuenta nueva.
- **H3.** Como administrador financiero, quiero cerrar una cuenta que ya no tiene saldo, para que no vuelva a usarse nunca.
- **H4.** Como cliente, quiero consultar el saldo y los movimientos de mi cuenta aunque esté bloqueada, para saber cuánto tengo mientras no puedo operar.
- **H5.** Como administrador de plataforma, quiero ver quién cambió el estado de una cuenta y cuándo, para poder responder si alguien pregunta por ese cambio.

## 4. Criterios de aceptación

### Escenario 1 · Bloquear una cuenta activa

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Cuando** el administrador financiero bloquea la cuenta AH-000123
- **Entonces** la cuenta AH-000123 queda bloqueada
- **Y** su saldo sigue en USD 500
- **Y** el cambio de estado queda registrado con su responsable y su fecha

### Escenario 2 · Reactivar una cuenta bloqueada

- **Dado** que la cuenta AH-000123 está bloqueada y tiene un saldo de USD 500
- **Cuando** el administrador financiero reactiva la cuenta AH-000123
- **Entonces** la cuenta AH-000123 queda activa
- **Y** su saldo sigue en USD 500
- **Y** el cambio de estado queda registrado con su responsable y su fecha

### Escenario 3 · Cerrar una cuenta con saldo cero

- **Dado** que la cuenta AH-000123 está activa, tiene un saldo de USD 0 y no tiene operaciones pendientes
- **Cuando** el administrador financiero cierra la cuenta AH-000123
- **Entonces** la cuenta AH-000123 queda cerrada
- **Y** el cambio de estado queda registrado con su responsable y su fecha
- **Y** el número AH-000123 no se asigna nunca a otra cuenta

### Escenario 4 · Consultar una cuenta bloqueada

- **Dado** que la cuenta AH-000123 del cliente está bloqueada y tiene un saldo de USD 500
- **Cuando** el cliente consulta la cuenta AH-000123
- **Entonces** ve su saldo de USD 500 y sus movimientos

### Escenario 5 · Cerrar una cuenta con saldo

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 10
- **Cuando** el administrador financiero intenta cerrar la cuenta AH-000123
- **Entonces** el cierre queda rechazado
- **Y** la cuenta AH-000123 sigue activa con USD 10
- **Y** el rechazo queda registrado con su motivo

### Escenario 6 · Cerrar una cuenta con una operación pendiente

- **Dado** que la cuenta AH-000123 está activa, tiene un saldo de USD 0 y un depósito de USD 50 pendiente
- **Cuando** el administrador financiero intenta cerrar la cuenta AH-000123
- **Entonces** el cierre queda rechazado
- **Y** la cuenta AH-000123 sigue activa

### Escenario 7 · Retirar de una cuenta bloqueada

- **Dado** que la cuenta AH-000123 está bloqueada y tiene un saldo de USD 500
- **Cuando** el cliente intenta retirar USD 50 de la cuenta AH-000123
- **Entonces** el retiro queda rechazado
- **Y** el saldo sigue en USD 500
- **Y** el rechazo queda registrado con su motivo

### Escenario 8 · Depositar en una cuenta cerrada

- **Dado** que la cuenta AH-000123 está cerrada
- **Cuando** el administrador financiero intenta registrar un depósito de USD 100 en la cuenta AH-000123
- **Entonces** el depósito queda rechazado
- **Y** la cuenta sigue cerrada y con saldo USD 0

### Escenario 9 · Reactivar una cuenta cerrada

- **Dado** que la cuenta AH-000123 está cerrada
- **Cuando** el administrador financiero intenta reactivar la cuenta AH-000123
- **Entonces** la reactivación queda rechazada
- **Y** la cuenta AH-000123 sigue cerrada

## 5. Reglas de negocio

| Regla      | Qué exige                                                                                                                   |
| :--------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **RN-005** | Solo una cuenta activa opera. Una bloqueada se puede consultar; una cerrada no vuelve a abrirse.                            |
| **RN-006** | Una cuenta se cierra solo con saldo cero y sin operaciones pendientes. Es una propuesta que espera la aprobación del banco. |
| **RN-007** | El número de cuenta es único y nunca se reutiliza.                                                                          |
| **RN-014** | Una operación rechazada no altera saldos y queda auditada.                                                                  |
| **RN-045** | Cada cambio de estado guarda responsable y fecha, y el historial no se borra.                                               |
| **RN-047** | Un cliente solo ve sus propias cuentas.                                                                                     |
| **RN-049** | Queda registrado quién hizo qué, cuándo y con qué resultado, también los intentos rechazados.                               |

## 6. Fuera de alcance

- Abrir una cuenta. Va en el PRD 03 (RF-007, RF-087).
- Inactivar o bloquear a un cliente. El estado del cliente (RF-006, RN-003) es distinto del estado de sus cuentas y no está en las ocho funcionalidades de la entrega E1.
- Bloquear a un usuario por intentos fallidos de ingreso (RN-051). Es el usuario, no la cuenta, y va en el PRD 01.
- Sacar el saldo de una cuenta antes de cerrarla. Se hace con un retiro o una transferencia (PRD 06 y el ejemplo de transferencias).
- Avisar al cliente cuando su cuenta cambia de estado. Las notificaciones (RF-091 a RF-093) llegan en la entrega E3.
- Reversar operaciones. Va en el PRD 08 (RF-020, RF-021).

## 7. Preguntas abiertas

- ¿Quién puede bloquear, reactivar y cerrar una cuenta? ¿Solo el administrador financiero, o el cliente también puede bloquear o cerrar la suya? La matriz de permisos no tiene una fila para esto. Lo decide el banco (DP-010).
- ¿Hay que dar un motivo al bloquear o cerrar una cuenta? Lo decide el banco.
- ¿Qué pasa con las operaciones que están pendientes cuando se bloquea una cuenta: se rechazan o se quedan esperando? Lo decide el Engineering Lead con el banco.
- ¿Se puede cerrar una cuenta bloqueada directamente, o primero hay que reactivarla? Lo decide el banco.
- RN-006 (cerrar solo sin operaciones pendientes) está propuesta y no acordada. Lo decide el banco.
- ¿Se puede aplicar un reverso sobre una cuenta bloqueada o cerrada? Lo decide el Engineering Lead, junto con la célula del PRD 08.
- El documento v0.2 no tiene un caso de uso para cambiar el estado de una cuenta. ¿Se agrega uno nuevo? Lo decide el Engineering Lead.

## 8. Historial

| Fecha      | Cambio          | Autor               |
| ---------- | --------------- | ------------------- |
| 2026-12-16 | Primera versión | [Cristian Vivas]    |
| 2026-12-16 | Segunda versión | [Sebastian Vallejo] |
