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

