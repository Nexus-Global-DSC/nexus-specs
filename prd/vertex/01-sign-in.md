# PRD · Ingreso a la plataforma

<!--
Cómo usar esta plantilla
1. Copia todo este archivo en prd/<team>/<number>-<feature>.md. Por ejemplo: prd/quantum/03-open-an-account.md.
2. Reemplaza todo lo que está entre corchetes [ ].
3. Borra estos comentarios cuando termines. No se ven en GitHub, pero ocupan espacio.
4. Mira prd/example-transfer-between-accounts.md para ver cada sección llena.

Un PRD dice qué se construye, para quién y cómo sabremos que quedó bien.
Nunca dice pantallas, tablas, clases ni tecnologías.
-->

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Node · Graph |
| Autores | Cristian Quesada Cossio · Adriano Figueroa Albarracin · Nelson Andres Montaño Panameño|
| Estado | En Revicion |
| Caso de uso | CU-001 Autenticarse cualquier usuario |
| Requerimientos | RF-002, RF-094 |
| Reglas de negocio | RN-049, RN-050, RN-051, RN-053 |
| Criterios del cliente | CA-019 |


## 1. Problema

La funcionalidad de ingreso debe permitir que los usuarios registrados accedan  mediante sus credenciales. La plataforma debe validar las credenciales, verificar las condiciones de acceso y gestionar las sesiones, incluyendo su cierre manual y automático por inactividad.

Si esta funcionalidad no existe, la plataforma estaría expuesta a riesgos como acceso no autorizado, suplantación de identidad, exposición de información sensible, fraude y falta de trazabilidad de los intentos de acceso.

## 2. Usuarios

- **Usuarios registrado**. Persona que cuenta con credenciales de acceso y necesita autenticarse para ingresar a la plataforma y utilizar las funcionalidades autorizadas según su rol.

## 3. Historias de usuario

- **H1.** Como **usuario registrado**, quiero **ingresar** a la plataforma mediante mi usuario y contraseña, para acceder de manera segura a las funcionalidades disponibles según mi perfil.
- **H2.** Como **usuario autenticado**, quiero poder **cerrar** mi sesión cuando lo desee y que esta finalice automáticamente después de un período de inactividad, para **proteger** el acceso a mi cuenta.
- **H3.** Como **usuario registrado**, quiero que la plataforma **rechace** el ingreso cuando mis credenciales sean incorrectas, para **proteger** mi cuenta frente a intentos de acceso no autorizados.
- **H4.** Como **usuario registrado**, quiero que mi cuenta se **bloquee** temporalmente después de cinco intentos fallidos de autenticación, para **protegerla** frente a intentos de acceso no autorizados.
- **H5**. **Cierre manual de sesión.** Como usuario autenticado de NEXUS GLOBAL DSC, quiero cerrar mi sesión cuando lo desee, para impedir que otras personas accedan a mi cuenta desde el dispositivo que estoy utilizando.
- **H6.** Como **usuario autenticado**, quiero poder **finalizar** todas mis sesiones activas desde un dispositivo, para **evitar** que otras personas puedan acceder a mi cuenta desde sesiones que hayan quedado abiertas. **(Por revisar)**
- **H7.** Como **usuario autenticado**, quiero que mi sesión se **cierre** automáticamente después de un período de inactividad, para **evitar** que personas no autorizadas accedan a mi cuenta y a mi información bancaria.
- **H8.** Como **usuario no autenticado**, quiero que la plataforma **impida** el acceso a las funcionalidades internas sin una autenticación válida, para **evitar** que personas no autorizadas puedan acceder a información bancaria o realizar operaciones sin identificarse.
- **H9.** Como usuario **registrado**, quiero que la plataforma no permita **continuar** intentando iniciar sesión después de cinco intentos fallidos de autenticación, para **evitar** que mi cuenta quede expuesta a intentos de acceso no autorizados.

## 4. Criterios de aceptación
Los siguientes escenarios permiten verificar el comportamiento esperado de las historias de usuario. El escenario de bloqueo por cinco intentos corresponde al criterio oficial CA-019. Los demás escenarios son propuestas de aceptación que deben validarse con el equipo.

### Escenario 1 · Ingreso exitoso

- **Dado** que existe un usuario registrado, su cuenta está habilitada y conoce sus credenciales
- **Cuando** el usuario intenta ingresar con su usuario y contraseña correctos.
- **Entonces** la plataforma valida las credenciales y permite el acceso.


### Escenario 2 · Rechaso por credenciales incorrectas

- **Dado** que existe un usuario registrado y su cuenta está habilitada.
- **Cuando** intenta ingresar con un usuario o contraseña incorrectos.
- **Entonces** la plataforma debe rechazar el acceso.
- **Y** debe mostrar un mensaje genérico, sin indicar cuál de los dos datos es incorrecto.


### Escenario 3 · Bloqueo por 5 intentos fallidos

- **Dado** que un usuario ha realizado cuatro intentos fallidos de autenticación.
- **Cuando** realiza un quinto intento con credenciales incorrectas.
- **Entonces** la plataforma debe bloquear la cuenta durante 15 minutos.
- **Y** debe registrar el evento para mantener la trazabilidad.

### Escenario 4 · Bloqueo por cinco intentos fallidos

- **Dado** que un usuario ha realizado cuatro intentos fallidos de autenticación.
- **Cuando** realiza un quinto intento con credenciales incorrectas.
- **Entonces** la plataforma debe bloquear la cuenta durante 15 minutos.
- **Y** debe registrar el evento de bloqueo para mantener la trazabilidad.

### Escenario 5 · Intento de ingreso durante el bloqueo

