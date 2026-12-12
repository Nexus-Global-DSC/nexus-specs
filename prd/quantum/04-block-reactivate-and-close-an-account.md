# PRD · Bloquear, reactivar y cerrar una cuenta

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Pulse |
| Autores | Santiago Orozco, Javier Stiven Arrieta Alvear, Santiago Aguilera Ardila |
| Estado | En revisión |
| Caso de uso | Pendiente: crear los CU de bloquear, reactivar y cerrar una cuenta |
| Requerimientos | RF-009, RF-012, RF-083, RF-084, RF-085, RF-086 · fuera de alcance: RF-092 (entrega E3) |
| Reglas de negocio | RN-005, RN-006 (propuesta, pendiente de aprobación del banco), RN-045, RN-049 |
| Criterios del cliente | CA-020 |

## 1. Problema

El banco necesita decidir cuándo una cuenta puede operar. Una cuenta está ACTIVA, BLOQUEADA o CERRADA: se puede detener de forma temporal (bloquear), volver a habilitar (reactivar) o terminar para siempre (cerrar). Si esto no existe, una cuenta que no debe operar sigue moviendo dinero, o una cuenta se cierra con saldo o con operaciones pendientes y deja dinero sin dueño. El banco también necesita que cada cambio de estado deje rastro de quién lo hizo y cuándo.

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

### H1 · Bloquear una cuenta

#### Escenario 1 · RN-005 · Camino principal: bloquear una cuenta activa

- **Dado** que la cuenta AH-000101 está ACTIVA y tiene USD 300
- **Cuando** el administrador financiero la bloquea
- **Entonces** la cuenta pasa a BLOQUEADA y el saldo sigue en USD 300
- **Y** el cambio queda registrado con responsable y fecha
- **Y** el historial de movimientos se conserva completo

#### Escenario 2 · RN-005 · Falla: retiro desde una cuenta bloqueada

- **Dado** que la cuenta AH-000102 está BLOQUEADA y tiene USD 200
- **Cuando** su titular intenta retirar USD 80
- **Entonces** la operación queda rechazada
- **Y** el saldo sigue en USD 200
- **Y** el intento queda registrado con su motivo

#### Escenario 3 · RN-005 · Falla: transferencia hacia una cuenta bloqueada

- **Dado** que la cuenta AH-000103 está ACTIVA con USD 500 y la cuenta AH-000104 está BLOQUEADA
- **Cuando** el titular de AH-000103 intenta transferir USD 200 a AH-000104
- **Entonces** la transferencia queda rechazada completa
- **Y** ninguna de las dos cuentas cambia de saldo

#### Escenario 4 · RN-005 · Falla: bloquear una cuenta cerrada

- **Dado** que la cuenta AH-000105 está CERRADA y tiene USD 0
- **Cuando** el administrador financiero intenta bloquearla
- **Entonces** el bloqueo queda rechazado y la cuenta sigue CERRADA
- **Y** el intento queda registrado con su motivo

### H2 · Reactivar una cuenta

#### Escenario 1 · RN-005 · Camino principal: reactivar una cuenta bloqueada

- **Dado** que la cuenta AH-000201 está BLOQUEADA y tiene USD 300
- **Cuando** el administrador financiero la reactiva
- **Entonces** la cuenta pasa a ACTIVA y el saldo sigue en USD 300
- **Y** el cambio queda registrado con responsable y fecha
- **Y** la cuenta vuelve a aceptar operaciones

#### Escenario 2 · RN-005 · Falla: reabrir una cuenta cerrada

- **Dado** que la cuenta AH-000202 está CERRADA y tiene USD 0
- **Cuando** el administrador financiero intenta reactivarla
- **Entonces** el cambio queda rechazado y la cuenta sigue CERRADA
- **Y** el intento queda registrado con su motivo

### H3 · Cerrar una cuenta

#### Escenario 1 · RN-006 · Camino principal: cerrar una cuenta con saldo cero

- **Dado** que la cuenta AH-000301 está ACTIVA, tiene USD 0 y no tiene operaciones pendientes
- **Cuando** el administrador financiero la cierra
- **Entonces** la cuenta pasa a CERRADA
- **Y** el cambio queda registrado con responsable y fecha
- **Y** el historial de movimientos se conserva completo

#### Escenario 2 · RN-006, CA-020 · Falla: cerrar con saldo mayor que cero

- **Dado** que la cuenta AH-000302 está ACTIVA y tiene USD 10
- **Cuando** el administrador financiero intenta cerrarla
- **Entonces** el cierre queda rechazado y la cuenta sigue ACTIVA
- **Y** el saldo sigue en USD 10

#### Escenario 3 · RN-006 · Falla: cerrar con operaciones pendientes

- **Dado** que la cuenta AH-000303 está ACTIVA, tiene USD 0 y un depósito de USD 50 pendiente
- **Cuando** el administrador financiero intenta cerrarla
- **Entonces** el cierre queda rechazado y la cuenta sigue ACTIVA
- **Y** el motivo indica que hay una operación pendiente

