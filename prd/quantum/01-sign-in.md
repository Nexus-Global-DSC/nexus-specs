# PRD · Ingresar a la plataforma

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Qubit |
| Autores | Andres Felipe Posada Valencia, Edison Norvey Luis Sanchez, Juan Carlos Corrales Ramírez, Bryan Andres Granados Percy|
| Estado | Borrador |
| Caso de uso | CU-001 Autenticarse |
| Requerimientos | RF-002, RF-094 |
| Reglas de negocio | RN-049, RN-050, RN-051, RN-053 |
| Criterios del cliente | CA-019 |

## 1. Problema

El banco necesita verificar la identidad de cada cliente y de cada empleado antes de darle acceso a sus cuentas, a sus productos financieros o a sus herramientas de trabajo. Si esta verificación no existe o falla, el dinero de los clientes y las operaciones internas quedan expuestos a accesos no autorizados, suplantación de identidad y pérdidas financieras. Por eso, quien no demuestre quién es no debe poder entrar.

## 2. Usuarios

- **Cliente.** Ingresa con sus credenciales para consultar saldos, revisar movimientos y operar sus productos financieros.
- **Ejecutivo o gestor de banca.** Ingresa con su identidad corporativa para atender solicitudes de clientes y gestionar operaciones autorizadas.
- **Dirección empresarial.** Ingresa a su entorno ejecutivo para consultar la información financiera consolidada.
- **Operador de conciliación.** Ingresa con su perfil operativo para comparar los registros internos contra fuentes externas.
- **Analista financiero.** Ingresa con su perfil de consulta para ver reportes, indicadores y resultados analíticos.

## 3. Historias de usuario

- **H1.** Como cliente, quiero verificar mi identidad con mis credenciales y factores de seguridad, para consultar mis saldos, revisar mis movimientos y operar mis productos con la tranquilidad de que solo yo tengo acceso a mi dinero.
- **H2.** Como ejecutivo o gestor de banca, quiero iniciar sesión con mi identidad corporativa, para atender solicitudes de clientes y gestionar operaciones autorizadas sin comprometer la seguridad ni la trazabilidad de mis acciones.
- **H3.** Como dirección empresarial, quiero acceder de forma segura a mi entorno ejecutivo, para consultar la información financiera consolidada, los ingresos, los costos y los indicadores que respaldan la toma de decisiones del banco.
- **H4.** Como operador de conciliación, quiero autenticarme según mi perfil operativo, para comparar los registros internos contra fuentes externas manteniendo la integridad y la auditoría del proceso.
- **H5.** Como analista financiero, quiero ingresar con mi perfil de consulta autorizado, para ver los reportes y los indicadores que necesito y evaluar el desempeño financiero sin alterar datos operativos.

## 4. Criterios de aceptación

### Escenario 1 · Ingreso correcto

- **Dado** que el usuario `cliente01` está activo y no tiene intentos fallidos
- **Cuando** `cliente01` ingresa con su usuario y su contraseña correctos
- **Entonces** `cliente01` entra a la plataforma con una sesión abierta
- **Y** solo puede ver y hacer lo que permite su rol
- **Y** el ingreso queda registrado con el usuario, la fecha y el resultado

### Escenario 2 · Contraseña incorrecta

- **Dado** que el usuario `cliente01` está activo y no tiene intentos fallidos
- **Cuando** `cliente01` intenta ingresar con una contraseña incorrecta
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje dice que el usuario o la contraseña son incorrectos, sin decir cuál de los dos falló
- **Y** `cliente01` queda con 1 intento fallido
- **Y** el intento queda registrado con su resultado, sin guardar la contraseña

### Escenario 3 · Usuario que no existe

- **Dado** que no existe ningún usuario `cliente99`
- **Cuando** alguien intenta ingresar como `cliente99`
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje es el mismo del escenario 2, para no revelar si el usuario existe

### Escenario 4 · Quinto intento fallido

- **Dado** que el usuario `cliente01` está activo y tiene 4 intentos fallidos seguidos
- **Cuando** `cliente01` intenta ingresar otra vez con una contraseña incorrecta
- **Entonces** el ingreso queda rechazado
- **Y** `cliente01` queda bloqueado durante 15 minutos
- **Y** el bloqueo queda registrado con su motivo

### Escenario 5 · Usuario bloqueado por intentos

- **Dado** que el usuario `cliente01` fue bloqueado por intentos fallidos hace 5 minutos
- **Cuando** `cliente01` intenta ingresar con su usuario y su contraseña correctos
- **Entonces** el ingreso queda rechazado
- **Y** el mensaje explica que el usuario está bloqueado temporalmente, sin mostrar información interna

### Escenario 6 · Usuario bloqueado por el administrador

- **Dado** que el usuario `ejecutivo01` tiene estado bloqueado
- **Cuando** `ejecutivo01` intenta ingresar con su usuario y su contraseña correctos
- **Entonces** el ingreso queda rechazado

### Escenario 7 · Cierre de sesión

- **Dado** que el usuario `cliente01` tiene una sesión abierta
- **Cuando** `cliente01` cierra su sesión
- **Entonces** la sesión queda cerrada
- **Y** para volver a consultar u operar, `cliente01` tiene que ingresar de nuevo

### Escenario 8 · Sesión vencida por falta de uso

