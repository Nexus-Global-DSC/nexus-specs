##PRD ·  Registrar un retiro 
| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Orbital · Plasma |
| Autores | Deimer Herrera, Mateo Beltran, Simon Cardona |
| Estado | Versión 1.0 |
| Caso de uso | [CU-000 Nombre del caso de uso] |
| Requerimientos | [RF-014, RF-016, RF-018] |
| Reglas de negocio | [RN-000, RN-000] |
| Criterios del cliente | [CA-000, CA-000] |

## 1. Problema
El banco necesita tener la funcionalidad directa de poder supervisar los retiros que realizan los clientes bien sea, en efectivo o desde sus cuentas
bancarias para así mismo poder actualizar saldos y supervisar posibles fraudes, así de esa manera controlar sus finanzas.
Si actualmente esta funcionalidad no existiera habrían problemas graves desde la no supervisión de los saldos en las cuentas de los clientes, retiros
inconsistentes, no se podrían revisar los valores en las cuentas lo que generaría dificultad en los valores entregados para el cliente junto con la supervision
ante la superintendencia financiera.
Por esta razón el banco debe permitir supervisar cada retiro, validar que saldo disponible tiene el cliente, y actualizar automáticamente el saldo de la cuenta
cada que el cliente realice un movimiento.

## 2. Usuarios
- Cliente del banco: Debe poder solicitar un retiro desde la plataforma bancaria, indicando exactamente el valor para que el sistema pueda calcular automáticamente
el saldo de su cuenta
- Sistema bancario: Debe haber una plataforma donde el cliente pueda revisar su saldo actual y el saldo que le quedara disponible una vez realice un retiro para
así mismo poder controlar su flujo de caja
- Seguridad bancaria: La plataforma debe tener un sistema adicional que verifique cuando un cliente realiza un retiro, constatando que el lo esta realizando para
así prevenir fraudes, adicional evitar que el cliente realice un retiro superior al saldo actual de su cuenta 

## 3. Historias de usuario
- H1: Como cliente del banco, quiero tener una plataforma donde pueda tener el control de mi dinero poder realizar retiros y movimientos sin necesidad de ir a una sucursal
fisica, y realizar largas filas en un cajero automatico
- H2: Como cliente del banco, quiero solicitar montos exactos para retirar mi dinero y que se actualicé mi saldo automáticamente una vez realice esta transacción para
así tener supervisión de mi cuenta bancaria
- H3. Como sistema bancario, quiero validar la identidad del cliente mediante mecanismos de autenticación, para garantizar que únicamente el titular autorizado
pueda realizar retiros.
- H4. Como sistema bancario, quiero verificar que el saldo disponible sea suficiente antes de aprobar un retiro, para evitar que se realicen operaciones sin fondos.
- H5. Como sistema bancario, quiero generar un código de autorización para el retiro aprobado, para permitir que el cliente pueda reclamar el dinero en un punto
autorizado.
- H6. Como cliente bancario, quiero consultar el estado y comprobante de mis retiros, para tener un registro de mis movimientos financieros.
- H7. Como administrador del banco, quiero consultar y monitorear los retiros realizados por los clientes, para identificar operaciones inusuales y prevenir
posibles fraudes.

[2026-12-10]	Primera versión, escrita en la sesión F0·2	[Simon Cardona, Deimer Herrera, Mateo Beltran]

## 4. Criterios de aceptación

### 4.1. Escenarios de aceptación

**CA-001. Autenticación del cliente:** El retiro solo puede ser solicitado por un cliente que haya sido autenticado correctamente.

**CA-002. Consulta de saldo:** Antes de procesar un retiro, el sistema debe permitir consultar el saldo disponible de la cuenta del cliente.

**CA-003. Validación del monto:** El sistema debe aceptar únicamente solicitudes de retiro cuyo monto sea un valor numérico mayor que cero.

**CA-004. Validación de fondos:** El retiro solo puede ser aprobado cuando el saldo disponible de la cuenta sea igual o superior al monto solicitado.

**CA-005. Confirmación del retiro:** El cliente debe poder confirmar o cancelar la solicitud antes de que se procese el retiro.

**CA-006. Actualización del saldo:** Una vez procesado correctamente el retiro, el saldo disponible de la cuenta debe reflejar el descuento del monto retirado.

**CA-007. Código de autorización:** Cada retiro aprobado debe contar con un código único que permita identificar la operación.

**CA-008. Comprobante de la operación:** Cada retiro procesado correctamente debe generar un comprobante que incluya la fecha, el monto, el estado de la operación y el código de autorización.

**CA-009. Registro y monitoreo:** Cada retiro debe quedar registrado para que el personal autorizado pueda consultar las operaciones realizadas y revisar posibles actividades inusuales.