- **Dado** que una cuenta se encuentra bloqueada por cinco intentos fallidos de autenticación.
- **Y** todavía no han transcurrido los 15 minutos establecidos.
- **Cuando** el usuario intenta ingresar, incluso con credenciales correctas.
- **Entonces** la plataforma debe rechazar el acceso mientras el bloqueo permanezca activo.
- **Y** debe mantener el tiempo de bloqueo original, sin reiniciar ni extender su duración.

### Escenario 6 · Finalización del bloqueo temporal

- **Dado** que una cuenta ha cumplido los 15 minutos de bloqueo temporal.
- **Cuando** el usuario intenta ingresar nuevamente con sus credenciales correctas.
- **Entonces** la plataforma debe validar las credenciales y permitir el acceso.

### Escenario 7 · Cierre manual de sesión

- **Dado** que un usuario tiene una sesión activa en NEXUS GLOBAL DSC.
- **Cuando** selecciona la opción de cerrar sesión.
- **Entonces** la plataforma debe finalizar inmediatamente la sesión.
- **Y** debe impedir el acceso a las funcionalidades protegidas hasta que el usuario vuelva a autenticarse.

### Escenario 8 · Expiración automática por inactividad

- **Dado** que un usuario tiene una sesión activa en NEXUS GLOBAL DSC.
- **Y** permanece sin actividad durante el período establecido.
- **Cuando** se cumple el tiempo máximo de inactividad.
- **Entonces** la plataforma debe finalizar automáticamente la sesión.
- **Y** debe impedir el acceso a las funcionalidades protegidas hasta que el usuario vuelva a autenticarse con sus credenciales.

### Escenario 9 · Intento de acceso después de la expiración de sesión
- **Dado** que un usuario tenía una sesión activa en NEXUS GLOBAL DSC.
- **Y** la sesión finalizó automáticamente por inactividad.
- **Cuando** el usuario presiona el botón «Atrás» del navegador o intenta regresar a una operación protegida.
- **Entonces** la plataforma debe impedir el acceso a dicha operación.
- **Y** debe solicitar al usuario autenticarse nuevamente con sus credenciales para ingresar.

### Escenario 10 · Acceso sin autenticación

**Dado** que un usuario no ha iniciado sesión o su sesión ha finalizado.
**Cuando** intenta acceder a una funcionalidad protegida.
**Entonces** la plataforma debe impedir el acceso.
**Y** debe solicitar que el usuario se autentique nuevamente.

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-049 | Registrar los eventos importantes indicando quién, qué, cuándo, desde dónde y con qué resultado, incluidos los intentos rechazados. |
| RN-050 | El registro de eventos solo puede crecer; no se permite modificar ni eliminar los registros y nunca se almacenan contraseñas. |
| RN-051 | Después de cinco intentos fallidos de autenticación, el usuario queda bloqueado durante 15 minutos. La sesión vence automáticamente después de un período de inactividad. |
| RN-053 | Los mensajes de error deben explicar qué ocurrió sin revelar información interna. (Propuesto) |

## 6. Fuera de alcance

La funcionalidad de ingreso a la plataforma se limita a validar las credenciales del usuario, verificar el estado de su cuenta y gestionar el inicio y cierre de sesión.

Las siguientes funcionalidades no forman parte de este PRD:

* Registro y creación de usuarios.

* Modificación y eliminación de usuarios.

* Administración de perfiles y datos personales.

* Asignación y administración de roles y permisos.

* Desbloqueo manual de cuentas por parte de un administrador.

* Administración de usuarios y cuentas.

Funcionalidades posteriores a la autenticación que correspondan a otros módulos o equipos.

## ## 7. Preguntas abiertas

Las siguientes preguntas requieren definición y aprobación por parte del banco antes de establecer el comportamiento definitivo de la gestión de sesiones:

1. **¿Se permitirá que un usuario mantenga varias sesiones activas en diferentes dispositivos o solamente una sesión por usuario?**  
   Lo decide el banco.

2. **¿Al cerrar sesión desde un dispositivo se deben finalizar todas las sesiones activas del usuario?**  
   Lo decide el banco.

3. **¿La plataforma debe notificar al usuario cuando se inicia una nueva sesión desde otro dispositivo?**  
   Lo decide el banco.

4. **¿Qué debe hacer la plataforma cuando se intenta iniciar una nueva sesión mientras el usuario ya tiene una sesión activa en otro dispositivo?**  
   Se propone rechazar el nuevo ingreso, conservar la sesión existente, notificar al titular y registrar el evento.  
   Lo decide el banco.

5. **¿Cuál será el tiempo máximo de inactividad antes de finalizar automáticamente una sesión?**  
   Se propone un máximo de cinco minutos por seguridad. Lo decide el banco.

6. **¿La plataforma debe advertir al usuario antes de que su sesión finalice automáticamente por inactividad?**  
   En caso afirmativo, ¿con cuánto tiempo de anticipación debe mostrarse la advertencia?  
   Lo debe definir el equipo con el banco.

7. **¿La plataforma debe incluir una funcionalidad de recuperación o restablecimiento de contraseña?**  
   Su inclusión y comportamiento deben ser definidos y aprobados por el banco.


## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 10/12/2026 | Creación del PRD y definición del problema, usuarios e historias de usuario. | Cristian Quesada Cossio y Adriano Figueroa Albarracin |
| 11/12/2026 | Elaboración de criterios de aceptación, reglas de negocio, delimitación del alcance y preguntas abiertas. | Adriano Figueroa Albarracin |
| 17/12/2026 | Revisión de historias duplicadas, ajuste de escenarios, depuración de reglas y aclaración de decisiones pendientes.. | Adriano Figueroa Albarracin |


