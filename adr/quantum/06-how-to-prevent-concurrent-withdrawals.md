# ADR-Q06 ·  Verificar que nadie cambió la cuenta

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-17-12 |
| Equipo · célula | Quantum · Plasma |
| Autores | Deimer Herrera - Mateo Beltrán - Simon Cardona |
| Relacionado | [PRD Registrar un retiro](../../prd/quantum/06-record-a-withdrawal.md) · RF-014 |

## La pregunta

**¿Qué pasa si dos retiros llegan al mismo tiempo sobre la misma cuenta?**

## 1. Contexto

La cuenta AH-000001 está activa y tiene un saldo de USD 100. Al mismo tiempo llegan dos retiros distintos de USD 80, por ejemplo uno desde el celular del titular y otro desde otro dispositivo con acceso a la cuenta. Cada retiro consulta el saldo, verifica que alcanza y lo descuenta. Si los dos consultan antes de que el otro descuente, ambos ven USD 100, ambos se aprueban y la cuenta queda en USD -60.
Esto rompe dos reglas del PRD 06: RN-017 (no hay sobregiros) y RN-018 (el descuento y el registro se confirman juntos o no se confirma ninguno).
La limitación es que los dos retiros son legítimos: no son la misma solicitud repetida, así que la clave de idempotencia (ADR-0002) no los distingue. Tampoco se puede rechazar un retiro solo por llegar junto a otro, porque si hubiera saldo para ambos, los dos deberían aplicarse.

RF-014: un retiro solo se registra si el saldo alcanza; no hay sobregiros. La cuenta tiene USD 100 y llegan dos retiros de USD 80 en el mismo instante. Si los dos leen el saldo antes de que el otro lo descuente, los dos ven USD 100.

## 2. Opciones consideradas

### Opción A · No controlarlo

Cada retiro lee el saldo y lo descuenta. Se confía en que es raro.

- **A favor:** La transacción fue exitosa. 
- **En contra:** Según la RN-017, habría sobregiro.

### Opción B · Bloquear la cuenta mientras se procesa

El primer retiro aparta la cuenta; el segundo espera a que termine y entonces lee el saldo nuevo.

- **A favor:** Por seguridad del cliente, el sistema rechaza la transacción.
- **En contra:** El cliente no puede acceder a sus fondos. 

### Opción C · Verificar que nadie cambió la cuenta

Cada retiro guarda solo si la cuenta sigue como la leyó; si cambió, vuelve a leer y lo intenta de nuevo.

- **A favor:** Hay una doble verificación y un único retiro.
- **En contra:** Puede generar errores en los montos a consultar.

### Comparación


| Criterio | A · No controlado | B · Bloquear la cuenta mientras se procesa | C · Verificar que nadie cambió la cuenta|
|---|---|---|---|
| Evita el sobregiro (RN-017) | Sí | Sí | Sí |
| Cumple el todo o nada (RN-018) | Sí | Sí | Sí |
| Registra el motivo exacto del rechazo (RN-014) | Sí | No: solo sabe que no descontó | Sí |
| Aplica los dos retiros si hay saldo para ambos | Sí | Sí | Sí, aunque puede agotar reintentos |
| Hace esperar al cliente | Un instante, solo si hay choque | No | No, pero reintenta si hay choque |
| Costo de construirlo | Bajo: la base de datos lo trae | Bajo: una sola orden | Medio: versión de la cuenta y reintentos |

## 3. Decisión

Elegimos la opcion C porque permite que el sistema verifique si el saldo de la cuenta ha cambiado antes de confirmar un retiro, evitando asi un sobregiro.

C es la opcion mas viable porque protege la transaccion del cliente  y asegura el saldo de su cuenta y previene el bloqueo de la cuenta como lo dice la opcion B y evita sobregiros como la opcion A.

## 4. Consecuencias

- + La cuenta nunca queda en negativo: si otro retiro cambió la cuenta, se vuelve a leer el saldo actualizado.
- + La cuenta registra el motivo exacto del rechazo.
- − Un retiro podría rechazarse aunque había saldo, solo por perder todos sus intentos; ese rechazo necesita su propio motivo (RN-014).

## 5. Preguntas abiertas

- ¿Cuánto tiempo máximo puede esperar un retiro antes de rechazarse?
- ¿El sistema como detecta un sobregiro?
- ¿Cuánto tiempo tarda el sistema en identificar un sobregiro?
- ¿Qué respuesta debe generar el sistema en caso de doble intento?
- ¿Que tan probable es que un error genere un cambio en la cuenta?

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión, sesión F0·3 | |
| 2026-17-12 | Turno 1, Simon Cardona | |
| 2026-17-12 | Turno 2, Deimer Herrera | |
| 2026-17-12 | Turno 3, Mateo Beltrán | |








