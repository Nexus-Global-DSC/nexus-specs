# PRD · Ingresar a la plataforma

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Qubit |
| Autores | Andres Felipe Posada Valencia, Edison Norvey Luis Sanchez |
| Estado | Borrador |
| Caso de uso | CU-001 Autenticarse |
| Requerimientos | RF-002, RF-094 |
| Reglas de negocio | RN-049, RN-050, RN-051, RN-053 |
| Criterios del cliente | CA-019 |

## 1. Problema

El banco necesita verificar la identidad de cada cliente y de cada empleado antes de darle acceso a sus cuentas, a sus productos financieros o a sus herramientas de trabajo. Si esta verificación no existe o falla, el dinero de los clientes y las operaciones internas quedan expuestos a accesos no autorizados, suplantación de identidad y pérdidas financieras. Por eso, quien no demuestre quién es no debe poder entrar.

## 2. Usuarios

- **Cliente.** Ingresa con sus credenciales para consultar saldos, revisar movimientos y operar sus productos financieros.
- **Ejecutivo o gestor de banca.** Ingresa con su identidad corporativa para atender solicitudes de clientes y gestionar operaciones autorizadas.
- **Dirección empresarial.** Ingresa a su entorno ejecutivo para consultar la información financiera consolidada.
- **Operador de conciliación.** Ingresa con su perfil operativo para comparar los registros internos contra fuentes externas.
- **Analista financiero.** Ingresa con su perfil de consulta para ver reportes, indicadores y resultados analíticos.

## 3. Historias de usuario

- **H1.** Como cliente, quiero verificar mi identidad con mis credenciales y factores de seguridad, para consultar mis saldos, revisar mis movimientos y operar mis productos con la tranquilidad de que solo yo tengo acceso a mi dinero.
- **H2.** Como ejecutivo o gestor de banca, quiero iniciar sesión con mi identidad corporativa, para atender solicitudes de clientes y gestionar operaciones autorizadas sin comprometer la seguridad ni la trazabilidad de mis acciones.
- **H3.** Como dirección empresarial, quiero acceder de forma segura a mi entorno ejecutivo, para consultar la información financiera consolidada, los ingresos, los costos y los indicadores que respaldan la toma de decisiones del banco.
- **H4.** Como operador de conciliación, quiero autenticarme según mi perfil operativo, para comparar los registros internos contra fuentes externas manteniendo la integridad y la auditoría del proceso.
- **H5.** Como analista financiero, quiero ingresar con mi perfil de consulta autorizado, para ver los reportes y los indicadores que necesito y evaluar el desempeño financiero sin alterar datos operativos.

## 4. Criterios de aceptación

### Escenario 1 · Ingreso correcto

- **Dado** que el usuario `cliente01` está activo y no tiene intentos fallidos
- **Cuando** `cliente01` ingresa con su usuario y su contraseña correctos
- **Entonces** `cliente01` entra a la plataforma con una sesión abierta
- **Y** solo puede ver y hacer lo que permite su rol
- **Y** el ingreso queda registrado con el usuario, la fecha y el resultado

### Escenario 2 · Contraseña incorrecta

- **Dado** que el usuario `cliente01` está activo y no tiene intentos fallidos
- **Cuando** `cliente01` intenta ingresar con una contraseña incorrecta
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje dice que el usuario o la contraseña son incorrectos, sin decir cuál de los dos falló
- **Y** `cliente01` queda con 1 intento fallido
- **Y** el intento queda registrado con su resultado, sin guardar la contraseña

### Escenario 3 · Usuario que no existe

- **Dado** que no existe ningún usuario `cliente99`
- **Cuando** alguien intenta ingresar como `cliente99`
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje es el mismo del escenario 2, para no revelar si el usuario existe

### Escenario 4 · Quinto intento fallido

- **Dado** que el usuario `cliente01` está activo y tiene 4 intentos fallidos seguidos
- **Cuando** `cliente01` intenta ingresar otra vez con una contraseña incorrecta
- **Entonces** el ingreso queda rechazado
- **Y** `cliente01` queda bloqueado durante 15 minutos
- **Y** el bloqueo queda registrado con su motivo

### Escenario 5 · Usuario bloqueado por intentos

- **Dado** que el usuario `cliente01` fue bloqueado por intentos fallidos hace 5 minutos
- **Cuando** `cliente01` intenta ingresar con su usuario y su contraseña correctos
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje explica que el usuario está bloqueado temporalmente, sin mostrar información interna

### Escenario 6 · Usuario bloqueado por el administrador

- **Dado** que el usuario `ejecutivo01` tiene estado bloqueado
- **Cuando** `ejecutivo01` intenta ingresar con su usuario y su contraseña correctos
- **Entonces** el ingreso queda rechazado

### Escenario 7 · Cierre de sesión

- **Dado** que el usuario `cliente01` tiene una sesión abierta
- **Cuando** `cliente01` cierra su sesión
- **Entonces** la sesión queda cerrada
- **Y** para volver a consultar u operar, `cliente01` tiene que ingresar de nuevo

### Escenario 8 · Sesión vencida por falta de uso

- **Dado** que el usuario `cliente01` tiene una sesión abierta
- **Y** lleva sin usar la plataforma más del tiempo máximo permitido
- **Cuando** `cliente01` intenta consultar el saldo de una de sus cuentas
- **Entonces** la consulta queda rechazada porque la sesión venció
- **Y** `cliente01` tiene que ingresar de nuevo

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-000 | [Lo que la regla exige, en una frase.] |
| RN-000 | [Lo que la regla exige, en una frase.] |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->

- [Lo que no entra. Dónde va: otro PRD, otra entrega o ninguna.]

## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- [¿Pregunta?] Lo decide [quién].

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión, escrita en la sesión F0·2 | Andres Felipe Posada Valencia |
| 2026-12-10 | Criterios de aceptación y escenarios de falla | Edison Norvey Luis Sanchez |
