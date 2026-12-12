# PRD · Bloquear, reactivar y cerrar una cuenta

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Pulse |
| Autores | Santiago Orozco, Javier Stiven Arrieta Alvear, Santiago Aguilera Ardila |
| Estado | Borrador |
| Caso de uso | Pendiente: crear los CU de bloquear, reactivar y cerrar una cuenta |
| Requerimientos | RF-009, RF-012, RF-085, RF-086, RF-092 |
| Reglas de negocio | RN-005, RN-006 (propuesta, pendiente de aprobación del banco), RN-045, RN-049 |
| Criterios del cliente | CA-020 |

## 1. Problema

El banco necesita decidir cuándo una cuenta puede operar. Una cuenta está ACTIVA, BLOQUEADA o CERRADA: se puede detener de forma temporal (bloquear), volver a habilitar (reactivar) o terminar para siempre (cerrar). Si esto no existe, una cuenta que no debe operar sigue moviendo dinero, o una cuenta se cierra con saldo o con operaciones en curso y deja dinero sin dueño. El banco también necesita que cada cambio de estado deje rastro de quién lo hizo y cuándo.

## 2. Usuarios

- **Administrador financiero.** Bloquea, reactiva y cierra las cuentas de los clientes.
- **Cliente.** Consulta su cuenta y su estado. Si la cuenta está bloqueada, la sigue viendo, pero no puede operar.
- **Administrador de plataforma.** Consulta el registro de cada cambio de estado: quién lo hizo, cuándo y con qué resultado.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero bloquear una cuenta, para impedir que opere mientras el banco aclara la situación.
- **H2.** Como administrador financiero, quiero reactivar una cuenta bloqueada, para que el cliente vuelva a operar cuando ya no hay motivo para el bloqueo.
- **H3.** Como administrador financiero, quiero cerrar una cuenta que ya no se usa, para dejarla fuera de operación de forma definitiva sin perder su historial.
- **H4.** Como cliente, quiero consultar mi cuenta aunque esté bloqueada, para saber cuánto tengo y en qué estado está.
- **H5.** Como administrador de plataforma, quiero ver el historial de cambios de estado, para saber quién cambió el estado de una cuenta y cuándo.

## 4. Criterios de aceptación

<!--
Dado: el estado inicial, con datos concretos (cuentas, montos, estados).
Cuando: una sola acción. Es el comando del tablero.
Entonces: el resultado que cualquiera puede comprobar. Son los eventos del tablero.
Y: agrega condiciones al Dado o resultados al Entonces. Las políticas del tablero suelen ir aquí.

Escribe el camino principal y al menos dos escenarios de falla.
Por cada regla de negocio, pregúntate: ¿qué pasa si no se cumple? Ahí hay un escenario.
Si dos personas lo leen y esperan lo mismo, está bien escrito.
-->

### H1 · Bloquear una cuenta

### Escenario 1 · Camino principal: bloquear una cuenta activa

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 300
- **Cuando** el administrador financiero la bloquea
- **Entonces** la cuenta pasa a BLOQUEADA y el saldo sigue en USD 300
- **Y** el cambio queda registrado con responsable y fecha
- **Y** el historial de movimientos se conserva completo

#### Escenario 2 · RN-005 · Falla: retiro desde una cuenta bloqueada

- **Dado** que la cuenta del cliente está BLOQUEADA y tiene USD 200
- **Cuando** el cliente intenta retirar USD 80
- **Entonces** la operación queda rechazada
- **Y** el saldo sigue en USD 200
- **Y** el intento queda auditado con su código

#### Escenario 3 · RN-005 · Falla: transferencia hacia una cuenta bloqueada

- **Dado** que la cuenta A está ACTIVA con USD 500 y la cuenta B está BLOQUEADA
- **Cuando** el titular de A intenta transferir USD 200 a B
- **Entonces** la transferencia queda rechazada completa
- **Y** ninguna de las dos cuentas cambia de saldo

### H2 · Reactivar una cuenta

### Escenario 1 · Camino principal: reactivar una cuenta bloqueada

- **Dado** que la cuenta del cliente está BLOQUEADA y tiene USD 300
- **Cuando** el administrador financiero la reactiva
- **Entonces** la cuenta pasa a ACTIVA y el saldo sigue en USD 300
- **Y** el cambio queda registrado con responsable y fecha
- **Y** el cliente puede volver a operar