#### Escenario 4 · RN-049 · Falla: un cambio de estado rechazado queda registrado

- **Dado** que la cuenta AH-000304 está ACTIVA y tiene USD 10
- **Cuando** el administrador financiero intenta cerrarla
- **Entonces** el cierre queda rechazado
- **Y** el intento queda registrado con quién, qué, cuándo, desde dónde, el resultado y el motivo del rechazo
- **Y** la cuenta sigue ACTIVA

### H4 · Consultar una cuenta bloqueada

#### Escenario 1 · RN-005 · Camino principal: consultar una cuenta bloqueada

- **Dado** que la cuenta AH-000401 está BLOQUEADA, tiene USD 200 y tres movimientos
- **Cuando** su titular la consulta
- **Entonces** ve el estado BLOQUEADA, el saldo de USD 200 y los tres movimientos
- **Y** ve que la cuenta no admite operaciones

#### Escenario 2 · RN-005 · Camino alterno: consultar una cuenta cerrada

- **Dado** que la cuenta AH-000402 está CERRADA, tiene USD 0 y tres movimientos
- **Cuando** su titular la consulta
- **Entonces** ve el estado CERRADA, el saldo en USD 0 y los tres movimientos
- **Y** ve que la cuenta no admite operaciones

### H5 · Consultar el historial de cambios de estado

#### Escenario 1 · RN-045 · Camino principal: consultar quién reactivó una cuenta

- **Dado** que Juan, administrador financiero, reactivó la cuenta AH-000501 del cliente Pedro, que estaba BLOQUEADA, el 10 de diciembre de 2026
- **Cuando** un administrador de plataforma consulta el historial de la cuenta AH-000501
- **Entonces** ve que el estado cambió de BLOQUEADA a ACTIVA
- **Y** ve que el cambio lo hizo Juan
- **Y** ve que ocurrió el 10 de diciembre de 2026

#### Escenario 2 · RN-045 · Falla: editar la fecha de una entrada del historial

- **Dado** que la cuenta AH-000501, que estaba BLOQUEADA, fue reactivada por Juan, administrador financiero, el 10 de diciembre de 2026
- **Cuando** Laura, administradora de plataforma, intenta editar la fecha del cambio de estado
- **Entonces** la operación queda rechazada
- **Y** la fecha del cambio sigue siendo el 10 de diciembre de 2026
- **Y** el responsable sigue siendo Juan

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-005 | Solo una cuenta activa opera; una cuenta bloqueada solo se consulta y una cuenta cerrada no vuelve a abrirse. |
| RN-006 | Una cuenta se cierra solo con saldo cero y sin operaciones pendientes. Está propuesta y pendiente de aprobación del banco. |
| RN-045 | Cada cambio de estado guarda responsable y fecha; el historial no se borra. |
| RN-049 | Lo importante queda registrado: quién, qué, cuándo, desde dónde y con qué resultado, también los intentos rechazados. |

## 6. Fuera de alcance

- **Apertura y creación de cuentas.** Registrar nuevas cuentas para los clientes. Corresponde al requerimiento RF-007 y al caso de uso CU-004, dentro del proceso de gestión de cuentas. Se desarrolla en el PRD 03 · Abrir una cuenta.

- **Depósitos o consignaciones.** Registrar ingresos de dinero en las cuentas. Corresponde al RF-013 y al módulo de depósitos, retiros y transferencias. Se desarrolla en el PRD 05 · Registrar un depósito.

- **Retiros.** Registrar salidas de dinero de las cuentas y validar la disponibilidad del saldo. Corresponde al RF-014 y al módulo de operaciones. Este PRD solo cubre que una cuenta BLOQUEADA o CERRADA no puede retirar (RF-012, RN-005). Se desarrolla en el PRD 06 · Registrar un retiro.

- **Transferencias.** Mover dinero entre dos cuentas activas, incluso cuando manejan monedas diferentes. Corresponde al RF-015 y al módulo de operaciones. Este PRD solo cubre que una cuenta BLOQUEADA o CERRADA no puede enviar ni recibir transferencias (RF-012, RN-005). Hoy no tiene un PRD asignado.

- **Consulta general de saldo y movimientos.** Ver el saldo y el historial de movimientos de una cuenta. Corresponde al RF-008, RF-010 y RF-011 y al caso de uso CU-005. Este PRD solo cubre que una cuenta BLOQUEADA o CERRADA se puede seguir consultando (RF-012, RN-005). Se desarrolla en el PRD 07 · Consultar saldo y movimientos.

- **Búsqueda general en la auditoría.** Buscar cualquier evento en el registro de auditoría. Corresponde al RF-083 y al caso de uso CU-015. Este PRD solo cubre el historial de los cambios de estado de una cuenta (RN-045). Hoy no tiene un PRD asignado.

- **Gestión del estado del cliente.** Activar, inactivar o bloquear clientes. Corresponde al RF-006 y al proceso de administración de clientes, no al estado individual de sus cuentas. Hoy no tiene un PRD asignado.

