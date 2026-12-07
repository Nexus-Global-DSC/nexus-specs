# PRD · Registrar un Depósito

-->

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Axis · Vector |
| Autores | Mariana Ospinal Burbano · Natalia Rodríguez Villamil · Eder Valero · Ángel David Díaz Pinilla |
| Estado | Borrador |
| Caso de uso | CU-006 Registrar un déposito |
| Requerimientos | RF-013, RF-016, RF-018, RF-019, RF-020 |
| Reglas de negocio | RN-000, RN-000 PENDIENTE TURNO 2|
| Criterios del cliente | [CA-000, CA-000] PENDIENTE TURNO 3|

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

La plataforma necesita registrar depósitos en cuentas habilitadas de forma confiable y trazable para reflejar los ingresos de fondos (importe y moneda) sin inconsistencias. Si se actualiza el saldo de una cuenta sin dejar asentado el movimiento o viceversa, el saldo queda descuadrado; y si el depósito no genera una referencia única, es imposible rastrear la operación ante un reclamo, auditoría o evitar que se aplique dos veces ante una solicitud repetida. 


## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **Cliente** Solicita o realiza un depósito hacia una cuenta para incrementar su saldo disponible.
- **Administrador Financiero** Registra o valida un depósito para atender una solicitud del cliente o gestionar el ingreso de fondos.

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como cliente, quiero depositar fondos en una cuenta habilitada, para aumentar el saldo disponible de forma clara y trazable.
- **H2.** Como Administrador financiero, quiero registrar un depósito en una cuenta válida, para dejar asentado el ingreso con su referencia correspondiente.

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
