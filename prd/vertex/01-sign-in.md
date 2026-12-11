# PRD · Ingreso a la plataforma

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
| Equipo · squad · célula | Vertex · Node · Graph] |
| Autores | Cristian Quesada Cossio · Adriano Figueroa Albarracin · Nelson Andres Montaño Panameño|
| Estado | Borrador |
| Caso de uso | CU-001 Autenticarse cualquier usuario |
| Requerimientos | RF-002, RF-094 |
| Reglas de negocio | RN-049, RN-050, RN-051, RN-053 |
| Criterios del cliente | CA-019 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

<!--
Qué necesita el banco y qué pasa si esto no existe.
Dos a cuatro frases. Alguien que no estuvo en clase debe entenderlo.
-->

<!--[Qué necesita el banco. Qué sale mal hoy, o qué saldría mal, si esta funcionalidad no existe.] -->
El objetivo de la funcionalidad es permitir que los usuarios ingresen a NEXUS GLOBAL DSC mediante usuario y contraseña. Para ello, la plataforma debe validar las credenciales y el estado de la cuenta, permitir o rechazar el acceso según el resultado y gestionar la sesión, incluyendo el cierre manual y automático por inactividad.

Si esta funcionalidad no existe habrían diferentes riesgos como exposición de datos sensibles, suplantación de identidad,
fraude y falta de trazabilidad.

## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **Cualquier usuario.** Ingresar a NEXUS GLOBAL DSC

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero **ingresar** a la plataforma mediante mi usuario y contraseña, para acceder de manera segura a las funcionalidades disponibles según mi perfil.
- **H2.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **cerrar** mi sesión cuando lo desee y que esta finalice automáticamente después de un período de inactividad, para **proteger** el acceso a mi cuenta.
- **H3.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero que la plataforma **rechace** el ingreso cuando mis credenciales sean incorrectas, para **proteger** mi cuenta frente a intentos de acceso no autorizados.
- **H4.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero que mi cuenta se **bloquee** temporalmente después de cinco intentos fallidos de autenticación, para **protegerla** frente a intentos de acceso no autorizados.
- **H5.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **cerrar** mi sesión cuando lo desee, para **proteger** el acceso a mi cuenta y a la información bancaria.
- **H6.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **finalizar** todas mis sesiones activas desde un dispositivo, para **evitar** que otras personas puedan acceder a mi cuenta desde sesiones que hayan quedado abiertas. **(Por revisar)**
- **H7.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero que mi sesión se **cierre** automáticamente después de un período de inactividad, para **evitar** que personas no autorizadas accedan a mi cuenta y a mi información bancaria.
- **H8.** Como **usuario no autenticado de NEXUS GLOBAL DSC**, quiero que la plataforma **impida** el acceso a las funcionalidades internas sin una autenticación válida, para **evitar** que personas no autorizadas puedan acceder a información bancaria o realizar operaciones sin identificarse.
- **H9.** Como usuario **registrado de NEXUS GLOBAL DSC**, quiero que la plataforma no permita **continuar** intentando iniciar sesión después de cinco intentos fallidos de autenticación, para **evitar** que mi cuenta quede expuesta a intentos de acceso no autorizados.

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
