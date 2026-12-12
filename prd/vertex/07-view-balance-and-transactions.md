# PRD - Consultar Saldos y Movimientos 
> Fase Inicial del PRD desarrollado por la celula Matrix.

| Campo | Valor |
|---|---|
| Equipo · squad · célula | [Vertex · Axis · Matrix] |
| Autores | Jean Carlos  - Jhon Romero - Mohammad Omais   |
| Estado | Borrador |
| Caso de uso | CU-005 · Consultar cuentas, saldos y movimientos |
| Requerimientos | RF-008, RF-010, RF-011 |
| Reglas de negocio | [RN-000, RN-000] |
| Criterios del cliente | [CA-000, CA-000] |


## 1. Problema

Los clientes de NEXUS GLOBAL DSC necesitan contar con información clara, precisa y confiable acerca de los saldos y movimientos de sus cuentas bancarias.

Sin un historial de movimientos consistente, los clientes tendrían dificultades para comprender las variaciones de sus saldos, verificar sus transacciones y mantener el control de sus finanzas.

Para Nexus, la falta de información financiera confiable dificultaría la trazabilidad de las operaciones, la atención de reclamaciones y la verificación de los saldos, afectando la confianza de los clientes en la entidad bancaria.

## 2. Usuarios
- **Cliente del banco** - El cliente tiene control de sus finanzas y la verificación de sus transacciones, consultando su saldo y movimientos.
- **Administrador financiero** - Verifica y respalda que la gestión de los movimientos para supervisar y verificar la consistencia de las operaciones.
- **Operador de conciliación** - Consulta que los registros y movimientos sean correctos detectando diferencias y errores entre los registros financieros.

## 3. Historias de usuario
- **H1** - Como cliente del banco, quiero consultar mis cuentas y saldos, para conocer mis recursos disponibles y planificar futuras finanzas.
- **H2** - Como cliente del banco, quiero consultar mis movimientos, para hacer control de ingresos y gastos en mi cuenta.
- **H3.** Como administrador financiero, quiero consultar los saldos y movimientos de las cuentas, para verificar la integridad de la información y supervisar las operaciones financieras.
- **H4.** Como operador de conciliación, quiero consultar los movimientos registrados, para identificar diferencias entre los registros del banco y los reportes de los proveedores de pago.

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

### Escenario 1 · Camino principal: consultar saldo y movimientos

- **Dado** que el cliente tiene la sesión iniciada
- **Y** tiene una cuenta de ahorros activa con saldo de $1.500.000 COP y 3 movimientos registrados
- **Cuando** el cliente abre el detalle de su cuenta
- **Entonces** ve el saldo disponible de $1.500.000 COP con la fecha y hora de su última actualización
- **Y** ve sus 3 movimientos ordenados del más reciente al más antiguo, cada uno con fecha, descripción, monto y tipo (débito o crédito)

### Escenario 2 · Filtrar movimientos por rango de fechas

- **Dado** que el cliente está viendo una cuenta con 10 movimientos, de los cuales 4 son del mes actual
- **Cuando** el cliente filtra los movimientos por el rango del primero al último día del mes actual
- **Entonces** la lista muestra solo los 4 movimientos de ese rango
- **Y** el saldo mostrado no cambia

### Escenario 3 · Falla: cuenta sin movimientos

- **Dado** que el cliente tiene una cuenta recién abierta con saldo de $0 COP y ningún movimiento
- **Cuando** el cliente abre el detalle de la cuenta
- **Entonces** ve el saldo de $0 COP y el mensaje "Aún no tienes movimientos"
- **Y** no se muestra ningún error

### Escenario 4 · Falla: servicio de consulta no disponible

- **Dado** que el cliente tiene la sesión iniciada y el servicio que entrega los saldos no responde
- **Cuando** el cliente intenta consultar el saldo de su cuenta
- **Entonces** ve el mensaje "No pudimos consultar tu saldo, intenta de nuevo" y un botón para reintentar
- **Y** no se muestra un saldo anterior como si fuera el saldo actual

### Escenario 5 · Falla: sesión expirada

- **Dado** que la sesión del cliente venció por inactividad
- **Cuando** el cliente intenta abrir el saldo o los movimientos de su cuenta
- **Entonces** el sistema lo envía a iniciar sesión
- **Y** no se muestra ningún dato de la cuenta hasta que se autentique

### Escenario 6 · Falla: rango de fechas inválido

- **Dado** que el cliente está viendo los movimientos de una cuenta
- **Cuando** el cliente intenta filtrar con fecha inicial 15 de diciembre y fecha final 1 de diciembre
- **Entonces** ve el mensaje "El rango de fechas no es válido"
- **Y** la lista anterior se conserva sin cambios

- ### Escenario 7 · Falla: acceso a una cuenta sin permiso

- **Dado** que un cliente tiene la sesión iniciada y solo es titular de la cuenta A
- **Cuando** intenta consultar el saldo y los movimientos de la cuenta B, que pertenece a otro cliente
- **Entonces** el sistema rechaza la consulta y no muestra ningún dato de la cuenta B
- **Y** el intento rechazado queda registrado con el usuario, la cuenta consultada y la fecha y hora

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-016 | El saldo es la suma de los movimientos confirmados. (Escenarios 1, 2 y 3) |
| RN-046 | Cada rol accede solo a lo que necesita. (Escenario 7) |
| RN-048 | El permiso se verifica siempre al ejecutar la acción. (Escenario 7) |
| RN-049 | Los eventos importantes quedan registrados, también los intentos rechazados. (Escenario 7) |
| RN-051 | La sesión vence después de un período de inactividad. (Escenario 5) |
| RN-053 | Los mensajes de error explican qué ocurrió sin revelar información interna. Propuesta. (Escenarios 4 y 6) |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->
- Depósitos y retiros. Van en los PRD 05 y 06.
- Bloquear, reactivar o cerrar cuentas. Va en el PRD 04.
- Reversar operaciones. Va en el PRD 08.
- Comparar movimientos contra reportes de proveedores de pago. Este PRD solo permite consultarlos.
## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- [¿Pregunta?] Lo decide [quién].
- ¿Cuántos movimientos se entregan por consulta? Lo decide el Engineering Lead.
- ¿Las operaciones pendientes o rechazadas aparecen en el historial? Lo decide el banco.
- ¿El titular puede consultar una cuenta bloqueada o cerrada con las mismas condiciones que una activa? Lo decide el banco.
- ¿Qué criterios del cliente (CA) aplican a esta consulta? Lo decide el Engineering Lead.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| [2026-12-10] | Desarrollo de la Fase 01 | Jhon Romero |
| [2026-12-10] | Criterios De Aceptación (Fase 02) | Mohammad Omais|
| 2026-12-12 | Reglas de negocio, fuera de alcance y preguntas abiertas (Fase 03)| Jean Carlos |
