# PRD · Registrar un retiro

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Axis · Plane |
| Autores | Brandon Orozco, Laura Cardona |
| Estado | En revisión |
| Caso de uso | CU-007 Registrar un retiro |
| Requerimientos | RF-014, RF-016, RF-018 (asignados en `prd/README.md`); RF-012 y RF-019 (escenarios 3, 4 y 9) |
| Reglas de negocio | RN-002, RN-003, RN-005, RN-009, RN-010, RN-011, RN-012, RN-013, RN-014, RN-017, RN-024, RN-028 |
| Criterios del cliente | CA-003, CA-004 |

RF-012 y RF-019 no están asignados a esta funcionalidad, pero un retiro los tiene que cumplir. RF-012 impide operar sobre una cuenta bloqueada o cerrada (escenarios 3 y 4). RF-019 exige que una solicitud repetida se aplique una sola vez (escenario 9). Este PRD no los define: solo prueba que el retiro los respeta.

## 1. Problema

Los clientes necesitan retirar dinero de sus cuentas, y el administrador financiero necesita registrar un retiro ante la solicitud de un cliente. Si un retiro supera el saldo de la cuenta, el banco termina entregando plata que no existía y deja una cuenta en negativo. Si llega la misma solicitud dos veces, sea por reintento o fallo de conexión, el retiro se podría hacer dos veces, lo que haría que el cliente pierda plata y confianza en el banco. El banco necesita que un retiro nunca deje la cuenta en negativo, que se aplique una sola vez, aunque la solicitud llegue repetida, y que quede registrado con su monto, fecha y una referencia única para que el cliente y el administrador puedan identificarlo.

## 2. Usuarios

- **Cliente.** Retira o solicita el retiro de dinero de su cuenta.
- **Administrador financiero.** Registra un retiro ante la solicitud de un cliente.

## 3. Historias de usuario

- **H1.** Como cliente, quiero retirar dinero de mi cuenta, para disponer de él cuando lo necesite.
- **H2.** Como administrador financiero, quiero registrar un retiro en la cuenta de un cliente cuando este lo solicite, para atender su pedido.

## 4. Criterios de aceptación

### Escenario 1 · Retiro confirmado por el cliente

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa y tiene un saldo de USD 200
- **Cuando** el cliente retira USD 80 de AH-000123
- **Entonces** AH-000123 queda con USD 120
- **Y** el retiro queda confirmado con una referencia única que indica su tipo y su fecha

### Escenario 2 · Retiro registrado por el administrador financiero

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa y tiene un saldo de USD 600
- **Y** el titular solicitó retirar USD 100
- **Cuando** el administrador financiero registra un retiro de USD 100 en AH-000123
- **Entonces** AH-000123 queda con USD 500
- **Y** el retiro queda confirmado con una referencia única que indica su tipo y su fecha

### Escenario 3 · Cuenta bloqueada

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está bloqueada y tiene un saldo de USD 150
- **Cuando** el cliente intenta retirar USD 50 de AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 150
- **Y** el rechazo queda registrado con su motivo

### Escenario 4 · Cuenta cerrada

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está cerrada y tiene un saldo de USD 0
- **Cuando** el administrador financiero intenta registrar un retiro de USD 50 en AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 0
- **Y** el rechazo queda registrado con su motivo

### Escenario 5 · Saldo insuficiente

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa y tiene un saldo de USD 50
- **Cuando** el cliente intenta retirar USD 100 de AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 50
- **Y** el rechazo queda registrado con su motivo

### Escenario 6 · Valor en cero

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa y tiene un saldo de USD 900
- **Cuando** el administrador financiero intenta registrar un retiro de USD 0 en AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 900
- **Y** el rechazo queda registrado con su motivo

### Escenario 7 · Valor negativo

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa y tiene un saldo de USD 800
- **Cuando** el cliente intenta retirar USD -50 de AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 800
- **Y** el rechazo queda registrado con su motivo

### Escenario 8 · Decimales no admitidos

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa, en USD, y tiene un saldo de USD 900
- **Cuando** el administrador financiero intenta registrar un retiro de USD 10,005 (con tres decimales) en AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 900
- **Y** el rechazo queda registrado con su motivo

### Escenario 9 · Solicitud repetida

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa
- **Y** un retiro de USD 80 de AH-000123 ya fue confirmado
- **Y** la cuenta quedó con USD 120
- **Cuando** la misma solicitud llega otra vez, por un reintento
- **Entonces** AH-000123 sigue con USD 120
- **Y** el cliente recibe el resultado de la primera solicitud

### Escenario 10 · Cliente inactivo

- **Dado** que el titular de AH-000123 está inactivo y la cuenta está activa con un saldo de USD 800
- **Cuando** el administrador financiero intenta registrar un retiro de USD 100 en AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 800
- **Y** el rechazo queda registrado con su motivo