- **Bloqueo del usuario por intentos fallidos.** Tras cinco intentos fallidos de ingreso, el usuario queda bloqueado 15 minutos. Se bloquea a la persona que ingresa, no la cuenta bancaria. Corresponde a la RN-051 y al CA-019. Se desarrolla en el PRD 01 · Ingresar a la plataforma.

- **Notificaciones al cliente.** Enviar avisos relacionados con los cambios de estado de las cuentas. Corresponde al RF-092 y está contemplado para la entrega E3. Se desarrolla en otra entrega.

- **Gestión de obligaciones y pagos.** Registrar obligaciones, procesar pagos y administrar su relación con los clientes. Corresponde al módulo de obligaciones y pagos. Hoy no tiene un PRD asignado.

- **Conciliación financiera.** Comparar las operaciones registradas con la información recibida de los proveedores de pago. Corresponde al módulo de conciliación. Hoy no tiene un PRD asignado.

## 7. Preguntas abiertas

- ¿Se crea un caso de uso nuevo para bloquear, reactivar y cerrar una cuenta, o se amplía uno existente? La trazabilidad del documento de requerimientos (NB-001) asocia RF-004 a RF-012 con CU-003 a CU-005, pero ninguno de esos casos de uso nombra estas acciones. Lo decide el Engineering Lead.
- ¿Existe el estado INACTIVA para las cuentas, o RF-086 («bloquear, activar o inactivar clientes y cuentas») se refiere solo a los clientes? Lo decide el banco.
- ¿Quién autoriza un cambio de estado de una cuenta? RF-086 dice «con autorización», pero no dice quién. Lo decide el banco.
- ¿Bloquear o cerrar una cuenta exige registrar un motivo? Lo decide el banco.
- ¿Se puede bloquear una cuenta que tiene operaciones pendientes, y qué pasa con ellas? RN-006 las menciona solo para cerrar. Lo decide el banco.
- ¿Una cuenta BLOQUEADA se puede cerrar directamente, o primero hay que reactivarla? Lo decide el banco.
- ¿Qué pasa si se bloquea una cuenta que ya está BLOQUEADA, se reactiva una que ya está ACTIVA o se cierra una que ya está CERRADA: se rechaza o no cambia nada? Lo decide el banco.
- ¿Cuándo confirma el banco la regla RN-006, que hoy es una propuesta? El saldo cero para cerrar ya lo exige RF-009; lo que depende de esa aprobación es no cerrar una cuenta con operaciones pendientes. Lo decide el banco.

## 8. Historial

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
| 2026-12-11 | RN-005 y RN-049 en la tabla de reglas de negocio | Javier Arrieta |
| 2026-12-11 | Preguntas abiertas | Santiago Orozco |
| 2026-12-11 | Escenarios de las historias H4 y H5 | Santiago Orozco |
| 2026-12-11 | Escenarios de la historia H3 | Santiago Aguilera |
| 2026-12-11 | Eliminación de escenario (No se relaciona con ninguna historia) | Santiago Aguilera |
| 2026-12-11 | Corrección en las reglas RN-005 y RN-049 | Javier Arrieta |
| 2026-12-11 | Adición RN-006 y RN-045 a reglas de negocio | Javier Arrieta |
| 2026-12-11 | Fuera de alcance | Javier Arrieta |
| 2026-12-11 | Formato de H3, secciones 5 y 6, y se quitan los comentarios de la plantilla | Santiago Orozco |
| 2026-12-11 | Encabezado: RF-083 y RF-084, RF-092 como fuera de alcance y estado En revisión | Santiago Orozco |
| 2026-12-11 | Fuera de alcance: consulta general de saldo y búsqueda general en la auditoría | Santiago Orozco |
| 2026-12-11 | Caminos principales de las historias H1 y H2 | Santiago Aguilera |
| 2026-12-11 | Se restauran filas del historial y formato de títulos de H1, H2 y H3 | Santiago Orozco |
| 2026-12-11 | Datos concretos en los escenarios, un solo Cuando en H3 y registro con motivo en H1 y H2 | Santiago Orozco |
| 2026-12-11 | Fuera de alcance: restricción por estado en retiros y transferencias; resultados comprobables en H2, H3 y H4 | Santiago Orozco |
| 2026-12-11 | Preguntas del caso de uso y de RN-006, y terminología de operaciones pendientes | Santiago Orozco |
| 2026-12-11 | Fuera de alcance: PRD exacto de cada ítem y bloqueo del usuario por intentos fallidos | Santiago Orozco |
| 2026-12-11 | Escenario de falla de H1: bloquear una cuenta cerrada; corrección de una fila del historial | Santiago Orozco |
| 2026-12-11 | Pregunta abierta sobre acciones que no cambian el estado | Santiago Orozco |
| 2026-12-11 | Nombre neutro para el administrador de plataforma en H5 | Santiago Orozco |
