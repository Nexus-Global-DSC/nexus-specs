# ADR-Q06 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Plasma |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Registrar un retiro](../../prd/quantum/06-record-a-withdrawal.md) · RF-014 |

## La pregunta

**¿Qué pasa si dos retiros llegan al mismo tiempo sobre la misma cuenta?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-014: un retiro solo se registra si el saldo alcanza; no hay sobregiros. La cuenta tiene USD 100 y llegan dos retiros de USD 80 en el mismo instante. Si los dos leen el saldo antes de que el otro lo descuente, los dos ven USD 100.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: Hagan la cuenta con USD 100 y dos retiros de USD 80 en cada opción. ¿Cuál deja el saldo en menos cero? -->

### Opción A · No controlarlo

Cada retiro lee el saldo y lo descuenta. Se confía en que es raro.

- **A favor:**
- **En contra:**

### Opción B · Bloquear la cuenta mientras se procesa

El primer retiro aparta la cuenta; el segundo espera a que termine y entonces lee el saldo nuevo.

- **A favor:**
- **En contra:**

### Opción C · Verificar que nadie cambió la cuenta

Cada retiro guarda solo si la cuenta sigue como la leyó; si cambió, vuelve a leer y lo intenta de nuevo.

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
