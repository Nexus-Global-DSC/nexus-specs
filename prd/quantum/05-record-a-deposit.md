# PRD · Registrar un depósito

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Orbital · Photon |
| Autores | [Juan Esteban Romo, Ivan Eliecer Beltran, Cristian Camilo Borja] |
| Estado | Borrador |
| Caso de uso | [CU-000 Registrar un depósito] |
| Requerimientos | RF-013, RF-016, RF-018 |
| Reglas de negocio | RN-005, RN-013, RN-018, [RN-000] |
| Criterios del cliente | [CA-000, CA-000] |

## 1. Problema

El banco necesita registrar el dinero que un cliente deposita en su cuenta para que el saldo refleje lo que realmente entregó. Si esto no existe, los depósitos se anotan a mano, el saldo tarda en actualizarse o queda mal, y el cliente no puede usar su dinero ni comprobar que el banco lo recibió. Además, un depósito anotado dos veces o a medias deja al banco con saldos que no cuadran con el efectivo recibido.

## 2. Usuarios

- **Cajero.** Recibe el dinero del cliente en la oficina y registra el depósito en la cuenta indicada.
- **Cliente.** Entrega el dinero y quiere ver reflejado el depósito en el saldo y en los movimientos de su cuenta.

## 3. Historias de usuario

- **H1.** Como cajero, quiero registrar el depósito que entrega un cliente en la cuenta que él indica, para que el dinero quede abonado sin trámites manuales.
- **H2.** Como cliente, quiero ver el depósito reflejado en el saldo de mi cuenta, para usar mi dinero apenas lo entrego.
- **H3.** Como cliente, quiero ver el depósito en los movimientos de mi cuenta, para comprobar cuánto deposité y cuándo.

## 4. Criterios de aceptación 

### Escenario 1 · Deposito Confirmado y Actualizacion de Saldo

- **Dado** que la cuenta CA-000123 está activa y tiene un saldo de USD 100
- **Cuando** el cajero registra un deposito en el efectivo de USD 250 en la cuenta CA-000123
- **Entonces** la cuenta CA-000123 queda con saldo de USD 350
- **Y** el deposito queda confirmado con una referencia unica, por ejemplo DEP-20261210-000123


### Escenario 2 · Consulta de Movimiento Tras Deposito

- **Dado** que se confirmo un deposito de UDS 250 en la cuenta CA-000123 con referencia DEP-20261210-000123
- **Cuando** el cliente consulta los movimientos de su cuenta CA-000123
- **Entonces** visualiza el registro del deposito por USD 250 con la fecha y hora exacta de la operacion
- **Y** el movimiento muestra la referencia DEP-20261210-000123

### Escenario 3 · Cuenta de destino Inexistente 

- **Dado** que la cuenta CA-000999 no existe en el sistema del banco
- **Cuando** el cajero intenta registrar un deposito de USD 100 en la cuenta CA-000999
- **Entonces** el deposito queda rechazado
- **Y** se informa al cajero que la cuenta indicada no es valida

### Escenario 4 · OCuenta de destino Bloqueada o Inactiva

- **Dado** que la cuenta CA-000456 esta bloqueada y tiene un saldo de USD 50
- **Cuando** el cajero intenta registrar un deposito de USD 200 en la cuenta CA-000456
- **Entonces** el deposito queda rechazado
- **Y** el saldo de la cuenta CA-000456 se mantiene en USD 50
- **Y** el rechazo queda registrado con el motivo correspondiente

### Escenario 5 · Monto Inválido en Cero

- **Dado** que la cuenta CA-000123 está activa y tiene un saldo de USD 100
- **Cuando** el cajero intenta registrar un deposito de USD 0 en la cuenta CA-000123
- **Entonces** el deposito queda rechazado
- **Y** el saldo de la cuenta CA-000123 se mantiene en USD 100

### Escenario 6 · Monto Inválido Negativo

- **Dado** que la cuenta CA-000123 esta activa y tiene un saldo de USD 100
- **Cuando** el cajero intenta registrar un deposito de USD -50 en la cuenta CA-000123
- **Entonces** el deposito queda rechazado
- **Y** el saldo de la cuenta CA-000123 se mantiene en USD 100

### Escenario 7 · Solicitud Repetida por Doble Click o Reintento

- **Dado** que el deposito de USD 250 en la cuenta CA-000123 con identificador de operacion OP-98765 ya fue confirmado
- **Cuando** la misma solicitud con identificador OP-98765 llega nuevamente por un doble click o reintento de red
- **Entonces** el monto no se abona por segunda vez en la cuenta CA-000123
- **Y** el cajero recibe la confirmacion y referencia del primer deposito registrado

### Escenario 8 · Falla del Sistema a Mitad de Operación

- **Dado** que el deposito de USD 250 en la cuenta CA-000123 esta en curso 
- **Cuando** ocurre una falla tecnica antes de completar el registro 
- **Entonces** la transacción se revierte por completo
- **Y** el saldo en la cuenta CA-000123 no sufre modificaciones 
- **Y** no se genera ningun movimiento parcial en el historial de la cuenta

### Escenario 9 · Deposito en la cuenta con saldo Inicial en Cero

- **Dado** que la cuenta CA-000456 esta activa y tiene un saldo de USD 0 
- **Cuando** el cajero registra un deposito de USD 80 en lacuenta CA-000456  
- **Entonces** la cuenta CA-000456 queda con un saldo disponible de USD 80 de forma inmediata

### Escenario 10 · Deposito con Valores Decimales

- **Dado** que la cuenta CA-000123 esta activa y tiene un saldo de USD 100.25 
- **Cuando** el cajero registra un deposito de USD 49.75 en la cuenta CA-000123 
- **Entonces** la cuenta CA-000123 queda con un saldo exacto de USD 150.00
- **Y** el movimiento refleja el monto exacto de USD 49.75 