- **Dado** que el usuario `cliente01` tiene una sesión abierta
- **Y** lleva sin usar la plataforma más del tiempo máximo permitido
- **Cuando** `cliente01` intenta consultar el saldo de una de sus cuentas
- **Entonces** la consulta queda rechazada porque la sesión venció
- **Y** `cliente01` tiene que ingresar de nuevo

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-049 | Lo importante queda registrado: quién, qué, cuándo, desde dónde y con qué resultado, también los intentos rechazados. |
| RN-050 | El registro de eventos solo crece y nunca guarda contraseñas. |
| RN-051 | Tras 5 intentos fallidos, el usuario queda bloqueado 15 minutos. La sesión vence sola tras un tiempo sin uso. |
| RN-053 | Los mensajes de error explican qué pasó sin mostrar información interna. |

## 6. Fuera de alcance

- **Pantalla de ingreso del portal, panel de inicio y menú según el rol** (RF-066, RF-067, RF-078). Van en la entrega E2, en el PRD del portal web. Este PRD cubre el ingreso de la entrega E1 (RF-002, RF-094).
- **Crear usuarios, asignarles un rol, y bloquearlos o reactivarlos** (RF-001). Va en el PRD de CU-002 Administrar usuarios y permisos. El escenario 6 parte de un usuario que ya está bloqueado.
- **Definir los permisos de cada rol y aplicarlos dentro de cada módulo** (RF-003, RN-046 a RN-048, CA-015). Va en el PRD de CU-002 y en el PRD de cada módulo. Este PRD solo exige que, al ingresar, el usuario quede limitado a lo que permite su rol.
- **Consultar el registro de eventos y garantizar que nadie lo edite ni lo borre** (RF-083, RF-084). Va en el PRD de CU-015 Consultar auditoría. Este PRD solo exige que los ingresos, los rechazos y los bloqueos queden registrados.
- **Avisar al usuario que quedó bloqueado por intentos fallidos** (RF-092). Va en la entrega E3, en el PRD de CU-018 Recibir notificaciones.
- **Recuperar o cambiar la contraseña.** Ninguno de los dos documentos lo pide, así que no tiene entrega asignada.

## 7. Preguntas abiertas


| ID | Pregunta / Definición pendiente | Impacto en `01-sign-in` | Responsable de decidir | Estado |
|---|---|---|---|---|
| **PA-01** | ¿Cuál es el tiempo exacto de expiración por inactividad (*idle timeout*) y duración máxima de sesión para los clientes frente a los perfiles internos (*Ejecutivo, Dirección, Operador de conciliación, Analista financiero*)? | Define el manejo de tokens, cierre automático de sesión y criterios de aceptación de seguridad. | **El banco** (Seguridad de la Información / Cumplimiento) | Abierta |
| **PA-02** | ¿Cuántos intentos fallidos consecutivos disparan el bloqueo temporal de cuenta, cuánto dura el bloqueo y qué mecanismo permite el desbloqueo (autoservicio vs. mesa de ayuda)? | Afecta directamente los flujos alternos de error de credenciales y mensajes al usuario en H1–H5. | **El banco** (Riesgo Operativo / Seguridad) | Abierta |
| **PA-03** | ¿El segundo factor de autenticación (MFA/OTP) será obligatorio en cada inicio de sesión para todos los roles o aplicará únicamente ante cambios de dispositivo/IP o perfiles administrativos? | Determina si la pantalla de validación MFA es un paso fijo o condicional dentro del flujo de ingreso. | **El banco** / **Engineering Lead** | Abierta |
| **PA-04** | ¿Qué proveedor de identidad (IdP) y protocolo estándar (OAuth 2.0 / OIDC, Keycloak, Auth0, Azure AD/Entra ID o servicio legado del core) se integrará para emitir los tokens de acceso? | Condiciona la arquitectura de integración del frontend/backend y los códigos de error de autenticación. | **Engineering Lead** | Abierta |
| **PA-05** | ¿Se permite mantener sesiones simultáneas activas en múltiples dispositivos/navegadores para un mismo usuario o el nuevo ingreso debe invalidar la sesión anterior? | Define la política de control de concurrencia y trazabilidad de auditoría por sesión. | **El banco** / **Engineering Lead** | Abierta |
| **PA-06** | ¿Qué eventos específicos de auditoría (IP, dispositivo, timestamp, rol, motivo de fallo) exige almacenar la célula de seguridad/auditoría y bajo qué formato o contrato de eventos? | Impacta la trazabilidad obligatoria al registrar intentos exitosos y fallidos de ingreso. | **El Banco** (Arquitectura / Seguridad & Auditoría) | Abierta |
| **PA-07** | ¿Cuáles son las condiciones y restricciones de negocio que debe cumplir el cliente (estado de cuenta activo, validación KYC, ausencia de bloqueos legales/operativos) para habilitar su ingreso y permitir la operación bancaria? | Define las validaciones posteriores a la verificación de credenciales antes de otorgar acceso al dashboard operativo (H1). | **El banco** (Negocio / Cumplimiento) | Abierta |

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión, escrita en la sesión F0·2 | Andres Felipe Posada Valencia |
| 2026-12-10 | Criterios de aceptación y escenarios de falla | Edison Norvey Luis Sanchez |
|2026-12-11| Reglas de negocio y Fuera de alcance|Bryan Andres Granados Percy|
| 2026-12-11 | Identificacion y documentacion de Preguntas abiertas y responsable de su resolución| Juan Carlos Corrales Ramírez|


> **Nota sobre la participación del equipo:** Los integrantes del grupo Bryan Andres Granados Percy, Juan Carlos Corrales Ramírez.  No pudieron registrar sus commits o actividad directamente en este repositorio de GitHub debido a inconvenientes técnicos con los permisos de acceso en la plataforma. Esta incidencia ya fue reportada y se encuentra actualmente en proceso de resolución por parte del departamento de ingeniería.
