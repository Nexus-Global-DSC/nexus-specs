PRD ·  Registrar un retiro 
Campo	Valor
Equipo · squad · célula
Quantum · Orbital · Plasma
Autores
Deimer Herrera
Mateo Beltran
Simon Cardona
Estado	Borrador
Caso de uso	[CU-000 Nombre del caso de uso]
Requerimientos	[RF-014, RF-016, RF-018]
Reglas de negocio	[RN-000, RN-000]
Criterios del cliente	[CA-000, CA-000]

1. Problema
El banco necesita tener la funcionalidad directa de poder supervisar los retiros que realizan los clientes bien sea, en efectivo o desde sus cuentas
bancarias para así mismo poder actualizar saldos y supervisar posibles fraudes, así de esa manera controlar sus finanzas.
Si actualmente esta funcionalidad no existiera habrían problemas graves desde la no supervisión de los saldos en las cuentas de los clientes, retiros
inconsistentes, no se podrían revisar los valores en las cuentas lo que generaría dificultad en los valores entregados para el cliente junto con la supervision
ante la superintendencia financiera.
Por esta razón el banco debe permitir supervisar cada retiro, validar que saldo disponible tiene el cliente, y actualizar automáticamente el saldo de la cuenta
cada que el cliente realice un movimiento.

2. Usuarios
Cliente del banco: Debe poder solicitar un retiro desde la plataforma bancaria, indicando exactamente el valor para que el sistema pueda calcular automáticamente
el saldo de su cuenta
Sistema bancario: Debe haber una plataforma donde el cliente pueda revisar su saldo actual y el saldo que le quedara disponible una vez realice un retiro para
así mismo poder controlar su flujo de caja
Seguridad bancaria: La plataforma debe tener un sistema adicional que verifique cuando un cliente realiza un retiro, constatando que el lo esta realizando para
así prevenir fraudes, adicional evitar que el cliente realice un retiro superior al saldo actual de su cuenta 

3. Historias de usuario
H1: Como cliente del banco, quiero tener una plataforma donde pueda tener el control de mi dinero poder realizar retiros y movimientos sin necesidad de ir a una sucursal
fisica, y realizar largas filas en un cajero automatico
H2: Como cliente del banco, quiero solicitar montos exactos para retirar mi dinero y que se actualicé mi saldo automáticamente una vez realice esta transacción para
así tener supervisión de mi cuenta bancaria
H3. Como sistema bancario, quiero validar la identidad del cliente mediante mecanismos de autenticación, para garantizar que únicamente el titular autorizado
pueda realizar retiros.
H4. Como sistema bancario, quiero verificar que el saldo disponible sea suficiente antes de aprobar un retiro, para evitar que se realicen operaciones sin fondos.
H5. Como sistema bancario, quiero generar un código de autorización para el retiro aprobado, para permitir que el cliente pueda reclamar el dinero en un punto
autorizado.
H6. Como cliente bancario, quiero consultar el estado y comprobante de mis retiros, para tener un registro de mis movimientos financieros.
H7. Como administrador del banco, quiero consultar y monitorear los retiros realizados por los clientes, para identificar operaciones inusuales y prevenir
posibles fraudes.

[2026-12-10]	Primera versión, escrita en la sesión F0·2	[Simon Cardona, Deimer Herrera, Mateo Beltran]

4. Criterios de aceptación

CA-001. Autenticación del cliente: El sistema debe solicitar las credenciales del cliente antes de permitir el acceso a la opción de retiros. Si los datos son incorrectos, debe impedir el acceso a la operación.

CA-002. Consulta de saldo: El sistema debe mostrar el saldo disponible de la cuenta antes de que el cliente realice una solicitud de retiro.

CA-003. Validación del monto: El sistema debe permitir ingresar el valor que el cliente desea retirar y verificar que sea un monto válido y mayor que cero.

CA-004. Validación de fondos: El sistema debe comprobar que el saldo disponible sea igual o superior al monto solicitado. Si no hay fondos suficientes, debe rechazar la operación.

CA-005. Confirmación del retiro: Antes de procesar la operación, el sistema debe mostrar el valor solicitado y permitir que el cliente confirme o cancele el retiro.

CA-006. Actualización del saldo: Cuando el retiro sea aprobado y procesado correctamente, el sistema debe descontar el valor correspondiente y actualizar el saldo disponible de la cuenta.