### 4.2. Escenarios de error

**E-001. Credenciales incorrectas:** Cuando el cliente proporcione credenciales incorrectas, el sistema debe impedir la autenticación y no permitir que se inicie la solicitud de retiro.

**E-002. Saldo insuficiente:** Cuando el monto solicitado sea superior al saldo disponible, el sistema debe rechazar el retiro y conservar el saldo original de la cuenta.

**E-003. Monto inválido:** Cuando el cliente ingrese un monto igual a cero, negativo o que no corresponda a un valor numérico válido, el sistema debe rechazar la solicitud sin modificar el saldo.

**E-004. Cuenta inactiva o bloqueada:** Cuando la cuenta se encuentre inactiva o bloqueada, el sistema debe impedir que se procese el retiro.

**E-005. Error de conexión:** Cuando se interrumpa la comunicación durante el procesamiento del retiro, el sistema debe evitar confirmar la operación hasta verificar su resultado y el estado del saldo.

**E-006. Error al actualizar el saldo:** Cuando ocurra un fallo durante la actualización del saldo, el sistema debe evitar que el retiro quede registrado como exitoso si el descuento no se ha realizado correctamente.

**E-007. Operación sospechosa:** Cuando una operación sea identificada como sospechosa por los mecanismos de seguridad establecidos, el retiro debe permanecer sin aprobar hasta completar las verificaciones correspondientes.

**E-008. Código de autorización no generado:** Cuando no sea posible generar el código de autorización, el retiro no debe quedar confirmado como exitoso ni debe entregarse un comprobante de operación aprobada.
   
## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-001 | Reportes: El cliente debe reportar cualquier anomalía que haya sucedido para poder iniciar procesos de investigación y seguimiento. |
| RN-005 | Solo opera una cuenta activa: El cliente debe tener una cuenta activa sin ningún tipo de bloqueo para poder ser manejada. |
| RN-007 | Informes: El cliente debe recibir registros de los movimientos de dinero así como nosotros debemos entender el origen y la razón del movimiento con base en criterios legales. |
| RN-009 | Monto mayor a cero: El cliente solo puede hacer movimientos superiores a 0. |
| RN-012 | Referencia única: Cada movimiento, retiro o registro genera un número de referencia único. |
| RN-013 | Se aplica una sola vez: Todo movimiento genera un registro único y no genera duplicados. |
| RN-014 | Un rechazo no cambia el saldo y queda registrado: Todo movimiento fallido no altera el balance e igualmente genera un número de referencia para seguimiento. |
| RN-017 | Sin sobregiros: Los movimientos no deben ser superiores al saldo disponible. |
| RN-018 | Todo o nada: Todo movimiento se debe completar de inicio a fin, desde la salida de la cuenta origen hasta el recipiente, no debe quedar nada en el "aire". |


## 6. Fuera de alcance

- Transferencias en monedas diferentes a las estipuladas en el contrato o acuerdo desde la apertura de la cuenta.
- Reversar operaciones ya confirmadas.
- Hacer movimientos que superen las cantidades legales estipulada por las leyes del país origen.
- Entregar información de otros usuarios, desarrolladores, trabajadores u otros 3eros partícipes de la creación/desarrollo del proyecto.
- Hacer retiros de montos que superen la cantidad disponible en la cuenta con fin de generar un "crédito".
- Reclamos por movimientos sin comprobantes, números de radicado o respaldos.
- El cliente tiene que tener acceso al portal y ser verificado para poder hacer cualquier tipo de movimiento.

## 7. Preguntas abiertas

- ¿Cuántas transacciones tiene el cliente al día?
- ¿Cuáles son los puntos de retiro, tenemos alianzas con otras bancas?
- ¿Cuánto es el monto máximo de retiro?
- ¿Cuál es el monto máximo que puede tener una persona en su cuenta, tiene límites?
- ¿Cuál es el monto máximo que puede transferir un usuario a otro?
- ¿El cliente tendrá acceso a algún tipo de tecnología como apple pay o google pay para disponer de tarjetas?
- ¿Cuanto es el monto mínimo que puede retirar el cliente?

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión, escrita en la sesión F0·2: problema, usuarios e historias de usuario | Simon Cardona |
| 2026-12-11 | Criterios de aceptación | Deimer Herrera |
| 2026-12-11 | Reglas de negocio, fuera de alcance y preguntas abiertas | Mateo Beltrán |
| 2026-12-12 | Archivo movido a prd/quantum/06-record-a-withdrawal.md | Engineering Lead |
| 2026-12-14 | Ajustes de la revisión: formato de la plantilla, metadatos, criterios como escenarios y reglas con códigos del banco | Deimer Herrera, Mateo Beltrán |


