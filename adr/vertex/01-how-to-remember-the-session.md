# ADR-V01 · Usar sesiones guardadas en el servidor con identificador opaco en cookie segura

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 17-12-2026 |
| Equipo · célula | Vertex · Graph |
| Autores | Cristian Quesada Cossio · Adriano Figueroa Albarracin · Nelson Andres Montaño Panameño |
| Relacionado | PRD Ingresar a la plataforma · RF-002, RF-094, RN-049, RN-050, RN-051, RN-053, CA-019 |

## La pregunta

¿Cómo recuerda el banco que una persona ya inició sesión?

## 1. Contexto

Después de entrar con usuario y contraseña `RF-002`, cada operación tiene que saber quién la pide sin volver a pedir la contraseña. Al mismo tiempo, la plataforma de banca digital exige:

- **Cierre manual inmediato y vencimiento por inactividad `RF-094`, `RN-051`:** El usuario debe poder cerrar sesión cuando lo desee (invalidándola al instante) y la sesión debe vencer automáticamente tras un período sin uso.
- **Control estricto y trazabilidad `RN-049`, `RN-050`:** Cada evento relevante incluidos intentos rechazados y cierres de sesión debe registrar quién, qué, cuándo, desde dónde y con qué resultado, en un registro de solo crecimiento sin almacenar contraseñas.
- **Posible control de concurrencia y cierre global (Preguntas abiertas del PRD):** El banco aún debe decidir si permitirá múltiples sesiones simultáneas o una sola por usuario, y si el usuario podrá cerrar todas sus sesiones activas desde un dispositivo `H6`.
- **No exposición de información interna `RN-053`:** Ni los mensajes ni los mecanismos enviados al cliente deben filtrar detalles internos de la plataforma.

## 2. Opciones

### Opción A · Sesión guardada en el servidor
El banco guarda un registro de cada sesión abierta `con usuario, estado, fecha de creación y última actividad` y le entrega al navegador solo un identificador opaco aleatorio. Cerrar sesión es borrar o invalidar ese registro.

- **A favor:** 
- Permite **invalidación inmediata** al cerrar sesión manualmente `RF-094`, al bloquear al usuario por 5 intentos fallidos `RN-051`, `CA-019` o si se decide cerrar todas las sesiones activas desde un dispositivo `H6`. 
- Facilita el control exacto del **tiempo de inactividad**  o `última actividad`, actualizándolo en el servidor con cada solicitud.  
- Facilita aplicar la regla de **sesión única por usuario** o detectar inicios de sesión desde otro dispositivo si el banco lo aprueba. 
- No expone datos del usuario ni del rol en el navegador solo `un identificador opaco`.  
- Excelente trazabilidad `RN-049`: el servidor conoce siempre qué sesiones están activas y cuándo expiraron.

- **En contra:** 
- Requiere una lectura/escritura en almacenamiento del servidor en cada solicitud autenticada.
- Si la plataforma escala a múltiples servidores en el futuro, requiere un almacén de sesiones compartido (como una base de datos o caché centralizada) para que todos vean las mismas sesiones.

### Opción B · Token firmado con vencimiento (JWT)

El banco entrega un token firmado que dice quién es la persona y hasta cuándo vale. No guarda nada; cada solicitud trae el token.

- **A favor:**
- **En contra:**

### Opción C · Token corto más token de renovación

Un token firmado que vence en pocos minutos y otro, guardado por el banco, que sirve para pedir uno nuevo mientras la persona siga activa.

- **A favor:**
- **En contra:**

### Comparación

<!-- Turno 1. Escriban al menos tres criterios que salgan del contexto y comparen todas las opciones con ellos. -->

| Criterio | A | B | C |
|---|---|---|---|
| |  |  |  |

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
| 2026-12-12 | Primera versión: Contexto y Opcion A |Adriano Figueroa Albarracin |
