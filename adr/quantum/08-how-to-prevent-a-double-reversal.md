# ADR-Q08 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Orbit |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Reversar una operación](../../prd/quantum/08-reverse-a-transaction.md) · RF-020, RF-021 |

## La pregunta

**¿Cómo evitamos reversar dos veces la misma operación?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-021: un reverso es una operación nueva que referencia a la original, y la original nunca se borra ni se modifica. Si dos administradores reversan la misma operación, el cliente recibe o pierde el dinero dos veces.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: Lean RF-021 otra vez antes de elegir la primera opción. ¿Buscar antes alcanza si los dos administradores buscan en el mismo segundo? -->

### Opción A · Marcar la original como reversada

Agregar a la operación original un campo que diga que ya se reversó.

- **A favor:**
- **En contra:**

### Opción B · Buscar antes de reversar

Antes de crear el reverso, buscar si ya existe uno que apunte a la misma operación.

- **A favor:**
- **En contra:**

### Opción C · Un reverso único por operación

La regla de que solo puede existir un reverso por operación original queda en los datos, y el segundo intento se rechaza solo.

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
