# ADR-Q07 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Quantum · Core |
| Autores | @ingenierojoseocampo-glitch <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Consultar saldo y movimientos](../../prd/quantum/07-view-balance-and-transactions.md) · RF-008, RF-010, RF-011 |

## La pregunta

**¿El saldo se guarda o se calcula cada vez?**

## 1. Contexto

RF-010 establece que el saldo de una cuenta corresponde a la suma de sus movimientos financieros confirmados y que no puede modificarse manualmente.

El sistema debe garantizar que el saldo consultado corresponda a las operaciones confirmadas de la cuenta. Sin embargo, calcular la suma de todos los movimientos en cada consulta podría aumentar el tiempo de respuesta cuando existe un historial extenso.

Por otra parte, guardar el saldo directamente en la cuenta permitiría agilizar las consultas, pero requeriría mantenerlo sincronizado con los movimientos registrados. Si se presenta un error durante la actualización, el valor almacenado podría diferir de la suma real de los movimientos.

Por esta razón, es necesario evaluar alternativas que permitan mantener la consistencia de la información financiera sin afectar innecesariamente el rendimiento de las consultas.

## 2. Opciones consideradas

### Opción A · Calcularlo siempre

Cada consulta suma todos los movimientos confirmados de la cuenta.

- **A favor:**

    - El saldo se obtiene directamente de los movimientos registrados y confirmados.

    - No requiere mantener un saldo almacenado que pueda quedar desactualizado.

    - Facilita comprobar que el resultado corresponde a la información financiera registrada.

- **En contra:**

    - El tiempo de consulta puede aumentar a medida que crece el historial de movimientos.

    - Requiere procesar nuevamente los movimientos en cada consulta.

    - Puede generar una mayor carga en la base de datos cuando existen muchas consultas simultáneas.

### Opción B · Guardarlo y actualizarlo

La cuenta guarda su saldo y cada movimiento confirmado lo actualiza en la misma operación.

- **A favor:**

    - Permite consultar el saldo rápidamente sin sumar todo el historial.

    - Reduce el procesamiento necesario durante las consultas.

    - Resulta conveniente para cuentas con muchos movimientos y consultas frecuentes.

- **En contra:**

    - Requiere garantizar que el registro del movimiento y la actualización del saldo se realicen correctamente en una misma operación.

    - Un error de sincronización podría generar diferencias entre el saldo almacenado y la suma de los movimientos.

    - Si el saldo guardado no coincide con los movimientos confirmados, se necesita un mecanismo para detectar y corregir la diferencia.

### Opción C · Guardarlo y verificarlo

La cuenta guarda su saldo y cada movimiento confirmado lo actualiza en la misma operación. Adicionalmente, un proceso periódico compara el saldo almacenado con la suma de los movimientos confirmados.

- **A favor:**

    - Mantiene consultas rápidas mediante el saldo almacenado.

    - Permite detectar diferencias entre el saldo guardado y los movimientos registrados.

    - Facilita identificar posibles errores de actualización y realizar procesos de conciliación.

- **En contra:**

    - Requiere implementar y mantener un proceso periódico de verificación.

    - Aumenta la complejidad del sistema y el consumo de recursos.

    - Una diferencia podría permanecer sin detectar hasta la siguiente verificación.

    - Es necesario establecer cómo se corregirán las inconsistencias encontradas.

### Comparación

| Criterio | A | B | C |
|---|---|---|---|
| Consistencia con los movimientos | Alta, porque calcula directamente la suma. | Depende de que la actualización sea correcta. | Permite detectar diferencias mediante verificaciones periódicas. |
| Velocidad de consulta | Puede disminuir con historiales extensos. | Alta, consulta el saldo almacenado. | Alta, consulta el saldo almacenado. |
| Complejidad de implementación | Baja en comparación con las otras opciones. | Media, requiere sincronizar movimientos y saldo. | Alta, requiere sincronización y procesos de verificación. |
| Detección de inconsistencias | El resultado refleja la suma de los movimientos disponibles. | No incorpora por sí sola un mecanismo de verificación. | Permite identificar diferencias durante las verificaciones. |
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
| 2026-12-16 | Primera versión: Elaboración del contexto, identificación del problema y documentación de las opciones consideradas (Turno 1). | Jose Ignacio Ocampo Medina |
