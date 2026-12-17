# ADR-V05 · El dinero se guarda como decimal exacto, con los decimales de su moneda

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Vertex · Vector |
| Autores | Mariana Ospinal Burbano · Natalia Rodríguez Villamil |
| Relacionado | [PRD Registrar un depósito · Vertex](../../prd/vertex/05-record-a-deposit.md), Escenarios 1 y 4 · RF-013, RF-016 · RN-010, RN-016, RN-027 |

## La pregunta

**¿Cómo se representa el dinero sin perder centavos?**

## 1. Contexto

El PRD de Registrar un depósito (RF-013) pide que el saldo de una cuenta coincida siempre con la suma de sus movimientos confirmados (RN-016, Escenario 1) y que se rechace todo valor con más decimales de los que admite la moneda (RF-016, RN-010, Escenario 4). Deja abierta la pregunta: **¿cómo se representa el dinero sin perder centavos?**

El caso: un cliente deposita USD 0.10 y luego USD 0.20 en una cuenta con saldo cero. El saldo debe ser USD 0.30. Si el valor se guarda como número de punto flotante, el resultado es 0.30000000000000004: el saldo ya no coincide con la suma de los movimientos, y la diferencia crece con el volumen de operaciones. El mismo problema aparece al validar un depósito de USD 10.505, porque con punto flotante no hay una forma confiable de saber cuántos decimales tiene realmente el valor.

Lo que limita: cero diferencias es un requisito absoluto del banco, así que no se tolera ni un centavo de descuadre. Hoy las monedas habilitadas (USD, COP, MXN y PEN) usan 2 decimales, pero las que se agreguen después pueden usar otros. Una conversión entre monedas se redondea una sola vez (RN-027). Y como depósitos, retiros, transferencias, comisiones y reportes comparten la misma representación, esta decisión aplica a todo el dinero de la plataforma, no solo a los depósitos.

## 2. Opciones consideradas

### Opción A · Número decimal de punto flotante

El tipo numérico común con decimales (double, float, number).

- **A favor:** viene en todos los lenguajes y es lo más simple de usar.
- **En contra:** no guarda exactamente valores como 0.1. Las sumas se desvían y el saldo deja de cuadrar.

### Opción B · Decimal exacto

Un tipo decimal de precisión fija, con la escala de la moneda (BigDecimal en Java, NUMERIC en PostgreSQL).

- **A favor:** es exacto y se lee como lo escribe una persona (12.50). La moneda define cuántos decimales caben, y rechazar los que sobran es directo.
- **En contra:** es más lento que un entero, y hay que usar el mismo tipo en todas las capas. Un solo paso por punto flotante rompe la garantía.

### Opción C · Entero en la unidad más pequeña

Se guarda en centavos: USD 12.50 se guarda como 1250.

- **A favor:** es exacto y muy rápido.
- **En contra:** hay que recordar el factor de cada moneda, y 1250 sin su moneda es ambiguo. Un error de factor equivoca el valor 100 veces.

### Comparación

| Criterio | A · Flotante | B · Decimal | C · Entero |
|---|---|---|---|
| ¿Suma sin perder centavos? | No | Sí | Sí |
| ¿Rechaza decimales de más (RF-016)? | Con riesgo | Sí | Sí, validando antes |
| ¿Se lee como dinero? | Sí | Sí | No, 1250 es ambiguo |
| ¿Convierte monedas con un solo redondeo? | No | Sí | Con un decimal intermedio |
| ¿Qué cuesta? | Descuadres | Usar el tipo en todas las capas | Un factor por moneda |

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
| 2026-12-12 | Primera versión, sesión F0·3 | Mariana Ospinal Burbano · Natalia Rodríguez Villamil |
| 2026-12-17 | Contexto, opciones y comparación | Natalia Rodríguez Villamil |
