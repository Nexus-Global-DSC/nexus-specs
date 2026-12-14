# PRD · Registrar un depósito

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Orbital · Photon |
| Autores | Juan Esteban Romo, Ivan Eliecer Beltran, Cristian Camilo Borja |
| Estado | En revisión |
| Caso de uso | CU-006 Registrar un depósito |
| Requerimientos | RF-013, RF-016, RF-018 |
| Reglas de negocio |RN-002, RN-005, RN-008, RN-009, RN-010, RN-011, RN-012, RN-013, RN-014, RN-016, RN-028, RN-052 |
| Criterios del cliente | CA-0002 |

## 1. Problema

El banco NEXUS GLOBAL DSC necesita centralizar el registro del dinero que un cliente deposita (depositos simulados en esta etapa) en su cuenta para que el saldo refleje lo que realmente entregó (esto debe quedar con una referencia única). Si esto no existe, los depósitos se anotan a mano, el saldo tarda en actualizarse o queda mal, y el cliente no puede usar su dinero ni comprobar que el banco lo recibió. Además, un depósito anotado dos veces o a medias deja al banco con saldos que no cuadran con el efectivo recibido.

## 2. Usuarios

- **Administrador financiero.** Recibe el dinero del cliente en la oficina y registra el depósito en la cuenta indicada.
- **Cliente.** Entrega el dinero y quiere ver reflejado el depósito en el saldo y en los movimientos de su cuenta.

## 3. Historias de usuario

- **H1.** Como Administrador financiero, quiero registrar el depósito que entrega un cliente en la cuenta que él indica, y generar una referencia única de seguimiento para que el dinero quede abonado sin trámites manuales.
- **H2.** Como cliente, quiero ver el depósito reflejado en el saldo de mi cuenta, para usar mi dinero apenas lo entrego.
- **H3.** Como cliente, quiero ver el depósito en los movimientos de mi cuenta, para comprobar cuánto deposité y cuándo,  junto con su referencia única, para tener certeza de que los fondos ingresaron correctamente sin tener que pedir comprobantes manuales.

## 4. Criterios de aceptación 

### Escenario 1 · Deposito Confirmado y Actualizacion de Saldo

- **Dado** que la cuenta CA-000123 está activa y tiene un saldo de USD 100
- **Cuando** el Administrador financiero registra un deposito en el efectivo de USD 250 en la cuenta CA-000123
- **Entonces** la cuenta CA-000123 queda con saldo de USD 350
- **Y** el deposito queda confirmado con una referencia unica, por ejemplo DEP-20261210-000123


### Escenario 2 · Consulta de Movimiento Tras Deposito

- **Dado** que se confirmo un deposito de UDS 250 en la cuenta CA-000123 con referencia DEP-20261210-000123
- **Cuando** el cliente consulta los movimientos de su cuenta CA-000123
- **Entonces** visualiza el registro del deposito por USD 250 con la fecha y hora exacta de la operacion
- **Y** el movimiento muestra la referencia DEP-20261210-000123

### Escenario 3 · Cuenta de destino Inexistente 

- **Dado** que la cuenta CA-000999 no existe en el sistema del banco
- **Cuando** el Administrador financiero intenta registrar un deposito de USD 100 en la cuenta CA-000999
- **Entonces** el deposito queda rechazado
- **Y** se informa al Administrador financiero que la cuenta indicada no es valida

### Escenario 4 · Cuenta de destino Bloqueada o Inactiva

- **Dado** que la cuenta CA-000456 esta bloqueada y tiene un saldo de USD 50
- **Cuando** el Administrador financiero intenta registrar un deposito de USD 200 en la cuenta CA-000456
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

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-001 | El sistema solo debe permitir depósitos en cuentas existentes y activas, rechazando cuentas inexistentes o bloqueadas sin alterar su saldo. |
| RN-002 | El monto del depósito debe ser mayor que cero y admitir valores decimales con precisión exacta. |
| RN-003 | Cada depósito confirmado debe generar una referencia única y quedar registrado en el historial con su monto, referencia y fecha/hora exactas. |
| RN-004 | El registro de depósitos debe ser idempotente, evitando duplicar abonos ante reintentos o dobles clics con el mismo identificador de operación. |
| RN-005 | La acreditación del depósito debe ser atómica y revertirse por completo ante fallas técnicas, sin dejar saldos alterados ni movimientos parciales. |

## 6. Fuera de alcance

- **Depósitos en moneda distinta a la de la cuenta:** Los depósitos siempre ingresan en la moneda nativa de la cuenta; las conversiones de moneda aplican únicamente a transferencias entre cuentas de distinta divisa (cubierto en `CU-008` / Módulo 8.5).
- **Movimiento de dinero real e integración con pasarelas/bancos reales:** En esta etapa todos los fondos y depósitos son simulados; la operación con dinero real queda fuera de alcance hasta contar con licencia bancaria (`DP-014`).
- **Pagos de obligaciones mediante proveedores externos:** El recaudo de obligaciones a través de Stripe, PayPal, Mercado Pago o dLocal pertenece a `CU-010` y `CU-011`.
- **Reversos de depósitos:** La anulación de una operación confirmada mediante un movimiento de reverso corresponde al caso de uso `CU-016`.
- **Notificaciones al cliente:** El envío de avisos automáticos por depósitos confirmados o rechazados corresponde a la entrega `E3` (`CU-018` / Módulo 8.10).

## 7. Preguntas abiertas

- ¿Cuáles son los montos límites máximos permitidos por operación y por moneda (USD, COP, MXN, PEN) para los depósitos? (`DP-003`, fecha límite 19 dic 2026). Lo decide **NEXUS GLOBAL DSC (Dirección / Operaciones y finanzas).
- ¿Cuál será la tarifa fija o porcentual de comisión aplicable a los depósitos, en caso de que aplique comisión para este tipo de operación? (`DP-007`, fecha límite 12 dic 2026). Lo decide **NEXUS GLOBAL DSC (Operaciones y finanzas).
- ¿Qué célula específica (Quantum o Vertex) asumirá la construcción de este caso de uso y quiénes serán los autores asignados en el repositorio? Lo decide **el Engineering Lead (Victor Olave).

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión del PRD para CU-006 (Registrar un depósito) basada en el Análisis de Negocio v0.2, se agregan problema, usuarios e historias de usuario | Cristian Camilo Borja |
| 2026-12-11 | Segunda versión del PRD para CU-006 (Registrar un depósito) basada en el Análisis de Negocio v0.2, se agrega criterios de aceptación y escenarios de falla |  Ivan Eliecer Beltran |
| 2026-12-11 | Tercera versión del PRD para CU-006 (Registrar un depósito) basada en el Análisis de Negocio v0.2, se agregan reglas de negocio, fuera de alcance y preguntas abiertas | Juan Esteban Romo |