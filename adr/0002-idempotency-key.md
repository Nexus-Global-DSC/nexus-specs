# ADR-0002 · Cada operación que mueve dinero lleva una clave de idempotencia

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-12 |
| Equipo · célula | Engineering Lead |
| Autores | Engineering Lead |
| Relacionado | [PRD Registrar un retiro · Vertex](../prd/vertex/06-record-a-withdrawal.md), escenario de solicitud repetida y pregunta abierta · RN-013 |

## 1. Contexto

> Es el ADR que construimos paso a paso en la sesión F0·3. Úsalo para ver cómo se llena cada parte.

El PRD de Registrar un retiro de la célula Plane pide que una solicitud repetida se aplique una sola vez (RN-013), y deja abierta la pregunta: **¿qué hace que dos solicitudes sean la misma?**

El caso: la cuenta AH-000123 tiene USD 200. El cliente retira USD 80. El retiro se aplica y la cuenta queda en USD 120, pero la respuesta se pierde en la red y la aplicación envía la solicitud otra vez. Si el banco la trata como un retiro nuevo, la cuenta queda en USD 40 y el cliente perdió USD 80. Lo mismo pasa con un doble clic o con un reintento desde otra pestaña.

Lo que limita: dos retiros iguales seguidos pueden ser legítimos. Un cliente puede sacar USD 80 dos veces, a propósito. El banco no puede rechazar todo lo que se parezca.

## 2. Opciones consideradas

### Opción A · Bloquear el botón

La pantalla deshabilita el botón después del primer clic.

- **A favor:** es lo más simple de construir.
- **En contra:** solo cubre el doble clic. Un reintento de la red, otra pestaña u otro canal pasan igual. Protege la pantalla, no al banco.

### Opción B · Comparar datos

Si llega otro retiro igual a la misma cuenta en menos de un minuto, se rechaza.

- **A favor:** no le pide nada nuevo a quien envía la solicitud.
- **En contra:** rechaza retiros legítimos iguales. El minuto es arbitrario.

### Opción C · Clave de idempotencia

Cada intento de operación lleva un identificador único que genera quien la envía, y lo repite en cada reintento. El banco guarda las claves que ya procesó. Si una clave llega otra vez, responde con el resultado original y no aplica nada.

- **A favor:** cubre doble clic, reintentos y cualquier canal. Es la práctica habitual en sistemas de pago.
- **En contra:** hay que guardar las claves y decidir por cuánto tiempo, y quien envía la solicitud tiene que generarlas.

### Comparación

| Criterio | A · Botón | B · Comparar | C · Clave |
|---|---|---|---|
| ¿Cubre el doble clic? | Sí | Sí | Sí |
| ¿Cubre el reintento de la red? | No | Sí | Sí |
| ¿Respeta dos retiros reales iguales? | Sí | No | Sí |
| ¿Qué cuesta? | Casi nada | Elegir el minuto | Guardar las claves |

## 3. Decisión

Elegimos C. Toda solicitud que mueve dinero (retiros, depósitos, transferencias y reversos) lleva una clave de idempotencia. Si el banco ya procesó esa clave, responde con el resultado original y no aplica nada.

C es la única opción que protege al banco y no solo a la pantalla. A se puede sumar como ayuda en la pantalla, pero no reemplaza a C. B queda descartada porque rechaza retiros reales.

## 4. Consecuencias

- **+** Reintentar es seguro, venga de donde venga la solicitud.
- **+** La misma solución sirve para depósitos, transferencias y reversos.
- **−** El banco guarda cada clave procesada con su resultado.
- **−** Quien envía la solicitud tiene que generar una clave nueva por cada intento distinto y repetir la misma en cada reintento.

## 5. Preguntas abiertas

- ¿Cuánto tiempo se guarda una clave? Lo decide el Engineering Lead.
- Si llega la misma clave con datos distintos (otro monto), ¿se rechaza? Propuesta: sí, se rechaza como error de quien envía.

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión, construida en la sesión F0·3 | Engineering Lead |
