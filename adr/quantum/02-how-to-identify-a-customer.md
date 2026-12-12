# ADR-Q02 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Phase |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Registrar un cliente](../../prd/quantum/02-register-a-customer.md) · RF-004 |

## La pregunta

**¿El cliente se identifica por su documento o por un código propio del banco?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-004 pide registrar personas y organizaciones con su documento y su país, y no registrar dos veces el mismo documento. Todo lo demás del banco (cuentas, operaciones, auditoría) va a apuntar a ese cliente.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: ¿Qué pasa si un documento se registró con un error de digitación y hay que corregirlo cuando el cliente ya tiene cuentas? -->

### Opción A · El documento es el identificador

El tipo y el número de documento son la llave del cliente. Todo lo demás apunta a ese documento.

- **A favor:**
- **En contra:**

### Opción B · Código interno y documento único

El banco asigna un código propio que nunca cambia. El documento se guarda aparte, con la regla de que tipo, número y país no se repiten.

- **A favor:**
- **En contra:**

### Comparación

<!-- Turno 1. Escriban al menos tres criterios que salgan del contexto y comparen todas las opciones con ellos. -->

| Criterio | A | B |
|---|---|---|
| |  |  |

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
