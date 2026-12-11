# PRD · Bloquear, reactivar y cerrar una cuenta

<!--
Cómo usar esta plantilla
1. Copia todo este archivo en prd/<team>/<number>-<feature>.md. Por ejemplo: prd/quantum/03-open-an-account.md.
2. Reemplaza todo lo que está entre corchetes [ ].
3. Borra estos comentarios cuando termines. No se ven en GitHub, pero ocupan espacio.
4. Mira prd/example-transfer-between-accounts.md para ver cada sección llena.

Un PRD dice qué se construye, para quién y cómo sabremos que quedó bien.
Nunca dice pantallas, tablas, clases ni tecnologías.
-->

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Pulse |
| Autores | Santiago Orozco, Javier Stiven Arrieta Alvear, Santiago Aguilera Ardila |
| Estado | Borrador |
| Caso de uso | Pendiente: crear los CU de bloquear, reactivar y cerrar una cuenta |
| Requerimientos | RF-009, RF-012 |
| Reglas de negocio | RN-005, RN-006 (propuesta, pendiente de aprobación del banco), RN-014, RN-045, RN-049 |
| Criterios del cliente | CA-020 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

El banco necesita decidir cuándo una cuenta puede operar: detenerla de forma temporal (bloquear), volver a habilitarla (reactivar) o terminarla para siempre (cerrar). Si esto no existe, una cuenta que no debe operar sigue moviendo dinero, o una cuenta se cierra con saldo o con operaciones en curso y deja dinero sin dueño. El banco también necesita que cada cambio de estado deje rastro de quién lo hizo y cuándo, y que lo que se rechaza no altere ningún saldo.

## 2. Usuarios

- **Administrador financiero.** Bloquea, reactiva y cierra las cuentas de los clientes.
- **Cliente.** Consulta su cuenta y su estado. Si la cuenta está bloqueada, la sigue viendo, pero no puede operar.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero bloquear una cuenta, para impedir que opere mientras el banco aclara la situación.
- **H2.** Como administrador financiero, quiero reactivar una cuenta bloqueada, para que el cliente vuelva a operar cuando ya no hay motivo para el bloqueo.
- **H3.** Como administrador financiero, quiero cerrar una cuenta que ya no se usa, para dejarla fuera de operación de forma definitiva sin perder su historial.
- **H4.** Como cliente, quiero consultar mi cuenta aunque esté bloqueada, para saber cuánto tengo y en qué estado está.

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

### RN-005 · Solo una cuenta activa opera

#### Escenario 1 · Camino principal: operar sobre una cuenta activa

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 100
- **Cuando** el administrador financiero confirma un depósito de USD 50
- **Entonces** el saldo de la cuenta es USD 150
- **Y** el movimiento queda registrado con su referencia, responsable y fecha

#### Escenario 2 · Falla: retiro desde una cuenta bloqueada

- **Dado** que la cuenta del cliente está BLOQUEADA y tiene USD 200
- **Cuando** el cliente intenta retirar USD 80
- **Entonces** la operación queda rechazada
- **Y** el saldo sigue en USD 200
- **Y** el intento queda auditado con su código

#### Escenario 3 · Falla: transferencia hacia una cuenta bloqueada

- **Dado** que la cuenta A está ACTIVA con USD 500 y la cuenta B está BLOQUEADA
- **Cuando** el titular de A intenta transferir USD 200 a B
- **Entonces** la transferencia queda rechazada completa
- **Y** ninguna de las dos cuentas cambia de saldo

#### Escenario 4 · Camino alterno: consultar una cuenta bloqueada

- **Dado** que la cuenta del cliente está BLOQUEADA, tiene USD 200 y tres movimientos
- **Cuando** su titular la consulta
- **Entonces** ve el estado BLOQUEADA, el saldo de USD 200 y los tres movimientos
- **Y** no puede iniciar ninguna operación

#### Escenario 5 · Falla: reabrir una cuenta cerrada

- **Dado** que la cuenta del cliente está CERRADA
- **Cuando** el administrador financiero intenta reactivarla
- **Entonces** el cambio queda rechazado y la cuenta sigue CERRADA
- **Y** el intento queda auditado con su código

### RN-014 · Una operación rechazada no altera saldos

#### Escenario 1 · Camino principal: retiro con saldo insuficiente

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 50
- **Cuando** el cliente intenta retirar USD 100
- **Entonces** la operación queda rechazada y el saldo sigue en USD 50
- **Y** se registra el rechazo con su código, motivo, responsable y fecha

#### Escenario 2 · Falla: importe en cero o negativo

- **Dado** que la cuenta del cliente está ACTIVA y tiene USD 100
- **Cuando** el administrador financiero intenta depositar USD 0
- **Entonces** la operación queda rechazada por importe no válido
- **Y** el saldo sigue en USD 100
- **Y** el rechazo queda auditado con su código

#### Escenario 3 · Falla: transferencia entre monedas sin tasa vigente

- **Dado** que la cuenta A está en USD con USD 500, la cuenta B está en otra moneda y no existe una tasa vigente
- **Cuando** el cliente intenta transferir USD 100 de A a B
- **Entonces** la transferencia queda rechazada y el código indica que no hay tasa
- **Y** ninguna cuenta cambia de saldo
- **Y** no se registra ninguna comisión

#### Escenario 4 · Falla: una parte de la transferencia no se puede aplicar

- **Dado** que la cuenta A está ACTIVA con USD 500 y el crédito en la cuenta B no se puede aplicar
- **Cuando** el sistema procesa una transferencia de USD 200 de A a B
- **Entonces** no se aplica nada: ni débito, ni crédito, ni comisión
- **Y** A sigue en USD 500 y B no cambia
- **Y** el rechazo queda auditado

#### Escenario 5 · Falla: solicitud rechazada que llega de nuevo

- **Dado** que una solicitud de retiro ya fue rechazada y auditada
- **Cuando** el cliente envía la misma solicitud otra vez (doble clic o reintento)
- **Entonces** el sistema devuelve el resultado original
- **Y** no se genera un segundo rechazo ni cambia ningún saldo

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-000 | [Lo que la regla exige, en una frase.] |
| RN-000 | [Lo que la regla exige, en una frase.] |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->

- [Lo que no entra. Dónde va: otro PRD, otra entrega o ninguna.]

## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- [¿Pregunta?] Lo decide [quién].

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
