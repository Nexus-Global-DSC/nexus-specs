# ADR-Q05 · [El dinero se representa con un decimal exacto y la escala de su moneda]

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

Elegimos la **opción B · Decimal exacto**: `BigDecimal` en Java y `NUMERIC` en PostgreSQL, con la escala de cada moneda (dos decimales para USD, cero para JPY).

La elegimos porque es exacta **y** conserva el monto tal como lo escribió el cliente. USD 100.00 + 0.10 + 0.20 da USD 100.30, y un depósito de USD 10.505 se reconoce por sus tres decimales y se rechaza, como pide RF-016.

La validación ocurre antes de guardar. Un monto con decimales de más se rechaza; no se redondea.

**Por qué no la A · Punto flotante:** no representa exactamente valores como 0.10. El saldo podría no coincidir con la suma de los movimientos, y evitarlo dependería de redondear bien en cada operación.

**Por qué no la C · Entero en la unidad más pequeña:** también es exacta y habría funcionado. No la elegimos porque obliga a convertir al entrar y al salir, con un factor distinto por moneda. Si a un depósito de JPY 500 se le aplica el factor de USD, queda guardado como 50000.

## 4. Consecuencias

- **+** El saldo siempre coincide con la suma de los movimientos: USD 100.00 + 0.10 + 0.20 da exactamente USD 100.30, y en el escenario del PRD USD 100.25 + 49.75 da exactamente USD 150.00.
- **+** Un monto con más decimales de los que admite la moneda se detecta y se rechaza antes de guardar, como pide RF-016. Un depósito de USD 10.505 nunca llega al saldo.
- **+** El monto se guarda tal como lo escribió el cliente, sin factor de conversión. Un depósito de JPY 500 queda guardado como 500.
- **−** El monto tiene que viajar como decimal exacto en todas las capas, no solo en Java y PostgreSQL. Si la pantalla o el JSON de la API lo manejan como `number`, el error de precisión aparece antes de que el monto llegue al servidor; por eso debe enviarse como texto, por ejemplo `"amount": "49.75"`.
- **−** Hay que mantener una tabla con la escala de cada moneda (USD 2, JPY 0, etc.) y validar contra ella en cada operación. Si una moneda queda mal configurada, se rechazan montos válidos o se aceptan inválidos.
- **−** Las operaciones que dividen o multiplican, como una comisión porcentual (DP-007) o una conversión de moneda (CU-008), sí producen decimales de más y necesitan una regla de redondeo explícita, que esta decisión no define.
- **−** `NUMERIC` ocupa más espacio y es más lento que un entero. Para el volumen de esta etapa, con depósitos simulados, el costo es aceptable.


## 5. Preguntas abiertas

- ¿Cuántos decimales se admiten en cada moneda del banco (USD, COP, MXN, PEN)? En particular, ¿COP se maneja con dos decimales o con cero? Le toca a **NEXUS GLOBAL DSC (Operaciones y finanzas)**.
- ¿Qué precisión y escala tiene la columna `NUMERIC` en PostgreSQL para que admita el monto máximo que se defina en DP-003? Le toca a la **célula Photon**.
- Si se aprueba una comisión porcentual para los depósitos (DP-007), ¿qué regla de redondeo se aplica a su resultado? Le toca a **NEXUS GLOBAL DSC (Operaciones y finanzas)**.
- ¿La tabla de escalas por moneda se comparte con los demás casos de uso que mueven dinero? Le toca a la **célula Photon**, en acuerdo con el **Engineering Lead (Victor Olave)**.


-

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-21 | Contexto, opciones y comparaciones con criterios | Juan Esteban Romo |
| 2026-12-22 | Decisión, | Cristian Camilo Borja |
| 2026-12-26 | consecuencias y preguntas abiertas | Cristian Camilo Borja |
