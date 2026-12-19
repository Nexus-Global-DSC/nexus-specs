$# ADR-V07 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Vertex · Matrix |
| Autores | @JefeMaestro24 - Jean Carlos · @ThorfinnX-NatV - Jhon Romero · @mohaomais - Mohammad Omais| 
| Relacionado | [PRD Consultar saldo y movimientos](../../prd/vertex/07-view-balance-and-transactions.md) · RF-008, RF-010, RF-011 · RN-016|

## La pregunta

**¿El saldo se guarda o se calcula cada vez?**

## 1. Contexto

Para NEXUS GLOBAL DSC, la consulta del saldo y los movimientos representa una de las funcionalidades fundamentales de su plataforma bancaria, de acuerdo con los requerimientos RF-008, RF-010 y RF-011, cada usuario autorizado debe disponer de información financiera confiable, donde el saldo refleje fielmente los movimientos confirmados de la cuenta y pueda reconstruirse a partir de su historial, conforme a la RN-016.

Tomemos por ejemplo una cuenta de ahorros en la que se registran dos depósitos de $1.000.000 COP y $750.000 COP, seguidos de un retiro de $250.000 COP. El saldo resultante debe ser de $1.500.000 COP. Aunque determinar este valor parece una tarea sencilla cuando existen pocos movimientos, la situación cambia cuando una cuenta acumula miles de operaciones a lo largo de los años y es consultada constantemente.

Calcular el saldo en cada consulta podría incrementar el consumo de recursos y los tiempos de respuesta conforme crece el historial. Por otra parte, conservar un saldo almacenado plantea la responsabilidad de mantenerlo sincronizado con los movimientos confirmados, evitando que una inconsistencia comprometa la información presentada al usuario.

El desafío arquitectónico consiste en mantener un equilibrio entre el rendimiento de las consultas, la integridad de la información financiera y la complejidad de la solución, sin comprometer la exactitud ni la trazabilidad del saldo.

## 2. Opciones consideradas


### Opción A · Calcularlo siempre

El saldo de una cuenta se obtiene en cada consulta mediante la suma de sus movimientos confirmados, utilizando el historial como fuente directa de la información financiera, sin necesidad de conservar un saldo almacenado de manera independiente.

- **A favor:** evita las inconsistencias que podrían surgir al mantener un saldo almacenado adicional al historial de movimientos y simplifica la gestión de la información financiera.

- **En contra:** a medida que aumenta el número de movimientos registrados y las consultas simultáneas, el cálculo recurrente del saldo podría incrementar el consumo de recursos y los tiempos de respuesta.

### Opción B · Guardarlo y actualizarlo

Cada cuenta conserva su saldo almacenado, el cual se actualiza al confirmar un nuevo movimiento financiero. Tanto el registro del movimiento como la actualización del saldo deben realizarse de manera atómica.

- **A favor**: permite consultar el saldo de forma directa, sin necesidad de recorrer constantemente el historial de movimientos, favoreciendo el rendimiento de las consultas.

- **En contra:** requiere mecanismos que garanticen la consistencia entre el saldo almacenado y los movimientos confirmados, especialmente ante operaciones concurrentes o fallos durante su procesamiento.

### Opción C · Guardarlo y verificarlo

Además de conservar y actualizar el saldo de manera atómica, se incorpora un proceso de verificación periódica que compara el saldo almacenado con la suma de los movimientos confirmados de la cuenta.

- **A favor:** conserva la eficiencia de las consultas directas y proporciona un mecanismo adicional de control que permite detectar discrepancias en la información financiera.

- **En contra:** incrementa la complejidad de la solución y requiere recursos adicionales para realizar las verificaciones. Una inconsistencia podría permanecer sin detectar hasta la siguiente comprobación.

### Comparación

| Criterio | A · Calcularlo siempre | B · Guardarlo y actualizarlo | C · Guardarlo y verificarlo |
|---|---|---|---|
| Rendimiento | Depende del volumen del historial. | Consulta directa del saldo. | Consulta directa del saldo. |
| Consistencia | El saldo se obtiene directamente del historial. | Depende de actualizaciones atómicas y del control de concurrencia. | Mantiene los controles de B e incorpora verificaciones periódicas. |
| Detección de inconsistencias | No existe un saldo almacenado independiente que comparar. | No incorpora una verificación adicional. | Detecta discrepancias periódicamente. |
| Consumo de recursos | Cálculo recurrente durante las consultas. | Actualización adicional al confirmar movimientos. | Actualización del saldo y procesamiento periódico de verificaciones. |
| Complejidad técnica | Menor complejidad en la gestión del saldo. | Requiere mecanismos de sincronización. | Requiere sincronización y un proceso adicional de verificación. |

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
| 2026-12-18 | Primera versión, Fase 01 | Jhon Romero |
