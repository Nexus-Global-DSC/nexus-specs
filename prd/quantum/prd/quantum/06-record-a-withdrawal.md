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

[AAAA-MM-DD]	Primera versión, escrita en la sesión F0·2	[Nombres]
