# PRD - Consultar Saldos y Movimientos 
> Fase Inicial del PRD desarrollado por la celula Matrix.

| Campo | Valor |
|---|---|
| Equipo · squad · célula | [Vertex · Axis · Matrix] |
| Autores | Jean Carlos  - Jhon Romero - Mohammad Omais   |
| Estado | Borrador |
| Caso de uso | [CU-000 Nombre del caso de uso] |
| Requerimientos | [RF-000, RF-000] |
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

### Escenario 1 · [Camino principal]

- **Dado** que [estado inicial con datos concretos]
- **Y** [otra condición, si hace falta]
- **Cuando** [actor] [una sola acción]
- **Entonces** [resultado que se puede comprobar]
- **Y** [otro resultado, si hace falta]

### Escenario 2 · [Falla: qué regla no se cumple]

- **Dado** que [estado inicial con datos concretos]
- **Cuando** [actor] intenta [una sola acción]
- **Entonces** [la operación queda rechazada, o lo que corresponda]
- **Y** [lo que no debe cambiar]

### Escenario 3 · [Falla: qué regla no se cumple]

- **Dado** que [estado inicial con datos concretos]
- **Cuando** [actor] intenta [una sola acción]
- **Entonces** [resultado]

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
| [AAAA-MM-DD] | Primera versión, escrita en la sesión F0·2 | [Nombres] |