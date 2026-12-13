# ADR-Q01 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Qubit |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Ingresar a la plataforma](../../prd/quantum/01-sign-in.md) · RF-002, RF-094 |

## La pregunta

**¿Cómo recuerda el banco que una persona ya inició sesión?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

Después de entrar con usuario y contraseña, cada operación tiene que saber quién la pide sin volver a pedir la contraseña. RF-094 exige que la persona pueda cerrar sesión cuando quiera y que la sesión venza sola después de un tiempo sin uso.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: Piensen en dos requisitos a la vez: cerrar sesión de inmediato y vencer por inactividad. ¿Cuál opción cumple los dos sin trucos? -->

### Opción A · Sesión guardada en el servidor

El banco guarda un registro de cada sesión abierta y le entrega al navegador solo un identificador. Cerrar sesión es borrar ese registro.

- **A favor:**
- **En contra:**

### Opción B · Token firmado con vencimiento (JWT)

El banco entrega un token firmado que dice quién es la persona y hasta cuándo vale. No guarda nada; cada solicitud trae el token.

- **A favor:**
- **En contra:**

### Opción C · Token corto más token de renovación

Un token firmado que vence en pocos minutos y otro, guardado por el banco, que sirve para pedir uno nuevo mientras la persona siga activa.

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
