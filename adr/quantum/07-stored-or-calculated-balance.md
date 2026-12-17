# ADR-Q07 · Almacenar y verificar periódicamente el saldo de las cuentas

| **Campo**       | **Valor**                                                                                                                                                                           |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Estado          | Propuesto                                                                                                                                                                           |
| Fecha           | 2026-12-12                                                                                                                                                                          |
| Equipo · célula | Quantum · Core                                                                                                                                                                      |
| Autores         | @ingenierojoseocampo-glitch                                                                                                                                                         |
| Relacionado     | [PRD Consultar saldo y movimientos](https://github.com/Nexus-Global-DSC/nexus-specs/blob/adr/quantum-core/prd/quantum/07-view-balance-and-transactions.md) · RF-008, RF-010, RF-011 |

## La pregunta

**¿El saldo se guarda o se calcula cada vez?**

## 1. Contexto

RF-010 establece que el saldo de una cuenta debe corresponder a las operaciones financieras registradas y confirmadas, y que debe expresarse en la moneda correspondiente a la cuenta.

El sistema debe garantizar que el saldo consultado corresponda a las operaciones confirmadas de la cuenta. Sin embargo, calcular la suma de todos los movimientos en cada consulta podría aumentar el tiempo de respuesta cuando existe un historial extenso.

Por otra parte, guardar el saldo directamente en la cuenta permitiría agilizar las consultas, pero requeriría mantenerlo sincronizado con los movimientos registrados. Si se presenta un error durante la actualización, el valor almacenado podría diferir del resultado obtenido a partir de los movimientos confirmados.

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
  - Un error de sincronización podría generar diferencias entre el saldo almacenado y el resultado obtenido a partir de los movimientos.
  - Si el saldo guardado no coincide con los movimientos confirmados, se necesita un mecanismo para detectar y corregir la diferencia.

### Opción C · Guardarlo y verificarlo

La cuenta guarda su saldo y cada movimiento confirmado lo actualiza en la misma operación. Adicionalmente, un proceso periódico compara el saldo almacenado con el resultado obtenido a partir de los movimientos confirmados.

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

| **Criterio**                     | **A**                                                        | **B**                                                  | **C**                                                            |
| -------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------ | ---------------------------------------------------------------- |
| Consistencia con los movimientos | Alta, porque calcula directamente la suma.                   | Depende de que la actualización sea correcta.          | Permite detectar diferencias mediante verificaciones periódicas. |
| Velocidad de consulta            | Puede disminuir con historiales extensos.                    | Alta, consulta el saldo almacenado.                    | Alta, consulta el saldo almacenado.                              |
| Complejidad de implementación    | Baja en comparación con las otras opciones.                  | Media, requiere sincronizar movimientos y saldo.       | Alta, requiere sincronización y procesos de verificación.        |
| Detección de inconsistencias     | El resultado refleja la suma de los movimientos disponibles. | No incorpora por sí sola un mecanismo de verificación. | Permite identificar diferencias durante las verificaciones.      |

## 3. Decisión

Se propone utilizar la **opción C: guardar el saldo de cada cuenta y verificarlo periódicamente mediante un proceso de conciliación**.

El sistema almacenará el saldo actual de cada cuenta y lo actualizará cuando se confirme una operación financiera que tenga efecto sobre dicho saldo. Adicionalmente, ejecutará verificaciones periódicas para comparar el valor almacenado con el resultado obtenido a partir de los movimientos financieros confirmados.

La actualización del saldo y el registro del movimiento deberán realizarse de manera consistente, evitando que una operación quede aplicada parcialmente. En el caso de las transferencias internas, los cambios correspondientes a las cuentas involucradas deberán confirmarse como una única operación lógica.

Si durante una verificación se identifica una diferencia entre el saldo almacenado y los movimientos confirmados, esta deberá registrarse para su revisión y conciliación, conservando la trazabilidad de los datos originales y de cualquier ajuste autorizado.

### Justificación de la decisión

Se selecciona esta alternativa por las siguientes razones:

- **Rendimiento:** permite consultar el saldo almacenado sin tener que procesar todo el historial de movimientos en cada consulta.
- **Consistencia financiera:** la actualización del saldo y el registro del movimiento deben mantenerse coordinados para evitar resultados parciales.
- **Detección de inconsistencias:** las verificaciones periódicas permiten identificar diferencias que podrían pasar inadvertidas si únicamente se almacena y actualiza el saldo.
- **Trazabilidad:** el historial de movimientos se conserva como referencia para revisar las operaciones que afectan el saldo.
- **Alineación con el SRS:** esta alternativa responde a los requerimientos relacionados con la consulta y actualización de saldos, la integridad transaccional y el control de concurrencia.

### Alternativas descartadas

**Opción A · Calcularlo siempre**

Aunque esta alternativa permite obtener el saldo directamente a partir de los movimientos confirmados y evita mantener un valor almacenado independiente, cada consulta requiere procesar nuevamente el historial de la cuenta.

A medida que aumente el número de movimientos y consultas simultáneas, podría incrementarse la carga de procesamiento y el tiempo de respuesta. Por esta razón, no se considera la alternativa más conveniente para la propuesta inicial de NEXUS GLOBAL DSC.

**Opción B · Guardarlo y actualizarlo**

Esta alternativa ofrece consultas rápidas y permite mantener actualizado el saldo cuando se confirman operaciones financieras. Sin embargo, por sí sola no contempla un mecanismo periódico para detectar diferencias entre el saldo almacenado y los movimientos registrados.

Aunque la actualización transaccional reduce el riesgo de inconsistencias, se considera conveniente incorporar una verificación adicional para fortalecer el control de la información financiera.

Por esta razón, se prefiere la opción C, que conserva las ventajas de almacenamiento y actualización, pero agrega un mecanismo de comprobación.

## 4. Consecuencias

- **+** Las consultas de saldo leen el valor almacenado sin recorrer todos los movimientos de la cuenta. Esto reduce el trabajo de cada consulta, especialmente en cuentas con historiales extensos.
- **+** La verificación periódica permite detectar y registrar diferencias entre el saldo almacenado y la suma de los movimientos confirmados, con evidencia para su revisión.
- **−** Confirmar un movimiento exige registrar el movimiento y actualizar el saldo como una sola operación. En una transferencia interna, los cambios de ambas cuentas deben confirmarse juntos para evitar aplicaciones parciales.
- **−** La conciliación periódica consume recursos y requiere seguimiento. Una diferencia podría afectar el saldo mostrado hasta que se detecte y se resuelva.

## 5. Preguntas abiertas

- ¿Con qué frecuencia se verificará el saldo y cuánto tiempo puede pasar entre la aparición de una diferencia y su detección? El banco define el tiempo máximo aceptable y el Engineering Lead define la frecuencia de verificación.
- ¿Qué saldo se mostrará al cliente si se detecta una diferencia pendiente de conciliación? Lo define el banco con apoyo del Engineering Lead.
- ¿Quién revisará las diferencias, quién podrá autorizar su corrección y qué evidencia deberá quedar registrada? Lo define el banco.

## 6. Historial

| **Fecha**  | **Cambio**                                                                                                                     | **Autor**                  |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| 2026-12-16 | Primera versión: Elaboración del contexto, identificación del problema y documentación de las opciones consideradas | Jose Ignacio Ocampo Medina |
| 2026-12-16 | Definición de la decisión propuesta, justificación de la alternativa seleccionada, descarte de las demás opciones y actualización del título | Wilmer Hinestroza Palacios |
| 2026-17-16 | Se documentaron las consecuencias de la opción C y las preguntas abiertas | David Alejandro Diaz Cruz |
```
