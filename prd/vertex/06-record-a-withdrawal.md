# PRD · Registrar un retiro

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Axis · Plane |
| Autores | Brandon Orozco, Laura Cardona |
| Estado | Borrador |
| Caso de uso | CU-007 Registrar un retiro |
| Requerimientos | RF-012, RF-014, RF-016, RF-018, RF-019 |
| Reglas de negocio | RN-002, RN-003, RN-005, RN-009, RN-010, RN-011, RN-012, RN-013, RN-014, RN-017, RN-028, RN-047 |
| Criterios del cliente | CA-003, CA-004 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

Los clientes necesitan retirar dinero de sus cuentas, y el administrador financiero necesita registrar un retiro ante la solicitud de un cliente. Si un retiro supera el saldo de la cuenta, el banco termina entregando plata que no existía y deja una cuenta en negativo. Si llega la misma solicitud dos veces, sea por reintento o fallo de conexión, el retiro se podría hacer dos veces, lo que haría que el cliente pierda plata y confianza en el banco. El banco necesita que un retiro nunca deje la cuenta en negativo, que se aplique una sola vez, aunque la solicitud llegue repetida, y que quede registrado con su monto, fecha y una referencia única para que el cliente y el administrador puedan identificarlo.

## 2. Usuarios

- **Cliente.** Retira o solicita el retiro de dinero de su cuenta.
- **Administrador financiero.** Registra un retiro ante la solicitud de un cliente.

## 3. Historias de usuario

- **H1.** Como cliente, quiero retirar dinero de mi cuenta, para disponer de él cuando lo necesite.
- **H2.** Como administrador financiero, quiero registrar un retiro en la cuenta de un cliente cuando este lo solicite, para atender su pedido.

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
| 2026-12-11 | Primera versión: problema, usuarios e historias de usuario | Brandon Orozco |
