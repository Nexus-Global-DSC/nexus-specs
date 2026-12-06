# PRD · Transferir entre cuentas

> Ejemplo de referencia. Es la funcionalidad que diseñamos en la sesión F0·1 y que convertimos en PRD en la sesión F0·2. Úsalo para ver cómo se llena cada sección.

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Ejemplo del Engineering Lead |
| Autores | Engineering Lead |
| Estado | Ejemplo de referencia |
| Caso de uso | CU-008 Realizar una transferencia |
| Requerimientos | RF-015, RF-016, RF-017, RF-018, RF-019 |
| Reglas de negocio | RN-005, RN-009, RN-012, RN-013, RN-014, RN-017, RN-018, RN-019 |
| Criterios del cliente | CA-005, CA-006, CA-007 |

## 1. Problema

Los clientes necesitan mover saldo entre cuentas del banco. Si la salida de una cuenta y la entrada en la otra se registran por separado, una falla a mitad de camino deja dinero que salió y nunca llegó, o dinero que se descontó dos veces. El banco necesita que una transferencia se aplique completa o no se aplique, y que siempre se pueda encontrar por su referencia.

## 2. Usuarios

- **Cliente.** Transfiere desde una de sus cuentas.
- **Administrador financiero.** Registra una transferencia para atender la solicitud de un cliente.

## 3. Historias de usuario

- **H1.** Como cliente, quiero transferir dinero de una de mis cuentas a otra cuenta del banco, para mover mi saldo sin depender de un trámite manual.
- **H2.** Como administrador financiero, quiero registrar una transferencia entre dos cuentas, para atender la solicitud de un cliente.

## 4. Criterios de aceptación

### Escenario 1 · Transferencia confirmada

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Y** la cuenta AH-000456 está activa y tiene un saldo de USD 100
- **Cuando** el cliente transfiere USD 200 de AH-000123 a AH-000456
- **Entonces** AH-000123 queda con USD 300
- **Y** AH-000456 queda con USD 300
- **Y** la transferencia queda confirmada con una referencia única, por ejemplo TRF-20270327-000123

### Escenario 2 · Saldo insuficiente

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 50
- **Cuando** el cliente intenta transferir USD 200 de AH-000123 a AH-000456
- **Entonces** la transferencia queda rechazada
- **Y** ninguna de las dos cuentas cambia de saldo
- **Y** el rechazo queda registrado con su motivo

### Escenario 3 · Cuenta de destino bloqueada

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Y** la cuenta AH-000456 está bloqueada
- **Cuando** el cliente intenta transferir USD 200 de AH-000123 a AH-000456
- **Entonces** la transferencia queda rechazada
- **Y** ninguna de las dos cuentas cambia de saldo

### Escenario 4 · Origen y destino iguales

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Cuando** el cliente intenta transferir USD 200 de AH-000123 a AH-000123
- **Entonces** la transferencia queda rechazada

### Escenario 5 · Valor inválido

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Cuando** el cliente intenta transferir USD 0 de AH-000123 a AH-000456
- **Entonces** la transferencia queda rechazada
- **Y** ninguna de las dos cuentas cambia de saldo

### Escenario 6 · Solicitud repetida

- **Dado** que una transferencia de USD 200 de AH-000123 a AH-000456 ya fue confirmada
- **Cuando** la misma solicitud llega otra vez, por un doble clic o un reintento
- **Entonces** AH-000123 no se descuenta por segunda vez
- **Y** el cliente recibe el resultado de la primera solicitud

### Escenario 7 · Falla a mitad de camino

- **Dado** una transferencia de USD 200 de AH-000123 a AH-000456 en curso
- **Cuando** ocurre una falla antes de terminar
- **Entonces** ninguna de las dos cuentas cambia de saldo

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-005 | Solo una cuenta activa opera. |
| RN-009 | El importe es estrictamente positivo y está en una moneda habilitada. |
| RN-012 | Toda operación lleva una referencia única que indica su tipo y su fecha. |
| RN-013 | Si la misma solicitud llega dos veces, se aplica una sola vez y se responde con el resultado original. |
| RN-014 | Una operación rechazada no altera saldos y queda auditada. |
| RN-017 | No hay sobregiros: si el saldo no alcanza, la operación se rechaza. |
| RN-018 | Débito y crédito se confirman juntos o no se confirma ninguno. |
| RN-019 | Las cuentas de origen y destino son distintas. |

## 6. Fuera de alcance

- Transferencias entre cuentas de monedas distintas. Necesitan una tasa de cambio y van en el PRD de monedas y tasas (CA-018).
- Comisiones por transferencia (RN-029).
- Transferir a un beneficiario guardado (RF-088 a RF-090).
- El aviso al cliente cuando la transferencia se confirma (RF-091, entrega E3).
- Transferencias programadas, con código QR o hacia otros bancos. No están en los requerimientos v0.2.

## 7. Preguntas abiertas

- ¿Cuál es el monto máximo por transferencia? RN-011 dice que cada tipo de operación tiene un límite por moneda, pero faltan los montos. Lo decide el banco (DP-003).
- ¿Un cliente puede transferir a la cuenta de otro cliente sin tenerla guardada como beneficiario? Lo decide el Engineering Lead con el banco.
- Si una transferencia incumple dos reglas a la vez, ¿cuál se informa? RN-055 propone un orden fijo y espera aprobación.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-05 | Primera versión, escrita en la sesión F0·2 | Engineering Lead |
