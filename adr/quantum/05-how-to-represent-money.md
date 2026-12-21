# ADR-Q05 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-21 |
| Equipo · célula | Quantum · Photon |
| Autores | Cristian Camilo Borja - Ivan Beltran Gonzalez - Juan Esteban Romo Caicedo |
| Relacionado | [PRD Registrar un depósito](../../prd/quantum/05-record-a-deposit.md) · RF-013, RF-016 |

## La pregunta

**¿Cómo se representa el dinero sin perder centavos?**

## 1. Contexto

El caso de uso **CU-006 Registrar un depósito** requiere manejar valores monetarios de manera precisa, garantizando que cada depósito se refleje correctamente en el saldo de la cuenta.

El requerimiento **RF-016** establece que deben rechazarse valores con más decimales de los permitidos por la moneda. Además, cada depósito debe incrementar el saldo de forma exacta, de manera que el saldo resultante coincida con la suma de los movimientos registrados.

Por ejemplo, una cuenta tiene un saldo inicial de **USD 100.00** y recibe dos depósitos:

- Primer depósito: USD 0.10.
- Segundo depósito: USD 0.20.
- Saldo esperado: **USD 100.30**.

Al utilizar tipos numéricos de punto flotante, operaciones como `0.1 + 0.2` pueden producir resultados como `0.30000000000000004`, debido a la representación binaria de estos valores.

Aunque la diferencia sea pequeña, no es aceptable que los cálculos monetarios acumulen errores de precisión.

También deben considerarse monedas con diferentes cantidades de decimales. Por ejemplo:

- USD permite dos decimales.
- JPY no utiliza decimales en su unidad monetaria habitual.

Por lo tanto, se necesita una representación que permita realizar operaciones exactas y validar la cantidad de decimales admitidos por cada moneda.

## 2. Opciones consideradas

### Opción A · Número decimal de punto flotante

Utilizar tipos numéricos como `float`, `double` o `number` para representar los valores monetarios.

**A favor:**
- Son tipos numéricos ampliamente utilizados y disponibles en la mayoría de los lenguajes.
- Permiten realizar operaciones aritméticas de manera sencilla.
- No requieren conversiones adicionales para realizar cálculos básicos.

**En contra:**
- No representan exactamente todos los valores decimales.
- Pueden producir pequeñas diferencias de precisión al realizar operaciones.
- Requieren mecanismos adicionales de redondeo y validación para trabajar con dinero.

### Opción B · Decimal exacto

Utilizar tipos numéricos decimales exactos, como `BigDecimal` en Java o `NUMERIC` en PostgreSQL, aplicando la escala correspondiente a cada moneda.

**A favor:**
- Permite representar valores monetarios sin errores de precisión binaria.
- Garantiza resultados exactos en operaciones como `0.10 + 0.20 = 0.30`.
- Facilita la validación de la cantidad de decimales permitidos por cada moneda.
- Permite realizar operaciones monetarias directamente en unidades principales.

**En contra:**
- Requiere configurar y validar correctamente la escala decimal.
- Puede tener mayor costo computacional que los tipos de punto flotante.
- Es necesario definir reglas explícitas para operaciones que requieran redondeo.

### Opción C · Entero en la unidad más pequeña

Representar los valores monetarios mediante números enteros utilizando la unidad mínima de cada moneda.

Por ejemplo, USD 12.50 se almacena como `1250` centavos.

**A favor:**
- Evita los errores de precisión asociados al punto flotante.
- Permite realizar sumas y restas exactas mediante operaciones con enteros.
- Simplifica el almacenamiento y la comparación de valores monetarios.

**En contra:**
- Requiere convertir los valores entre unidades principales y unidades mínimas.
- Es necesario conocer la cantidad de decimales de cada moneda.
- Puede generar errores si se aplica incorrectamente el factor de conversión.
- Se deben controlar los límites del tipo entero para evitar desbordamientos.

### Comparación

| Criterio | A · Punto flotante | B · Decimal exacto | C · Entero |
|---|---|---|---|
| Exactitud en operaciones monetarias | No garantiza exactitud decimal | Garantiza exactitud decimal | Garantiza exactitud en unidades mínimas |
| Validación de decimales por moneda | Requiere validaciones adicionales | Permite validar directamente la escala | Requiere validar antes de convertir |
| Facilidad para representar USD 0.10 | Directa, pero aproximada | Directa y exacta | Requiere convertir a 10 centavos |
| Manejo de monedas sin decimales | Requiere validación | Permite utilizar escala 0 | Permite almacenar unidades enteras |
| Complejidad de implementación | Baja inicialmente | Media | Media |
| Riesgo de errores de precisión | Alto | Bajo | Bajo |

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
| 2026-12-21 | Contexto, opciones y comparaciones con criterios | Juan Esteban Romo |
