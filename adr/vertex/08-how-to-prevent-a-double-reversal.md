# ADR-V08 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-20 |
| Equipo · célula | Vertex · Prism |
| Autores | Eduardo Rivera Sumano, José Carlos López, Juan Camilo Franco Araujo |
| Relacionado | [PRD Reversar una operación](../../prd/vertex/08-reverse-a-transaction.md) · RF-020, RF-021 |

## La pregunta

**¿Cómo evitamos reversar dos veces la misma operación?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

Según los requerimientos RF-020, RF-021 y la regla RN-021, una operación confirmada solo puede reversarse una única vez mediante una nueva transacción de reverso, sin borrar ni modificar la original. Sin embargo, si dos administradores financieros intentan aprobar la misma solicitud al mismo tiempo, o si ocurren varios clics seguidos por fallas de conexión, existe el riesgo de que se procesen dos reversiones sobre la misma operación. Esto provocaría que el cliente reciba o pierda el dinero dos veces, además de generar confusión en el equipo al no saber con claridad si una operación ya está en proceso de reverso o si ya fue revertida.


## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: Lean RF-021 otra vez antes de elegir la primera opción. ¿Buscar antes alcanza si los dos administradores buscan en el mismo segundo? -->

### Opción A ·  Marcar la operación original como reversada
Añadir una etiqueta o campo directamente en la operación original para indicar que ya fue revertida y evitar que se procese de nuevo.


- **A favor:**  Es sencilla de entender y permite ver de inmediato en el registro original que esa operación ya fue revertida.

- **En contra:** Incumple directamente el RF-021, ya que exige modificar la operación original en lugar de dejarla intacta. Además, si dos administradores intentan aprobarla al mismo tiempo, ambos podrían leerla antes de que se marque.


### Opción B ·Revisar antes de crear el reverso
Hacer que el sistema busque en el historial si ya existe una reversión asociada a esa misma operación antes de permitir generar una nueva.


- **A favor:** No modifica la operación original (cumple con el RF-021) y evita duplicados cuando las solicitudes ocurren en momentos distintos.

- **En contra:** Aumenta la carga de consultas en el sistema y no es 100% segura: si dos administradores hacen clic en el mismo segundo, ambos revisan al mismo tiempo, no ven ningún reverso creado todavía y el sistema termina generando dos.


### Opción C · Garantizar un reverso único por operación (Clave de idempotencia)
Establecer una regla directa en la base de datos (usando un identificador único por cada operación original) para que el sistema rechace automáticamente cualquier
segundo intento de reversión.


- **A favor:** Ofrece la máxima seguridad sin modificar la operación original; incluso si llegan dos aprobaciones en el mismo milisegundo, el sistema bloquea la segunda automáticamente gracias a la clave única.

- **En contra:** Requiere definir claramente quién genera la clave, cómo se maneja el mensaje de rechazo en pantalla y por cuánto tiempo deben almacenarse estas claves en el sistema.

### Opción D · Bloquear el botón y mostrar el estado en pantalla
Deshabilitar el botón de aprobación apenas se hace clic y mostrar claramente en el panel si la reversión está "En proceso" o "Completada" para evitar confusiones en el
equipo.

- **A favor:** Es muy fácil de implementar y comprobar, mejora la experiencia visual del usuario y da visibilidad clara al equipo sobre qué solicitudes ya se están atendiendo.

- **En contra:** Por sí sola no garantiza seguridad total, ya que si dos administradores abren la misma solicitud al mismo tiempo en pantallas distintas (o si falla la conexión y se reenvía la petición por debajo), ambos podrían activar el proceso antes de que la pantalla se actualice.


### Opción E · Asignar un único Administrador financiero por solicitud
Delegar cada solicitud de reversión a un solo administrador responsable, evitando que dos personas del equipo la atiendan al mismo tiempo.

- **A favor:** Mejora el orden y la coordinación interna, ya que cada miembro del equipo sabe exactamente qué casos tiene a su cargo sin pisarse el trabajo con otros.

- **En contra:** Puede generar cuellos de botella y retrasos si un administrador se satura de solicitudes o se ausenta, además de que no evita que esa misma persona haga doble clic por error.

### Comparación

<!-- Turno 1. Escriban al menos tres criterios que salgan del contexto y comparen todas las opciones con ellos. -->

| Criterio | A | B | C |
|---|---|---|---|
| |  |  |  |

## 3. Decisión

<!-- Turno 2. Qué eligen y por qué. Digan también por qué no eligieron las otras. Al terminar, escriban el título. -->

## 4. Consecuencias

<!-- Turno 3. Lo que ganan y lo que aceptan pagar. Al menos una de cada una. -->

- **+**
- **−**

## 5. Preguntas abiertas

<!-- Turno 3. Lo que todavía falta decidir. Cada pregunta dice a quién le toca. -->

-

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión, sesión F0·3 | |
