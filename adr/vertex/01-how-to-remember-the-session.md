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
  - No requiere consultar ni almacenar sesiones en el servidor en cada solicitud, lo que simplifica el escalado horizontal.
  - Funciona de forma natural entre distintos servicios si todos comparten la clave de verificación.
- **En contra:**
  - **No permite cierre manual inmediato real (`RF-094`):** un JWT sigue siendo válido hasta que expira, salvo que se agregue una lista de revocación en el servidor   (lo que devuelve la necesidad de guardar estado).
  - **Dificulta el vencimiento por inactividad (`RN-051`):** el token tiene una expiración fija, no se renueva automáticamente por actividad ni detecta sesiones   inactivas sin emitir nuevos tokens.
  - No permite implementar de forma limpia el cierre de todas las sesiones activas (`H6`) ni limitar sesiones concurrentes.

### Opción C · Token corto más token de renovación

Un token firmado que vence en pocos minutos y otro, guardado por el banco, que sirve para pedir uno nuevo mientras la persona siga activa.

- **A favor:**
  - Reduce el tráfico al almacén de sesiones para validar solicitudes frecuentes.
  - Permite revocar la renovación de la sesión en el servidor al cerrar sesión o bloquear al usuario.
- **En contra:**
  - **Ventana de exposición:** aunque el usuario cierre sesión o sea bloqueado, el token corto sigue funcionando hasta que venza (varios minutos), lo cual choca con la expectativa de cierre inmediato (`RF-094`, Escenario 7).
  - **Mayor complejidad:** requiere manejar dos tokens, rotación de tokens de renovación, lógica de refresco en el portal web y manejo de errores cuando vence el token corto.
  - Para la escala de la primera versión (50 usuarios concurrentes), añade complejidad operativa sin una ganancia crítica.

### Comparación

<!-- Turno 1. Escriban al menos tres criterios que salgan del contexto y comparen todas las opciones con ellos. -->

| Criterio | A · Sesión en servidor | B · JWT solo | C · Token corto + renovación |
|---|---|---|---|
| **Cierre manual inmediato (`RF-094`)** | Alto (invalida al instante) | Bajo (sigue válido hasta expirar) | Medio (el token corto tarda minutos en vencer) |
| **Expiración por inactividad (`RN-051`)** | Alto (control exacto de última actividad) | Bajo (expiración fija) | Medio-Alto (mediante el refresh token) |
| **Control de sesiones simultáneas / cierre global (`H6`)** | Alto (registro central) | Bajo (sin estado) | Medio-Alto (requiere revocar refresh tokens) |
| **Trazabilidad y auditoría (`RN-049`)** | Alto | Bajo | Medio |
| **Simplicidad para el equipo y MVP (E1–E3)** | Alto | Alto | Bajo (más piezas y casos borde) |
| **Escalado sin estado compartido** | Bajo-Medio (requiere store compartido) | Alto | Medio |

## 3. Decisión

**Decidimos adoptar la Opción A · Sesión guardada en el servidor** (entregando únicamente un identificador opaco al navegador).

- **¿Por qué esta y no las otras?**
  - La **Opción A** cumple de forma directa, exacta y sin rodeos las exigencias obligatorias del negocio: cierre manual inmediato (`RF-094`), vencimiento real por inactividad (`RN-051`), trazabilidad (`RN-049`) y flexibilidad total frente a las preguntas abiertas que aún debe decidir el banco (sesión única vs. múltiple y cierre global de sesiones).
  - **Por qué no la Opción B (JWT solo):** no puede invalidar un acceso de inmediato al cerrar sesión ni gestionar inactividad real sin inventar una lista de revocación, lo que anularía su ventaja principal de no tener estado.
  - **Por qué no la Opción C (Token corto + renovación):** deja una ventana donde una sesión supuestamente cerrada sigue siendo válida y aumenta la complejidad de implementación y pruebas para un equipo que está construyendo la primera versión (50 usuarios concurrentes).

## 4. Consecuencias

- **+** Cierre de sesión manual efectivo al instante en el servidor: presionar «Atrás» o reutilizar el identificador queda bloqueado de inmediato (Escenarios 7, 9 y 10 del PRD).
- **+** Bloqueo efectivo de una sesión en curso si el usuario es deshabilitado o bloqueado por seguridad.
- **+** Implementación más simple y menos propensa a errores tanto en el backend como en el portal web.
- **+** Cumplimiento natural de la auditoría (`RN-049`, `RN-050`) sin exponer datos del usuario en el navegador.
- **−** Cada petición autenticada requiere consultar el almacén de sesiones del servidor.
- **−** Al escalar a múltiples instancias del servidor, se deberá usar un almacén compartido (base de datos o caché distribuida) para evitar perder sesiones entre servidores.
- **−** Si en el futuro existen clientes externos (apps móviles o integraciones de terceros sin navegador), podría evaluarse añadir tokens en un ADR posterior.

## 5. Preguntas abiertas

- **Duración exacta de inactividad:** ¿Cuál será el tiempo máximo sin actividad antes de vencer la sesión? (El PRD propone 5 minutos; lo decide el banco).
- **Concurrencia de sesiones:** ¿Se permitirá que un usuario mantenga varias sesiones activas en distintos dispositivos o solo una? (Lo decide el banco).
- **Alcance del cierre de sesión:** ¿Cerrar sesión en un dispositivo cierra solo esa sesión o todas las sesiones activas del usuario? (Lo decide el banco).
- **Almacén técnico de sesiones:** ¿Las sesiones se guardarán en la base de datos relacional principal o en un almacén en memoria (como Redis) cuando el proyecto pase a producción? (A definir en diseño técnico).
- **Advertencia previa:** ¿Se avisará al usuario antes de que la sesión expire por inactividad y con cuánto tiempo de anticipación? (Por definir con el banco).

-

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión: Contexto y Opcion A |Adriano Figueroa Albarracin |
| 2026-12-28| Se completaron Opciones B y C, comparación, decisión, consecuencias y preguntas abiertas | Adriano Figueroa Albarracin |