#### Escenario 2 · RN-005 · Falla: reabrir una cuenta cerrada

- **Dado** que la cuenta del cliente está CERRADA
- **Cuando** el administrador financiero intenta reactivarla
- **Entonces** el cambio queda rechazado y la cuenta sigue CERRADA
- **Y** el intento queda auditado con su código

### H3 · Cerrar una cuenta

### Escenario 1 · Camino principal: cerrar una cuenta con saldo cero

- **Dado** que la cuenta del cliente está ACTIVA, con saldo cero y sin operaciones pendientes
- **Cuando** el administrador financiero la cierra
- **Entonces** la cuenta pasa a CERRADA de forma definitiva
- **Y** el cambio queda registrado con responsable y fecha
- **Y** el historial de movimientos se conserva completo

### Escenario 2 · RN-006, CA-020 · Falla: cerrar con saldo mayor que cero 

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 10
- **Cuando** el administrador financiero intenta cerrarla
- **Entonces** el cierre queda rechazado y la cuenta sigue ACTIVA
- **Y** el saldo sigue en USD 10

### Escenario 3 · RN-006 · Falla: cerrar con operaciones pendientes 

- **Dado** que la cuenta del cliente tiene saldo cero y una operación PENDIENTE
- **Cuando** el administrador financiero intenta cerrarla
- **Entonces** el cierre queda rechazado y la cuenta conserva su estado
- **Y** el motivo indica que hay una operación pendiente

### Escenario 4 · RN-049 · Falla: un cambio de estado rechazado queda registrado 

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 10
- **Cuando** el administrador financiero intenta cerrarla y el cierre es rechazado
- **Entonces** el intento queda registrado con quién, qué, cuándo, desde dónde, el resultado y el motivo del rechazo
- **Y** el estado de la cuenta no cambia

### H4 · Consultar una cuenta bloqueada

#### Escenario 1 · RN-005 · Camino principal: consultar una cuenta bloqueada

- **Dado** que la cuenta del cliente está BLOQUEADA, tiene USD 200 y tres movimientos
- **Cuando** su titular la consulta
- **Entonces** ve el estado BLOQUEADA, el saldo de USD 200 y los tres movimientos
- **Y** no puede iniciar ninguna operación

#### Escenario 2 · RN-005 · Camino alterno: consultar una cuenta cerrada

- **Dado** que la cuenta del cliente está CERRADA, tiene USD 0 y tres movimientos
- **Cuando** su titular la consulta
- **Entonces** ve el estado CERRADA, el saldo en USD 0 y los tres movimientos
- **Y** no puede iniciar ninguna operación

### H5 · Consultar el historial de cambios de estado

#### Escenario 1 · RN-045 · Camino principal: consultar quién reactivó una cuenta

- **Dado** que Juan, administrador financiero, reactivó la cuenta A del cliente Pedro, que estaba BLOQUEADA, el 10 de diciembre de 2026
- **Cuando** un administrador de plataforma consulta el historial de la cuenta A
- **Entonces** ve que el estado cambió de BLOQUEADA a ACTIVA
- **Y** ve que el cambio lo hizo Juan
- **Y** ve que ocurrió el 10 de diciembre de 2026

#### Escenario 2 · RN-045 · Falla: editar la fecha de una entrada del historial

- **Dado** que la cuenta A, que estaba BLOQUEADA, fue reactivada por Juan, administrador financiero, el 10 de diciembre de 2026
- **Cuando** Santiago, administrador de plataforma, intenta editar la fecha del cambio de estado
- **Entonces** la operación queda rechazada
- **Y** la fecha del cambio sigue siendo el 10 de diciembre de 2026
- **Y** el responsable sigue siendo Juan

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-005 | [Solo una cuenta activa opera; una cuenta bloqueada solo se consulta y una cuenta cerrada no vuelve a abrirse.] |
| RN-006 | [Una cuenta se cierra solo con saldo cero y sin operaciones pendientes. Está propuesta y pendiente de aprobación del banco.] |
| RN-045 | [Cada cambio de estado guarda responsable y fecha; el historial no se borra.] |
| RN-049 | [Lo importante queda registrado: quién, qué, cuándo, desde dónde y con qué resultado, también los intentos rechazados.] |

- ## 6. Fuera de alcance