### Escenario 11 · Cliente bloqueado

- **Dado** que el titular de AH-000123 está bloqueado y la cuenta está activa con un saldo de USD 800
- **Cuando** el cliente intenta retirar USD 100 de AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 800
- **Y** el rechazo queda registrado con su motivo

### Escenario 12 · Moneda distinta a la de la cuenta

- **Dado** que el titular de AH-000123 está activo
- **Y** la cuenta AH-000123 está activa, en USD, y tiene un saldo de USD 550
- **Cuando** el administrador financiero intenta registrar un retiro de COP 40.000 en AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 550
- **Y** el rechazo queda registrado con su motivo

### Escenario 13 · Cuenta de otro cliente

- **Dado** que el titular de AH-000123 y el cliente que ordena el retiro están activos
- **Y** la cuenta AH-000123 pertenece a otro cliente, está activa y tiene un saldo de USD 800
- **Cuando** un cliente que no es su titular intenta retirar USD 100 de AH-000123
- **Entonces** el retiro queda rechazado
- **Y** AH-000123 sigue con USD 800
- **Y** el rechazo queda registrado con su motivo

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-002 | Solo un cliente activo opera. |
| RN-003 | Un cliente inactivo o bloqueado no puede operar. |
| RN-005 | Solo una cuenta activa se puede operar. |
| RN-009 | El importe es estrictamente positivo y está en una moneda habilitada. |
| RN-010 | Un valor no puede tener más decimales de los que admite su moneda. |
| RN-011 | Cada tipo de operación tiene un límite por moneda que el negocio puede ajustar. |
| RN-012 | Toda operación lleva una referencia única que indica su tipo y su fecha. |
| RN-013 | Si una misma solicitud llega dos veces, se aplica una sola vez y se responde con el resultado original. |
| RN-014 | Una operación rechazada no altera saldos y queda auditada con su código. |
| RN-017 | No hay sobregiros: si el saldo no alcanza, la operación se rechaza. |
| RN-024 | Las monedas iniciales son USD, COP, MXN y PEN, con 2 decimales. |
| RN-028 | Depósitos y retiros van en la moneda de la cuenta. |
## 6. Fuera de alcance

- Notificaciones al realizar un retiro (RF-091). Va en la entrega E3.
- La plataforma no entrega dinero: en esta etapa se opera con fondos simulados, sin mover dinero real. No va en ningún PRD.
- Ingreso seguro. Va en el PRD 01 · Ingresar a la plataforma.
- Consulta de saldo e historial (RF-011). Va en el PRD 07 · Consultar saldo y movimientos.

## 7. Preguntas abiertas

- ¿Los retiros tienen comisión? RF-036 dice que cada pago o transferencia tiene comisión, pero no nombra los retiros. Lo decide el banco (DP-007).
- ¿Cuál es el monto máximo por retiro? RN-011 dice que cada tipo de operación tiene un límite por moneda, pero faltan los montos. Lo decide el banco (DP-003).
- ¿El código de RN-014 identifica el motivo del rechazo que indica RF-085? ¿Hay un catálogo de códigos? Lo decide el Engineering Lead.
- ¿Qué formato tiene la referencia de un retiro? RN-012 solo muestra el ejemplo de transferencia (TRF-…). Lo decide el Engineering Lead.
- ¿Qué hace que dos solicitudes sean la misma? RN-013 habla de ello, pero no especifica qué las diferencia. Lo decide el Engineering Lead.
- Si un retiro incumple dos reglas a la vez, ¿cuál se informa? Por ejemplo, el retiro de una cuenta cerrada (escenario 4) incumple RN-005, porque la cuenta no está activa, y RN-017, porque su saldo es USD 0. RN-055 propone un orden fijo y espera aprobación. Lo deciden el Engineering Lead y el banco.
- ¿Qué regla impide que un cliente retire de una cuenta que no es suya (escenario 13)? RN-047 solo dice qué puede ver, y RF-003 (roles y permisos) no está asignado a ningún PRD de E1. Lo decide el Engineering Lead.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-11 | Primera versión: problema, usuarios e historias de usuario | Brandon Orozco |
| 2026-12-11 | Criterios de aceptación y reglas de negocio | Laura Cardona |
| 2026-12-11 | Fuera de alcance y preguntas abiertas; RN-024 en el encabezado | Brandon Orozco |
| 2026-12-17 | Correcciones de la revisión: se quitan los comentarios de la plantilla, se explica por qué entran RF-012 y RF-019, el escenario 9 nombra la cuenta y el estado pasa a «En revisión» | Brandon Orozco |
| 2026-12-17 | Se quita RN-047, que trata de lo que el cliente ve y no de lo que opera; la regla que respalda el escenario 13 queda como pregunta abierta | Brandon Orozco |