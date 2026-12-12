# PRD · Registrar un Depósito

-->

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Axis · Vector |
| Autores | Mariana Ospinal Burbano · Natalia Rodríguez Villamil · Eder Valero · Ángel David Díaz Pinilla |
| Estado | Borrador |
| Caso de uso | CU-006 Registrar un déposito |
| Requerimientos | RF-013, RF-016, RF-018, RF-019, RF-020 |
| Reglas de negocio | RN-002, RN-003, RN-005, RN-009, RN-010, RN-011, RN-012, RN-013, RN-014, RN-016, RN-024, RN-028, RN-046, RN-048, RN-049, RN-055 |
| Criterios del cliente | CA-002 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

La plataforma necesita registrar depósitos en cuentas habilitadas de forma confiable y trazable para reflejar los ingresos de fondos (importe y moneda) sin inconsistencias. Si se actualiza el saldo de una cuenta sin dejar asentado el movimiento o viceversa, el saldo queda descuadrado; y si el depósito no genera una referencia única, es imposible rastrear la operación ante un reclamo, auditoría o evitar que se aplique dos veces ante una solicitud repetida. 


## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **Cliente** Solicita o realiza un depósito hacia una cuenta para incrementar su saldo disponible.
- **Administrador Financiero** Registra o valida un depósito para atender una solicitud del cliente o gestionar el ingreso de fondos.

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como cliente, quiero depositar fondos en una cuenta habilitada, para aumentar el saldo disponible de forma clara y trazable.
- **H2.** Como Administrador financiero, quiero registrar un depósito en una cuenta válida, para dejar asentado el ingreso con su referencia correspondiente.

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

### Escenario 9 · Falla: solicitud repetida

- **Dado** que un depósito de USD 50.00 ya fue confirmado y la cuenta tiene saldo de USD 150.00
- **Cuando** llega otra vez la misma solicitud, por ejemplo por un doble clic o un reintento
- **Entonces** el depósito no se aplica por segunda vez y se devuelve el resultado original con la misma referencia
- **Y** el saldo sigue en USD 150.00

### Escenario 10 · Falla: rol sin permiso

- **Dado** que un analista financiero tiene sesión iniciada y existe una cuenta activa en USD con saldo de USD 100.00
- **Cuando** el analista intenta registrar un depósito de USD 50.00
- **Entonces** se le niega el acceso
- **Y** el saldo sigue en USD 100.00 y el intento denegado queda registrado

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-002 | Solo un cliente activo puede abrir cuentas u operar. (Escenario 7) |
| RN-003 | Un cliente inactivo o bloqueado no puede operar. (Escenario 7) |
| RN-005 | Solo una cuenta activa opera; una bloqueada solo se consulta y una cerrada no vuelve a abrirse. (Escenario 6) |
| RN-009 | El valor debe ser estrictamente positivo y estar en una moneda habilitada. (Escenarios 2 y 3) |
| RN-010 | Un valor no puede tener más decimales de los que admite su moneda. Propuesta. (Escenario 4) |
| RN-011 | Cada tipo de operación tiene un límite por moneda que el negocio puede ajustar. Propuesta. (Escenario 5) |
| RN-012 | Toda operación lleva una referencia única que indica su tipo y su fecha. (Escenario 1) |
| RN-013 | Si la misma solicitud llega dos veces, se aplica una sola vez y se responde con el resultado original. (Escenario 9) |
| RN-014 | Una operación rechazada no altera saldos y queda registrada con su código de rechazo. (Escenarios 2 a 10) |
| RN-016 | El saldo es la suma de los movimientos confirmados. (Escenario 1) |
| RN-024 | Las monedas iniciales son USD, COP, MXN y PEN, con 2 decimales. (Escenarios 4 y 8) |
| RN-028 | Los depósitos van en la moneda de la cuenta; la conversión solo ocurre en transferencias entre monedas distintas. Propuesta. (Escenario 8) |
| RN-046 | Cada rol accede solo a lo que necesita. (Escenario 10) |
| RN-048 | El permiso se verifica siempre al ejecutar la acción, aunque la opción esté oculta. (Escenario 10) |
| RN-049 | Toda operación queda registrada con quién, qué, cuándo y con qué resultado, también las rechazadas. (Escenarios 1 a 10) |
| RN-055 | Si una operación incumple varias reglas, se informa solo la primera según un orden fijo. Propuesta. (Ver pregunta abierta 5) |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->

- Retiros y transferencias entre cuentas. Dónde va: otros PRD de la lista de funcionalidades.
- Conversión de monedas en un depósito. Dónde va: PRD de transferencias entre monedas (RN-028).
- Reversar un depósito ya confirmado (RF-021, CU-016). Dónde va: otro PRD.
- Aviso al cliente por cada depósito (RF-091). Dónde va: entrega E3.
- Pantallas y flujo del portal para depositar (RF-070). Dónde va: entrega E2.
- Pagos de obligaciones por proveedor y su conciliación (CU-010, CU-012). Dónde va: otros PRD.
- Mover dinero real o conectarse a proveedores reales. Dónde va: ninguna, en esta etapa todo es simulado.

## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- ¿Cuál es el límite máximo por depósito en USD, COP, MXN y PEN? Lo decide el banco (DP-003, antes del 19 dic 2026).
- ¿Qué prefijo y formato tiene la referencia de un depósito? El análisis solo muestra `TRF-20270327-000123`; los escenarios asumen `DEP-`. Lo decide el Engineering Lead.
- ¿Puede el cliente registrar su propio depósito o solo el administrador financiero? La historia H1 dice cliente y los escenarios asumen administrador financiero. Lo decide el banco (DP-010, antes del 19 dic 2026).
- ¿El depósito queda confirmado de inmediato o pasa antes por pendiente (RF-020)? El Escenario 1 asume confirmación inmediata. Lo deciden el Engineering Lead y el banco.
- Si un depósito incumple varias reglas a la vez, ¿en qué orden se informan? Propuesta: permiso, estado del cliente, estado de la cuenta, moneda, valor mayor que cero, decimales, límite (RN-055). Lo decide el banco.

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-07 | Primera versión: problema, usuarios e historias | Mariana Ospinal Burbano |
| 2026-12-11 | Criterios de aceptación, reglas de negocio, fuera de alcance y preguntas abiertas | Natalia Rodríguez Villamil|
