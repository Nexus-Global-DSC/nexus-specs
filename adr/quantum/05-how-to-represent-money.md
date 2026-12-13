# ADR-Q05 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Photon |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Registrar un depósito](../../prd/quantum/05-record-a-deposit.md) · RF-013, RF-016 |

## La pregunta

**¿Cómo se representa el dinero sin perder centavos?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-016 pide rechazar valores con más decimales de los que admite la moneda. Cada depósito suma al saldo, y el saldo tiene que cuadrar al centavo con la suma de los movimientos. Prueben en cualquier lenguaje: 0.1 + 0.2.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: ¿Qué opción da 0.30 exacto al sumar 0.10 y 0.20? ¿Qué pasa con una moneda que no tiene centavos? -->

### Opción A · Número decimal de punto flotante

El tipo numérico común con decimales (double, float, number).

- **A favor:**
- **En contra:**

### Opción B · Decimal exacto

Un tipo decimal de precisión fija, con la escala de la moneda (BigDecimal en Java, NUMERIC en PostgreSQL).

- **A favor:**
- **En contra:**

### Opción C · Entero en la unidad más pequeña

Se guarda en centavos: USD 12.50 se guarda como 1250.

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