<!-- Funcionalidades relacionadas con la gestión de cuentas, pero que no se desarrollan en este PRD. Se indica dónde se atienden para evitar duplicar responsabilidades. -->

- **Apertura y creación de cuentas.** Registrar nuevas cuentas para los clientes. Corresponde al requerimiento RF-007 y al caso de uso CU-004, dentro del proceso de gestión de cuentas. Se desarrolla en otro PRD.

- **Depósitos o consignaciones.** Registrar ingresos de dinero en las cuentas. Corresponde al RF-013 y al módulo de depósitos, retiros y transferencias. Se desarrolla en otro PRD.

- **Retiros.** Registrar salidas de dinero de las cuentas y validar la disponibilidad del saldo. Corresponde al RF-014 y al módulo de operaciones. Se desarrolla en otro PRD.

- **Transferencias.** Mover dinero entre dos cuentas activas, incluso cuando manejan monedas diferentes. Corresponde al RF-015 y al módulo de operaciones. Se desarrolla en otro PRD.

- **Gestión del estado del cliente.** Activar, inactivar o bloquear clientes. Corresponde al RF-006 y al proceso de administración de clientes, no al estado individual de sus cuentas. Se desarrolla en otro PRD.

- **Notificaciones al cliente.** Enviar avisos relacionados con los cambios de estado de las cuentas. Corresponde al RF-092 y está contemplado para la entrega E3. Se desarrolla en otra entrega.

- **Gestión de obligaciones y pagos.** Registrar obligaciones, procesar pagos y administrar su relación con los clientes. Corresponde al módulo de obligaciones y pagos. Se desarrolla en otro PRD.

- **Conciliación financiera.** Comparar las operaciones registradas con la información recibida de los proveedores de pago. Corresponde al módulo de conciliación. Se desarrolla en otro PRD.


## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- ¿Se crea un caso de uso nuevo para bloquear, reactivar y cerrar una cuenta, o se amplía uno existente? Lo decide el Engineering Lead.
- ¿Existe el estado INACTIVA para las cuentas, o RF-086 («bloquear, activar o inactivar clientes y cuentas») se refiere solo a los clientes? Lo decide el banco.
- ¿Quién autoriza un cambio de estado de una cuenta? RF-086 dice «con autorización», pero no dice quién. Lo decide el banco.
- ¿Bloquear o cerrar una cuenta exige registrar un motivo? Lo decide el banco.
- ¿Se puede bloquear una cuenta que tiene operaciones pendientes, y qué pasa con ellas? RN-006 las menciona solo para cerrar. Lo decide el banco.
- ¿Una cuenta BLOQUEADA se puede cerrar directamente, o primero hay que reactivarla? Lo decide el banco.
- ¿Cuándo confirma el banco la regla RN-006 (cerrar solo con saldo cero y sin operaciones pendientes), que hoy es una propuesta? Lo decide el banco.

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-07 | Encabezado del PRD | Santiago Orozco |
| 2026-12-10 | Problema, usuarios e historias de usuario | Santiago Orozco |
| 2026-12-10 | Criterios de aceptación | Santiago Aguilera |
| 2026-12-10 | Orden y formato de los criterios de aceptación | Santiago Orozco |
| 2026-12-10 | Se quita RN-014 por no aplicar a este PRD | Santiago Orozco |
| 2026-12-10 | Encabezado, administrador de plataforma en usuarios e historia H5 | Santiago Orozco |
| 2026-12-10 | Criterios de aceptación agrupados por historia y ajuste del para de H5 | Santiago Orozco |
| 2026-12-11 | Reglas de negocio | Javier Arrieta |
| 2026-12-11 | Cambio de RN-014 por RN-049| Javier Arrieta |
| 2026-12-11 | Preguntas abiertas | Santiago Orozco |
| 2026-12-11 | Escenarios de las historias H4 y H5 | Santiago Orozco |
| 2026-12-11 | Escenarios de la historia H3 | Santiago Aguilera |
| 2026-12-11 | Eliminación de escenario (No se relaciona con ninguna historia) | Santiago Aguilera |
| 2026-12-11 | Correción en las reglas RN-005 y RN-049 | Javier Arrieta |
| 2026-12-11 | Adición RN-006 y RN-45 a reglas de negocio| Javier Arrieta |
| 2026-12-11 | Fuera de alcance | Javier Arrieta |
| 2026-12-11 | Camino Principal para H1 y H2 | SAntiago Aguilera |
