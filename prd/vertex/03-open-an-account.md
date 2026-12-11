# PRD · Abrir una cuenta

Abrir una cuenta es una de las primeras funcionalidades a entregar, originada como parte de los requerimientos funcionales.

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Node · Route |
| Autores | Francisco Pérez, ? |
| Estado | Borrador |
| Caso de uso | CU-004 Abrir una cuenta |
| Requerimientos | RF-007, RF-087 |
| Reglas de negocio | RN-004, RN-005, RN-006, RN-007, RN-008, RN-009 |
| Criterios del cliente | CA-001, CA-020 |

## 1. Problema

El banco Nexus Global DSC necesita crear cuentas asociadas a sus clientes en la moneda de su país origen para registrar transacciones o movimientos. Actualmente el admnistrador financiero debe consultar varia plataformas para saber qué pagó quién y cuando. De no contar con esta funcionalidad, esencial para un banco, sencillamente es imposible obtener en tiempo real el saldo actual de una obligación, y resulta muy completjo habilitar funcionalidades como notificaciones y conciliación automatizada.

## 2. Usuarios

- **Administrador financiero.** Registrar obligaciones y pagos asociados a clientes; supervisar todo el dinero y sus movimientos.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero crear una cuenta de un cliente, para registrar sus pagos y obligaciones y determinar su saldo.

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
| 2026-12-11 | Primera versión, agregando problema, usuarios e historias | Francisco Pérez |
