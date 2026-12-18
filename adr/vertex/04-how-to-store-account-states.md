# ADR-V04 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Vertex · Mesh |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Bloquear, reactivar y cerrar una cuenta](../../prd/vertex/04-block-reactivate-and-close-an-account.md) · RF-009, RF-012 |

## La pregunta

**¿Cómo se guardan los estados de una cuenta y los cambios permitidos?**

## 1. Contexto

RF-009: una cuenta puede estar activa, bloqueada o cerrada. Bloquear se puede revertir; cerrar no, y solo se cierra con saldo cero. RF-012: sobre una cuenta bloqueada o cerrada no se opera, pero sí se consulta.

Por ejemplo, si la cuenta **AH-000123** está `activa` con un saldo de **USD 500** y el administrador financiero la bloquea, la cuenta debe seguir teniendo USD 500, no debe permitir retiros ni depósitos, pero el cliente debe poder consultar su saldo y movimientos. Si luego se intenta cerrar una cuenta con saldo de **USD 10** o con una operación pendiente, el cambio debe rechazarse y quedar registrado. Además, las reglas del PRD exigen que el historial de cambios no se borre y que quede trazabilidad de quién hizo qué, cuándo y con qué resultado (incluidos los intentos rechazados).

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

| Criterio | A (Indicadores) | B (Un estado) | C (Estado + historial) |
|---|---|---|---|
| Evita estados inválidos (ej. bloqueada y cerrada a la vez) | No | Sí | Sí |
| Controla transiciones permitidas (ej. cerrada no se reactiva) | Difícil de asegurar | Sí | Sí |
| Trazabilidad y auditoría (quién, cuándo y por qué cambió) | No | No | Sí |
| Facilidad de implementación inicial | Alta | Media | Baja |
| Facilidad para agregar nuevos estados a futuro | Baja | Alta | Alta |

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
