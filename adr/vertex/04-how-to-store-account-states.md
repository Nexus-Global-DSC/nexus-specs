# ADR-V04 · Una cuenta tiene un solo estado, cambia solo por transiciones permitidas y cada cambio o intento queda registrado

| Campo           | Valor                                                                                                                                                                 |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Estado          | Propuesto                                                                                                                                                             |
| Fecha           | 2026-12-12                                                                                                                                                            |
| Equipo · célula | Vertex · Mesh                                                                                                                                                         |
| Autores         | Cristian Vivas · Sebastian Vallejo (@Lichundead) · Juliana Benavides · Ehinar Culchac                                                                                 |
| Relacionado     | [PRD Bloquear, reactivar y cerrar una cuenta](../../prd/vertex/04-block-reactivate-and-close-an-account.md) · RF-009, RF-012 · RN-005, RN-006, RN-014, RN-045, RN-049 |

## La pregunta

**¿Cómo se guardan los estados de una cuenta y los cambios permitidos?**

## 1. Contexto

RF-009: una cuenta puede estar activa, bloqueada o cerrada. Bloquear se puede revertir; cerrar no, y solo se cierra con saldo cero. RF-012: sobre una cuenta bloqueada o cerrada no se opera, pero sí se consulta.

Por ejemplo, si la cuenta **AH-000123** está `activa` con un saldo de **USD 500** y el administrador financiero la bloquea, la cuenta debe seguir teniendo USD 500, no debe permitir retiros ni depósitos, pero el cliente debe poder consultar su saldo y movimientos. Si luego se intenta cerrar una cuenta con saldo de **USD 10** o con una operación pendiente, el cambio debe rechazarse y quedar registrado. Además, las reglas del PRD exigen que el historial de cambios no se borre y que quede trazabilidad de quién hizo qué, cuándo y con qué resultado (incluidos los intentos rechazados).

Esta funcionalidad entra en la primera entrega, así que cuenta cuánto trabajo pide construirla. Además, el banco podría agregar más adelante un estado como "en revisión" o "congelada". Y la condición de cerrar solo sin operaciones pendientes (RN-006) puede cambiar, porque el banco todavía no la aprueba.

## 2. Opciones consideradas

### Opción A · Varios indicadores

Un sí o no para bloqueada y otro para cerrada.

- **A favor:**
  - Es rápido y sencillo de implementar al principio si solo se agregan dos columnas booleanas (`bloqueada`, `cerrada`).
  - Permite consultar directamente si una cuenta está bloqueada o cerrada con una condición simple.
- **En contra:**
  - Permite estados inválidos o imposibles de negocio, como que una cuenta quede `bloqueada = true` y `cerrada = true` al mismo tiempo.
  - No guarda por sí sola quién cambió el estado, cuándo ni por qué (no cumple auditoría).
  - Si en el futuro el banco agrega un nuevo estado (por ejemplo, "en revisión" o "congelada"), tocaría seguir agregando columnas booleanas y complicando la lógica.

### Opción B · Un solo estado con transiciones permitidas

Un estado de una lista cerrada y una tabla de qué cambios se permiten: activa a bloqueada, bloqueada a activa, activa a cerrada.

- **A favor:**
  - Evita estados contradictorios: una cuenta solo puede estar en un único estado a la vez (`activa`, `bloqueada` o `cerrada`).
  - Garantiza las reglas de negocio mediante la tabla de transiciones (por ejemplo, impide pasar de `cerrada` a `activa`).
  - Es fácil de extender si en el futuro se agregan nuevos estados sin cambiar la estructura de la tabla principal.
- **En contra:**
  - Al sobrescribir el campo de estado, se pierde el historial: no se sabe cuándo cambió, quién lo hizo ni por qué.
  - No cumple con los requisitos de trazabilidad y auditoría del PRD (RN-045 y RN-049) cuando alguien pregunta por el pasado de la cuenta.

### Opción C · Estado más historial de cambios

Lo mismo que la anterior, y además cada cambio queda registrado con fecha, motivo y quién lo hizo.

- **A favor:**
  - Impide estados inválidos porque mantiene un único estado actual y la tabla de transiciones permitidas.
  - Cumple con la auditoría y trazabilidad (RN-045 y RN-049): conserva quién cambió el estado, cuándo y por qué, sin borrar el historial.
  - Permite responder reclamos o revisiones posteriores sin afectar la velocidad de consulta del estado actual.
