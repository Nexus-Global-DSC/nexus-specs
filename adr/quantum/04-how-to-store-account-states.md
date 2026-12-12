# ADR-Q04 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Pulse |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Bloquear, reactivar y cerrar una cuenta](../../prd/quantum/04-block-reactivate-and-close-an-account.md) · RF-009, RF-012 |

## La pregunta

**¿Cómo se guardan los estados de una cuenta y los cambios permitidos?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-009: una cuenta puede estar activa, bloqueada o cerrada. Bloquear se puede revertir; cerrar no, y solo se cierra con saldo cero. RF-012: sobre una cuenta bloqueada o cerrada no se opera, pero sí se consulta.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: Con dos indicadores, ¿puede una cuenta quedar bloqueada y cerrada a la vez? ¿Quién pregunta después por qué se bloqueó una cuenta? -->

### Opción A · Varios indicadores

Un sí o no para bloqueada y otro para cerrada.

- **A favor:**
- **En contra:**

### Opción B · Un solo estado con transiciones permitidas

Un estado de una lista cerrada y una tabla de qué cambios se permiten: activa a bloqueada, bloqueada a activa, activa a cerrada.

- **A favor:**
- **En contra:**

### Opción C · Estado más historial de cambios

Lo mismo que la anterior, y además cada cambio queda registrado con fecha, motivo y quién lo hizo.

- **A favor:**
- **En contra:**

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
