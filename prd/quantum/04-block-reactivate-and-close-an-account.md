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

<!--
Qué necesita el banco y qué pasa si esto no existe.
Dos a cuatro frases. Alguien que no estuvo en clase debe entenderlo.
-->

[Qué necesita el banco. Qué sale mal hoy, o qué saldría mal, si esta funcionalidad no existe.]

## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **[Actor].** [Qué hace con esta funcionalidad.]
- **[Actor].** [Qué hace con esta funcionalidad.]

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como [actor], quiero [lo que quiere lograr], para [por qué le importa].
- **H2.** Como [actor], quiero [lo que quiere lograr], para [por qué le importa].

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