- **En contra:**
  - Requiere más trabajo de diseño y desarrollo (una estructura adicional para el historial y lógica para guardar ambos registros de forma consistente).
  - Consume más espacio de almacenamiento a medida que crecen los cambios de estado en el tiempo.

### Comparación

| Criterio                                                      | A (Indicadores)     | B (Un estado) | C (Estado + historial) |
| ------------------------------------------------------------- | ------------------- | ------------- | ---------------------- |
| Evita estados inválidos (ej. bloqueada y cerrada a la vez)    | No                  | Sí            | Sí                     |
| Controla transiciones permitidas (ej. cerrada no se reactiva) | Difícil de asegurar | Sí            | Sí                     |
| Trazabilidad y auditoría (quién, cuándo y por qué cambió)     | No                  | No            | Sí                     |
| Facilidad de implementación inicial                           | Alta                | Media         | Baja                   |
| Facilidad para agregar nuevos estados a futuro                | Baja                | Alta          | Alta                   |

## 3. Decisión

Elegimos la opción C. Cada cuenta tiene un solo estado (`activa`, `bloqueada` o `cerrada`) y solo cambia por estas transiciones:

| Desde       | Hacia       | Condición                                |
| ----------- | ----------- | ---------------------------------------- |
| `activa`    | `bloqueada` | Ninguna                                  |
| `bloqueada` | `activa`    | Ninguna                                  |
| `activa`    | `cerrada`   | Saldo cero y ninguna operación pendiente |

Cualquier otro cambio se rechaza. Como ninguna transición sale de `cerrada`, una cuenta cerrada no se reactiva. Cada cambio aplicado queda en el historial de la cuenta con el estado anterior, el nuevo, la fecha, quién lo hizo y el motivo, y ese historial no se borra. Los intentos rechazados también quedan registrados con su resultado: si alguien intenta cerrar una cuenta con USD 10 de saldo, la cuenta sigue `activa` y queda constancia de quién lo intentó, cuándo y por qué se rechazó.

Descartamos A porque deja que una cuenta esté bloqueada y cerrada a la vez, no guarda quién cambió el estado y cada estado nuevo obliga a agregar otra columna. B evita los estados contradictorios y controla las transiciones, pero al sobrescribir el estado pierde quién lo cambió, cuándo y por qué, y eso lo exigen RN-045 y RN-049.

De las tres, C es la que más trabajo cuesta: el estado y su registro se tienen que guardar juntos, y el historial crece sin borrarse nunca. Aceptamos ese costo porque es la única opción que da la trazabilidad que pide el PRD.

## 4. Consecuencias

- Se garantiza que cada cuenta tenga un único estado actual, evitando combinaciones contradictorias.

- Los cambios de estado quedan registrados con información suficiente para auditoría: estado anterior, nuevo estado, fecha, responsable, motivo y resultado.

- Los intentos rechazados también quedan registrados, permitiendo identificar acciones no permitidas y consultar su trazabilidad.

- Se facilita la incorporación de nuevos estados en el futuro sin tener que agregar columnas adicionales a la cuenta.

− Se requiere implementar una estructura adicional para almacenar el historial de cambios y los intentos rechazados.

− Se necesita garantizar que la actualización del estado y el registro del historial se realicen de forma consistente, evitando que uno se guarde sin el otro.

## 5. Preguntas abiertas

¿La condición de no tener operaciones pendientes para cerrar una cuenta (RN-006) será aprobada definitivamente por el negocio? Responsable: equipo de negocio / tutor.

¿Durante cuánto tiempo deben conservarse los registros de auditoría y quién tendrá permisos para consultarlos? Responsable: equipo de arquitectura / seguridad.

¿Qué información mínima debe registrarse cuando un intento de cambio de estado sea rechazado? Responsable: equipo de desarrollo / arquitectura.

## 6. Historial

| Fecha      | Cambio                             | Autor          |
| ---------- | ---------------------------------- | -------------- |
| 2026-12-12 | Primera versión, sesión F0·3       |                |
| 2026-12-18 | Decisión, título y formateo        | @Lichundead    |
| 2026-12-18 | Consecuencias y preguntas abiertas | Cristian Vivas |
