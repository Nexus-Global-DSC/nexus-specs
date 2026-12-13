# ADR-Q03 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Wave |
| Autores | <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Abrir una cuenta](../../prd/quantum/03-open-an-account.md) · RF-007, RF-087 |

## La pregunta

**¿Cómo se genera el número de cuenta?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

RF-007 pide que cada cuenta tenga un número propio, con el ejemplo AH-000123. RF-087 dice que habrá varios tipos de cuenta y que se pueden agregar tipos sin cambiar las reglas. El número lo van a leer y dictar personas.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: ¿Qué pasa si dos administradores abren una cuenta en el mismo segundo? ¿Y si alguien dicta mal un número? -->

### Opción A · Prefijo por tipo y consecutivo por tipo

AH-000001, AH-000002… y otro contador para cada tipo nuevo.

- **A favor:**
- **En contra:**

### Opción B · Prefijo por tipo y consecutivo global

Un solo contador para todo el banco; el prefijo solo dice el tipo.

- **A favor:**
- **En contra:**

### Opción C · Número con dígito de verificación

Consecutivo más un dígito final calculado, para detectar errores al dictarlo o copiarlo.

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
