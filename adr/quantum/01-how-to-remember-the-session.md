# ADR-Q01: [La decisión en una frase. Se escribe en el turno 2]

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-15 |
| Equipo · célula | Quantum · Qubit |
| Autores | @Afposada, <!-- @usuario de GitHub de cada integrante --> |
| Relacionado | [PRD Ingresar a la plataforma](../../prd/quantum/01-sign-in.md) · RF-002, RF-094 |

## La pregunta

**¿Cómo recuerda el banco que una persona ya inició sesión?**


## 1. Contexto

Una vez que un usuario registrado y habilitado (como un **Cliente del banco**, **Administrador financiero**, **Operador de conciliación**, **Analista financiero** o **Administrador de plataforma**) inicia sesión con usuario y contraseña en **NEXUS GLOBAL DSC**, cada operación posterior debe identificar quién solicita la acción y validar que su sesión esté vigente sin volver a pedir la contraseña en cada llamada. El requerimiento **RF-094** exige que el usuario pueda cerrar sesión cuando lo desee y que la sesión venza automáticamente después de un período de inactividad, mientras que **RN-049**, **RN-050** y **RN-051** exigen auditar accesos e intentos rechazados, no almacenar contraseñas ni secretos, y bloquear temporalmente tras 5 intentos fallidos. Además, el **Backend Core (Java y Spring Boot)** es la autoridad de reglas y acceso, mientras que el **Frontend (Angular)**, **Reporting Service (Node.js)** y **Data Analytics (Python y FastAPI)** interactúan bajo interfaces autorizadas y persistencia en **PostgreSQL**.

**Ejemplo concreto:** Un cliente con sesión iniciada consulta su cuenta de ahorros con saldo simulado de `$1.500.000 COP` y revisa sus movimientos. Si a los 2 minutos selecciona *Cerrar sesión*, la sesión debe invalidarse de inmediato de modo que cualquier intento posterior de consultar saldos o acceder a vistas protegidas sea rechazado. De igual manera, si deja su sesión sin actividad durante el tiempo máximo de inactividad definido, la sesión debe expirar automáticamente y exigir autenticarse nuevamente antes de mostrar datos o ejecutar operaciones.

## 2. Opciones consideradas

### Opción A · Sesión guardada en el servidor
El banco almacena un registro de cada sesión activa (asociado al usuario, rol, estado de vigencia y última actividad) y entrega al cliente únicamente un identificador opaco de sesión. Cerrar sesión invalida o elimina ese registro en el servidor.
* **A favor:** Permite revocar el acceso de inmediato al cerrar sesión o detectar un bloqueo/incidencia; facilita el control centralizado del tiempo de inactividad real y la trazabilidad del ciclo de vida de la sesión en el backend.
* **En contra:** Requiere validar o actualizar el estado de la sesión en el servidor/almacén compartido en las solicitudes protegidas, añadiendo dependencia y latencia del almacén de sesiones si crece la concurrencia.

### Opción B · Token firmado con vencimiento (JWT)
El banco emite un token firmado (JWT) con la identidad del usuario y una fecha de expiración (`exp`). El servidor no conserva estado de sesión y verifica firma y vigencia en cada petición.
* **A favor:** Evita consultar un almacén de sesiones en cada petición y facilita la validación rápida en servicios distribuidos.
* **En contra:** Cerrar sesión antes de la hora de expiración (`exp`) no invalida por sí solo el token ya emitido (obliga a mantener listas de revocación/denylist con estado), y medir la *inactividad real* frente a una expiración fija resulta impreciso sin mecanismos adicionales.

### Opción C · Token corto más token de renovación
El banco entrega un token firmado de corta duración para las llamadas habituales y un *refresh token* gestionado por el banco para obtener nuevos tokens cortos mientras haya actividad.
* **A favor:** Reduce la ventana de exposición de un token de acceso de corta vida y permite mantener sesiones activas mientras exista uso legítimo.
* **En contra:** Incrementa la complejidad de implementación y pruebas (emisión, renovación, manejo de errores en Angular y coordinación entre servicios), y si el token corto sigue vigente tras cerrar sesión puede requerir revocación adicional para corte inmediato.

### Comparación

| Criterio (derivado del contexto) | Opción A · Sesión en servidor | Opción B · JWT con vencimiento | Opción C · Token corto + renovación |
|---|---|---|---|
| **Cierre de sesión inmediato (RF-094)** | **Alta** — Invalida la sesión en el servidor al instante. | **Baja** — Sigue vigente hasta `exp` sin lista de revocación. | **Media-Alta** — Bloquea renovación; exige revocación adicional si se busca corte inmediato. |
| **Vencimiento por inactividad real (RF-094 / RN-051)** | **Alta** — Controla vigencia y última actividad en el servidor. | **Baja** — Basado en tiempo fijo desde emisión, no en inactividad. | **Media-Alta** — Renueva con actividad, con mayor complejidad de flujo. |
| **Alineación con Backend Core y auditoría (RN-049 / RT-002)** | **Alta** — Control centralizado y trazable desde el backend. | **Media** — Menos estado, pero revocación y auditoría de sesión requieren apoyo extra. | **Media** — Más piezas y estados de token que auditar y sincronizar. |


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
| 2026-12-15 | Primera versión, sesión F0·3 | Andres Felipe Posada Valencia|
