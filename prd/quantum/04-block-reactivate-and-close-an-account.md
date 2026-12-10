# PRD · Bloquear, reactivar y cerrar una cuenta

<!--
Cómo usar esta plantilla
1. Copia todo este archivo en prd/<team>/<number>-<feature>.md. Por ejemplo: prd/quantum/03-open-an-account.md.
2. Reemplaza todo lo que está entre corchetes [ ].
3. Borra estos comentarios cuando termines. No se ven en GitHub, pero ocupan espacio.
4. Mira prd/example-transfer-between-accounts.md para ver cada sección llena.

Un PRD dice qué se construye, para quién y cómo sabremos que quedó bien.
Nunca dice pantallas, tablas, clases ni tecnologías.
-->

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Pulse |
| Autores | Santiago Orozco, Javier Stiven Arrieta Alvear, Santiago Aguilera Ardila |
| Estado | Borrador |
| Caso de uso | Pendiente: crear los CU de bloquear, reactivar y cerrar una cuenta |
| Requerimientos | RF-009, RF-012 |
| Reglas de negocio | RN-005, RN-006 (propuesta, pendiente de aprobación del banco), RN-014, RN-045, RN-049 |
| Criterios del cliente | CA-020 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

El banco necesita decidir cuándo una cuenta puede operar: detenerla de forma temporal (bloquear), volver a habilitarla (reactivar) o terminarla para siempre (cerrar). Si esto no existe, una cuenta que no debe operar sigue moviendo dinero, o una cuenta se cierra con saldo o con operaciones en curso y deja dinero sin dueño. El banco también necesita que cada cambio de estado deje rastro de quién lo hizo y cuándo, y que lo que se rechaza no altere ningún saldo.

## 2. Usuarios

- **Administrador financiero.** Bloquea, reactiva y cierra las cuentas de los clientes.
- **Cliente.** Consulta su cuenta y su estado. Si la cuenta está bloqueada, la sigue viendo, pero no puede operar.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero bloquear una cuenta, para impedir que opere mientras el banco aclara la situación.
- **H2.** Como administrador financiero, quiero reactivar una cuenta bloqueada, para que el cliente vuelva a operar cuando ya no hay motivo para el bloqueo.
- **H3.** Como administrador financiero, quiero cerrar una cuenta que ya no se usa, para dejarla fuera de operación de forma definitiva sin perder su historial.
- **H4.** Como cliente, quiero consultar mi cuenta aunque esté bloqueada, para saber cuánto tengo y en qué estado está.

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
| 2026-12-07 | Encabezado del PRD | Santiago Orozco |
| 2026-12-10 | Problema, usuarios e historias de usuario | Santiago Orozco |
