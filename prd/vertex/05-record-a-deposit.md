# PRD · Registrar un depósito


| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Axis · Vector |
| Autores | Mariana Ospinal Burbano · Natalia Rodríguez Villamil |
| Estado | Propuesto |
| Caso de uso | CU-006 Registrar un depósito |
| Requerimientos | RF-013, RF-016, RF-018 |
| Reglas de negocio | RN-002, RN-003, RN-005, RN-009, RN-010, RN-011, RN-012, RN-014, RN-016, RN-024, RN-028, RN-046, RN-048, RN-049, RN-055 |
| Criterios del cliente | CA-002 |


## 1. Problema

Los clientes necesitan depositar dinero en sus cuentas para incrementar su saldo disponible, y el administrador financiero necesita registrar un depósito para dejar asentado ese ingreso de fondos de forma confiable.
Si se actualiza el saldo de una cuenta sin registrar el movimiento correspondiente o viceversa, el saldo queda descuadrado frente a los movimientos confirmados y se pierde la confianza en la información. Si llega la misma solicitud dos veces, por ejemplo por un reintento o un doble clic, el depósito podría aplicarse dos veces y alterar el saldo indebidamente. La plataforma necesita que registrar un depósito sea seguro y trazable, que el saldo coincida siempre con los movimientos confirmados y que cada operación quede registrada con su monto, moneda, fecha y una referencia única para poder rastrearla ante un reclamo o una auditoría.


## 2. Usuarios

- **Cliente** Solicita o realiza un depósito hacia una cuenta para incrementar su saldo disponible.
- **Administrador Financiero** Registra o valida un depósito para atender una solicitud del cliente o gestionar el ingreso de fondos.

## 3. Historias de usuario


- **HU1.** Como cliente, quiero depositar fondos en una cuenta habilitada, para aumentar el saldo disponible de forma clara y trazable.
- **HU2.** Como Administrador financiero, quiero registrar un depósito en una cuenta válida, para dejar asentado el ingreso con su referencia correspondiente.

## 4. Criterios de aceptación

### Escenario 1 · Camino principal: depósito exitoso

- **Dado** que existe un cliente activo con una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el administrador financiero registra un depósito de USD 50.00 en esa cuenta
- **Entonces** el depósito queda confirmado y el saldo de la cuenta pasa a USD 150.00
- **Y** el depósito recibe una referencia única que indica su tipo y su fecha, por ejemplo `DEP-20270327-000123`
- **Y** el movimiento aparece de primero en el historial de la cuenta, con tipo, fecha, valor, moneda, estado y referencia
- **Y** el evento queda registrado con quién, qué, cuándo y con qué resultado

### Escenario 2 · Falla: valor en cero

- **Dado** que existe una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el administrador financiero intenta registrar un depósito de USD 0.00
- **Entonces** el depósito se rechaza con un mensaje que indica que el valor debe ser mayor que cero
- **Y** el saldo sigue en USD 100.00 y el intento queda registrado con su código de rechazo

### Escenario 3 · Falla: valor negativo

- **Dado** que existe una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el administrador financiero intenta registrar un depósito de USD -20.00
- **Entonces** el depósito se rechaza con un mensaje que indica que el valor debe ser mayor que cero
- **Y** el saldo sigue en USD 100.00 y el intento queda registrado

### Escenario 4 · Falla: más decimales de los permitidos

- **Dado** que existe una cuenta activa en USD
- **Cuando** el administrador financiero intenta registrar un depósito de USD 10.505
- **Entonces** el depósito se rechaza con un mensaje que indica que el USD admite 2 decimales
- **Y** el saldo no cambia

### Escenario 5 · Falla: valor por encima del límite

- **Dado** que existe una cuenta activa en USD y un límite de depósito definido para USD (monto pendiente, ver preguntas abiertas)
- **Cuando** el administrador financiero intenta registrar un depósito mayor a ese límite
- **Entonces** el depósito se rechaza con un mensaje que indica el límite permitido
- **Y** el saldo no cambia

### Escenario 6 · Falla: cuenta bloqueada o cerrada

- **Dado** que existe una cuenta en USD con estado bloqueada y saldo de USD 100.00
- **Cuando** el administrador financiero intenta registrar un depósito de USD 50.00
- **Entonces** el depósito se rechaza con un mensaje que indica que la cuenta no puede operar
- **Y** el saldo sigue en USD 100.00, la cuenta se puede seguir consultando y el rechazo queda registrado

### Escenario 7 · Falla: cliente inactivo o bloqueado

- **Dado** que existe un cliente con estado inactivo y una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el administrador financiero intenta registrar un depósito de USD 50.00 en esa cuenta
- **Entonces** el depósito se rechaza porque el cliente no puede operar
- **Y** el saldo sigue en USD 100.00

### Escenario 8 · Falla: moneda distinta a la de la cuenta