CA-007. Código de autorización: Cuando el retiro sea aprobado, el sistema debe generar un código único de autorización para identificar la operación.

CA-008. Comprobante de la operación: El sistema debe generar un comprobante con información del retiro, incluyendo fecha, monto, estado y código de autorización.

CA-009. Registro y monitoreo: El sistema debe guardar cada operación realizada para que el administrador autorizado pueda consultar los movimientos e identificar posibles actividades inusuales.

5. Error

E-001. Credenciales incorrectas: Si el cliente ingresa datos de autenticación incorrectos, el sistema debe impedir el acceso a la operación y mostrar un mensaje indicando que debe verificar sus credenciales.

E-002. Saldo insuficiente: Si el cliente solicita un retiro superior al saldo disponible, el sistema debe rechazar la operación e informar que no cuenta con fondos suficientes.

E-003. Monto inválido: Si el cliente ingresa un valor igual a cero, negativo o con un formato incorrecto, el sistema debe impedir que continúe con la solicitud.

E-004. Cuenta inactiva o bloqueada: Si la cuenta del cliente se encuentra bloqueada o inactiva, el sistema debe impedir la operación e informar que no es posible realizar el retiro.

E-005. Error de conexión: Si ocurre una interrupción en la comunicación con el sistema bancario, el retiro no debe procesarse hasta verificar el resultado de la operación.

E-006. Error al actualizar el saldo: Si ocurre un problema durante la actualización del saldo, el sistema debe evitar que la operación quede registrada de manera inconsistente y permitir verificar su estado.

E-007. Operación sospechosa: Si el sistema de seguridad identifica una actividad inusual, debe detener temporalmente la operación y solicitar las validaciones correspondientes antes de autorizar el retiro.

E-008. Código de autorización no generado: Si el retiro no puede generar un código de autorización, el sistema debe informar que la operación no ha sido completada y evitar entregar una confirmación de retiro exitosa.
   
6. Reglas de negocio

RN-001. Cuentas activas: El cliente debe tener una cuenta activa sin ningún tipo de bloqueo para poder ser manejada.

RN-002. Permisos y verificación: El cliente tiene que tener acceso al portal y ser verificado para poder hacer cualquier tipo de moviemiento.

RN-002. Saldo: El cliente debe tener saldo a favor para poder hacer movimientos de cualquier tipo a excepción de recibir montos, incluye 

RN-003. Conexión: El cliente debe tener acceso a una red segura y asegurar estabilidad en la conexión para nosotros poder asegurar el servicio correspondiente.

RN-004. Autorizaciones: El cliente debe autorizar cualquier tipo de movimiento siguiendo los estándares de seguridad los cuales se acordaron desde el inicio de la toma del servicio.

RN-005. Reportes: El cliente debe reportar cualquier anómalía que haya sucedido para poder iniciar procesos de investigación y seguimiento.

RN-006. Informes: El cliente debe recibir registros de los movimientos de dinero así como nosotros debemos entender el origen y la razón del movimiento con base en criterios legales.

7. Fuera de alcance

-Transferencias en monedas diferentes a las estipuladas en el contrato o acuerdo desde la apertura de la cuenta.
-Reversar operaciones ya confirmadas.
-Hacer movimientos que superen las cantidades legales estipulada por las leyes del país origen.
-Entregar información de otros usuarios, desarrolladores, trabajadores u otros 3eros partícipes de la creación/desarrollo del proyecto.
-Hacer retiros de montos que superen la cantidad disponible en la cuenta con fin de generar un "crédito".
-Reclamos por movimientos sin comprobantes, números de radicado o respaldos.

8. Preguntas abiertas

- ¿Cuántas transacciones tiene el cliente al día?
- ¿Cuáles son los puntos de retiro, tenemos alianzas con otras bancas?
- ¿Cuánto es le monto máximo de retiro?
- ¿Cuál es el monto máximo que puede tener una persona en su cuenta, tiene límites?
- ¿Cuál es el monto máximo que puede transferir un usuario a otro?
- ¿El cliente tendrá accesso a algún tipo de tecnología como apple pay o google pay para disponer de tajetas?
- ¿Cuanto es el monto mínimo que puede retirar el cliente?
