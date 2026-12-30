# ADR-V03 · [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-30 |
| Equipo · célula | Vertex · Route |
| Autores | @fpereza <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Abrir una cuenta](../../prd/vertex/03-open-an-account.md) · RF-007, RF-087 |

## La pregunta

**¿Cómo se genera el número de cuenta?**

## 1. Contexto

<!-- Turno 1. Escriban el contexto con sus palabras. Partan de este texto y complétenlo con un caso con datos concretos, como los escenarios de su PRD. -->

Los números de cuenta son identificadores únicos que se utilizan para la administración de cuentas y/u oblicagiones entre clientes y el banco durante su relación comercial, lo que permite a los clientes y al personal del banco acceder a la información de la cuenta, los saldos y el historial de transacciones. Por tanto, los números de cuenta se utilizan para facilitar distintas operaciones sobre la cuenta como son consultas, depósitos, retiros, transferencias y facturación automática.

Cada banco o entidad financiera establece los términos y condiciones que regirán las operaciones sobre los distintos tipos de cuentas que ofrece. El uso de prefijos o sufijos es opcional, su estructura (formato y longitud) varía entre diferentes entidades para uso interno o a nivel nacional, en algunos casos puede contener datos de verificación. Aunque también existen algunos formatos internacionales estandarizados para facilitar su gestión e intercambio a nivel transaccional fuera de la propia entidad financiera o entre distintos países. Uno de los formatos más conocidos es el IBAN o International Bank Account Number.

RF-007 pide que cada cuenta tenga un número propio, con el ejemplo AH-000123. RF-087 dice que habrá varios tipos de cuenta y que se pueden agregar tipos sin cambiar las reglas. El número lo van a leer y dictar personas.

## 2. Opciones consideradas

<!-- Turno 1. Para cada opción: lo que tiene a favor y en contra. Pueden agregar otra opción. -->
<!-- Pista: ¿Qué pasa si dos administradores abren una cuenta en el mismo segundo? ¿Y si alguien dicta mal un número? -->

### Opción A · Prefijo por tipo y consecutivo por tipo

AH-000001, AH-000002… y otro contador para cada tipo nuevo (ej. PR-000001, PR-000002…)

- **A favor:** Mayor facilidad para determinar el tipo de cuenta mediante su número. Los ceros a la izquierda del consecutivo siempre se mantienen. Una longitud menor en el número soporta mayor cantidad de cuentas para cada tipo.
- **En contra:** Prefijo ambiguo (ej. PR es préstamo o pensión de retiro). Revela información de clientes y su relación con el banco. Mayor propensión a errores en la lectura, dictado y escritura de los números de cuentas (genera confusión entre dígito cero y la vocal "O"; o entre dígito uno y las letras "L" minúscula o "i" mayúscula). Incrementa probabilidad de errores al no contar con dígito verificador. Incrementa la longitud de números de tarjetas de crédito.

### Opción B · Prefijo por tipo y consecutivo global

Un solo contador para todo el banco; el prefijo solo dice el tipo. (ej. AH-000001, AH-000002, PR-000003, PR-000004…)

- **A favor:** Mayor facilidad para determinar el tipo de cuenta mediante su número. Los ceros a la izquierda del consecutivo siempre se mantienen.
- **En contra:** Prefijo ambiguo (ej. PR es préstamo o pensión de retiro). Revela información de clientes y su relación con el banco. Mayor propensión a errores en la lectura, dictado y escritura de los números de cuentas (genera confusión entre dígito cero y la vocal "O"; o entre dígito uno y las letras "L" minúscula o "i" mayúscula). Incrementa probabilidad de errores al no contar con dígito verificador. Una longitud menor en el número reduce la cantidad de cuentas totales que pueden ser abiertas. Incrementa la longitud de números de tarjetas de crédito.

### Opción C · Número con dígito de verificación

Consecutivo más un dígito final calculado, para detectar errores al dictarlo o copiarlo.

- **A favor:** Encapsula información de clientes y su relación con el banco. Menor propensión a errores en la lectura, dictado y escritura de los números de cuentas (evita confusión entre dígito cero y la vocal "O"; o entre dígito uno y las letras "L" minúscula o "i" mayúscula). Reduce probabilidad de errores al validar dígito verificador. Admite prefijos numéricos permitiendo tipificar la cuenta (como en opciones A o B) y a la vez facilitar el cálculo del dígito verificador. No incrementa la longitud de números de tarjetas de crédito.
- **En contra:** Mayor dificultad para determinar el tipo de cuenta mediante su número. Una longitud menor en el número reduce la cantidad de cuentas totales que pueden ser abiertas. Los ceros a la izquierda del consecutivo pueden perderse al tratarse como tipo numérica en lugar de alfanumérica.

### Comparación

<!-- Turno 1. Escriban al menos tres criterios que salgan del contexto y comparen todas las opciones con ellos. -->

| Criterio | A · Alfanumérico por tipo | B · Alfanumérico global | C · Numérico verificado |
|---|---|---|---|
| ¿Facilita conocer tipo de cuenta? | Sí | Sí | No |
| ¿Encapsula tipo de relación? | No | No | Si |
| ¿Más cuentas con menor longitud? | No | Si | Si |
| ¿Reduce numeración de tarjetas? | No | No | Si |
| ¿Soporta verificación del número? | No | No | Si |
| ¿Reduce errores lectura/dictado/escritura? | No | No | Si |
| ¿Qué cuesta? | Mayor tasa de rechazos en transacciones y reclamaciones por errores en números de cuentas | Mayor tasa de rechazos en transacciones y reclamaciones por errores en números de cuentas | Procesamiento al calcular y verificar el número de cuenta |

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
| 2026-12-12 | Primera versión, sesión F0·3 | Engineering Lead |
| 2026-12-30 | Agregar contexto, opciones y comparación | Francisco Pérez |
