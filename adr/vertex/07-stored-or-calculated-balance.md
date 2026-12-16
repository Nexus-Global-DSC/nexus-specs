# ADR-V07 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Vertex · Matrix |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Consultar saldo y movimientos](../../prd/vertex/07-view-balance-and-transactions.md) · RF-008, RF-010, RF-011 |

## La pregunta

**¿El saldo se guarda o se calcula cada vez?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-010: el saldo es la suma de los movimientos confirmados y nadie lo edita a mano. Una cuenta de varios años puede tener miles de movimientos, y la consulta de saldo es lo que más se usa.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: ¿Qué opción sigue cumpliendo RF-010 si un día el saldo guardado y la suma no coinciden? -->

### Opción A · Calcularlo siempre

Cada consulta suma todos los movimientos confirmados de la cuenta.

- **A favor:**
- **En contra:**

### Opción B · Guardarlo y actualizarlo

La cuenta guarda su saldo y cada movimiento confirmado lo actualiza en la misma operación.

- **A favor:**
- **En contra:**

### Opción C · Guardarlo y verificarlo

Igual que la anterior, y un proceso compara cada cierto tiempo el saldo guardado con la suma de movimientos.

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