- **Dado** que existe una cuenta activa en USD
- **Cuando** el administrador financiero intenta registrar un depósito de COP 100,000.00
- **Entonces** el depósito se rechaza con un mensaje que indica que el depósito debe hacerse en la moneda de la cuenta
- **Y** no se hace ninguna conversión y el saldo no cambia

### Escenario 9 · Falla: rol sin permiso

- **Dado** que un analista financiero tiene sesión iniciada y existe una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el analista intenta registrar un depósito de USD 50.00
- **Entonces** se le niega el acceso
- **Y** el saldo sigue en USD 100.00 y el intento denegado queda registrado

## 5. Reglas de negocio


| Regla | Qué exige |
|---|---|
| RN-002 | Solo un cliente activo puede abrir cuentas u operar. (Escenario 7) |
| RN-003 | Un cliente inactivo o bloqueado no puede operar. (Escenario 7) |
| RN-005 | Solo una cuenta activa opera; una bloqueada solo se consulta y una cerrada no vuelve a abrirse. (Escenario 6) |
| RN-009 | El valor debe ser estrictamente positivo y estar en una moneda habilitada. (Escenarios 2 y 3) |
| RN-010 | Un valor no puede tener más decimales de los que admite su moneda. Propuesta. (Escenario 4) |
| RN-011 | Cada tipo de operación tiene un límite por moneda que el negocio puede ajustar. Propuesta. (Escenario 5) |
| RN-012 | Toda operación lleva una referencia única que indica su tipo y su fecha. (Escenario 1) |
| RN-014 | Una operación rechazada no altera saldos y queda registrada con su código de rechazo. (Escenarios 2 a 9) |
| RN-016 | El saldo es la suma de los movimientos confirmados. (Escenario 1) |
| RN-024 | Las monedas iniciales son USD, COP, MXN y PEN, con 2 decimales. (Escenarios 4 y 8) |
| RN-028 | Los depósitos van en la moneda de la cuenta; la conversión solo ocurre en transferencias entre monedas distintas. Propuesta. (Escenario 8) |
| RN-046 | Cada rol accede solo a lo que necesita. (Escenario 9) |
| RN-048 | El permiso se verifica siempre al ejecutar la acción, aunque la opción esté oculta. (Escenario 9) |
| RN-049 | Toda operación queda registrada con quién, qué, cuándo y con qué resultado, también las rechazadas. (Escenarios 1 a 9) |
| RN-055 | Si una operación incumple varias reglas, se informa solo la primera según un orden fijo. Propuesta. (Ver pregunta abierta 5) |

## 6. Fuera de alcance


- Retiros y transferencias entre cuentas. Dónde va: otros PRD de la lista de funcionalidades.
- Conversión de monedas en un depósito. Dónde va: PRD de transferencias entre monedas (RN-028).
- Reversar un depósito ya confirmado (RF-021, CU-016). Dónde va: otro PRD.
- Aviso al cliente por cada depósito (RF-091). Dónde va: entrega E3.
- Pantallas y flujo del portal para depositar (RF-070). Dónde va: entrega E2.
- Pagos de obligaciones por proveedor y su conciliación (CU-010, CU-012). Dónde va: otros PRD.
- Mover dinero real o conectarse a proveedores reales. Dónde va: ninguna, en esta etapa todo es simulado.

## 7. Preguntas abiertas


- ¿Cuál es el límite máximo por depósito en USD, COP, MXN y PEN? Lo decide el banco (DP-003, antes del 19 dic 2026).
- ¿Qué prefijo y formato tiene la referencia de un depósito? El análisis solo muestra `TRF-20270327-000123`; los escenarios asumen `DEP-`. Lo decide el Engineering Lead.
- ¿Puede el cliente registrar su propio depósito o solo el administrador financiero? La historia H1 dice cliente y los escenarios asumen administrador financiero. Lo decide el banco (DP-010, antes del 19 dic 2026).
- ¿El depósito queda confirmado de inmediato o pasa antes por pendiente? El Escenario 1 asume confirmación inmediata. Lo deciden el Engineering Lead y el banco.
- Si un depósito incumple varias reglas a la vez, ¿en qué orden se informan? Propuesta: permiso, estado del cliente, estado de la cuenta, moneda, valor mayor que cero, decimales, límite (RN-055). Lo decide el banco.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-07 | Primera versión: problema, usuarios e historias | Mariana Ospinal Burbano |
| 2026-12-11 | Criterios de aceptación, reglas de negocio, fuera de alcance y preguntas abiertas | Natalia Rodríguez Villamil|
| 2026-12-12 | Ajustes de forma tras la revisión: metadatos, título y comentarios de la plantilla | Natalia Rodríguez Villamil |
| 2026-12-16 | Refinamiento del planteamiento del problema y ajuste de etiquetas de historias de usuario (H1/H2 a HU1/HU2) | Mariana Ospinal Burbano |
| 2026-12-18 | Cambio de estado de "en revisión" a "propuesto" | Mariana Ospinal Burbano |
