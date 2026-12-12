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
| Estado | Borrador |
| Caso de uso | CU-001 Autenticarse cualquier usuario |
| Requerimientos | RF-002, RF-094 |
| Reglas de negocio | RN-049, RN-050, RN-051, RN-053 |
| Criterios del cliente | CA-019 |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

<!--
Qué necesita el banco y qué pasa si esto no existe.
Dos a cuatro frases. Alguien que no estuvo en clase debe entenderlo.
-->

<!--[Qué necesita el banco. Qué sale mal hoy, o qué saldría mal, si esta funcionalidad no existe.] -->
El objetivo de la funcionalidad es permitir que los usuarios ingresen a NEXUS GLOBAL DSC mediante usuario y contraseña. Para ello, la plataforma debe validar las credenciales y el estado de la cuenta, permitir o rechazar el acceso según el resultado y gestionar la sesión, incluyendo el cierre manual y automático por inactividad.

Si esta funcionalidad no existe habrían diferentes riesgos como exposición de datos sensibles, suplantación de identidad,
fraude y falta de trazabilidad.

## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **Cualquier usuario.** Ingresar a NEXUS GLOBAL DSC

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero **ingresar** a la plataforma mediante mi usuario y contraseña, para acceder de manera segura a las funcionalidades disponibles según mi perfil.
- **H2.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **cerrar** mi sesión cuando lo desee y que esta finalice automáticamente después de un período de inactividad, para **proteger** el acceso a mi cuenta.
- **H3.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero que la plataforma **rechace** el ingreso cuando mis credenciales sean incorrectas, para **proteger** mi cuenta frente a intentos de acceso no autorizados.
- **H4.** Como **usuario registrado de NEXUS GLOBAL DSC**, quiero que mi cuenta se **bloquee** temporalmente después de cinco intentos fallidos de autenticación, para **protegerla** frente a intentos de acceso no autorizados.
- **H5.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **cerrar** mi sesión cuando lo desee, para **proteger** el acceso a mi cuenta y a la información bancaria.
- **H6.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero poder **finalizar** todas mis sesiones activas desde un dispositivo, para **evitar** que otras personas puedan acceder a mi cuenta desde sesiones que hayan quedado abiertas. **(Por revisar)**
- **H7.** Como **usuario autenticado de NEXUS GLOBAL DSC**, quiero que mi sesión se **cierre** automáticamente después de un período de inactividad, para **evitar** que personas no autorizadas accedan a mi cuenta y a mi información bancaria.
- **H8.** Como **usuario no autenticado de NEXUS GLOBAL DSC**, quiero que la plataforma **impida** el acceso a las funcionalidades internas sin una autenticación válida, para **evitar** que personas no autorizadas puedan acceder a información bancaria o realizar operaciones sin identificarse.
- **H9.** Como usuario **registrado de NEXUS GLOBAL DSC**, quiero que la plataforma no permita **continuar** intentando iniciar sesión después de cinco intentos fallidos de autenticación, para **evitar** que mi cuenta quede expuesta a intentos de acceso no autorizados.

## 4. Criterios de aceptación

<!--
Dado: el estado inicial, con datos concretos (cuentas, montos, estados).
Cuando: una sola acción. Es el comando del tablero.
Entonces: el resultado que cualquiera puede comprobar. Son los eventos del tablero.
Y: agrega condiciones al Dado o resultados al Entonces. Las políticas del tablero suelen ir aquí.

Escribe el camino principal y al menos dos escenarios de falla.
Por cada regla de negocio, pregúntate: ¿qué pasa si no se cumple? Ahí hay un escenario.
Si dos personas lo leen y esperan lo mismo, está bien escrito.
-->

### Escenario 1 · [Camino principal]

- **Dado** que existe un usuario registrado, su cuenta está habilitada y conoce sus credenciales
- **Cuando** el usuario intenta ingresar con su usuario y contraseña correctos.
- **Entonces** la plataforma valida las credenciales y permite el acceso.


### Escenario 2 · [Falla: qué regla no se cumple]

- **Dado** que existe un usuario registrado y su cuenta está habilitada.
- **Cuando** intenta ingresar con un usuario o contraseña incorrectos.
- **Entonces** la plataforma debe rechazar el acceso.
- **Y** debe mostrar un mensaje genérico, sin indicar cuál de los dos datos es incorrecto.


### Escenario 3 · [Falla: qué regla no se cumple]

- **Dado** que un usuario tiene una cuenta cerrada
- **Cuando** El Usuario intenta ingresar con credenciales correctas
- **Entonces** la plataforma debe rechazar el acceso.


### Escenario 4 · Rechazo por credenciales incorrectas

- **Dado** que un usuario tiene una cuenta registrada y habilitada.
- **Cuando** intenta ingresar con credenciales incorrectas.
- **Entonces** la plataforma debe rechazar el acceso.
- **Y** debe mostrar un mensaje genérico de credenciales inválidas, sin indicar si el usuario o la contraseña son incorrectos.
- **Y** debe registrar el intento fallido para mantener la trazabilidad del evento, sin almacenar la contraseña.

### Escenario 5 · Bloqueo por cinco intentos fallidos

- **Dado** que un usuario ha realizado cuatro intentos fallidos de autenticación.
- **Cuando** realiza un quinto intento con credenciales incorrectas.
- **Entonces** la plataforma debe bloquear la cuenta durante 15 minutos.
- **Y** debe registrar el evento de bloqueo para mantener la trazabilidad.

### Escenario 6 · Intento de ingreso durante el bloqueo

- **Dado** que una cuenta se encuentra bloqueada por cinco intentos fallidos de autenticación.
- **Y** todavía no han transcurrido los 15 minutos establecidos.
- **Cuando** el usuario intenta ingresar, incluso con credenciales correctas.
- **Entonces** la plataforma debe rechazar el acceso mientras el bloqueo permanezca activo.
- **Y** debe mantener el tiempo de bloqueo original, sin reiniciar ni extender su duración.

### Escenario 7 · Finalización del bloqueo temporal

- **Dado** que una cuenta ha cumplido los 15 minutos de bloqueo temporal.
- **Cuando** el usuario intenta ingresar nuevamente con sus credenciales correctas.
- **Entonces** la plataforma debe validar las credenciales y permitir el acceso.

### Escenario 8 · Cierre manual de sesión

- **Dado** que un usuario tiene una sesión activa en NEXUS GLOBAL DSC.
- **Cuando** selecciona la opción de cerrar sesión.
- **Entonces** la plataforma debe finalizar inmediatamente la sesión.
- **Y** debe impedir el acceso a las funcionalidades protegidas hasta que el usuario vuelva a autenticarse.

### Escenario 9 · Expiración automática por inactividad

- **Dado** que un usuario tiene una sesión activa en NEXUS GLOBAL DSC.
- **Y** permanece sin actividad durante el período establecido.
- **Cuando** se cumple el tiempo máximo de inactividad.
- **Entonces** la plataforma debe finalizar automáticamente la sesión.
- **Y** debe impedir el acceso a las funcionalidades protegidas hasta que el usuario vuelva a autenticarse con sus credenciales.

### Escenario 10 · Intento de acceso después de la expiración de sesión
- **Dado** que un usuario tenía una sesión activa en NEXUS GLOBAL DSC.
- **Y** la sesión finalizó automáticamente por inactividad.
- **Cuando** el usuario presiona el botón «Atrás» del navegador o intenta regresar a una operación protegida.
- **Entonces** la plataforma debe impedir el acceso a dicha operación.
- **Y** debe solicitar al usuario autenticarse nuevamente con sus credenciales para ingresar.

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-049 | Registrar los eventos importantes indicando quién, qué, cuándo, desde dónde y con qué resultado, incluidos los intentos rechazados. |
| RN-050 | El registro de eventos solo puede crecer; no se permite modificar ni eliminar los registros y nunca se almacenan contraseñas. |
| RN-051 | Después de cinco intentos fallidos de autenticación, el usuario queda bloqueado durante 15 minutos. La sesión vence automáticamente después de un período de inactividad. |
| RN-053 | Los mensajes de error deben explicar qué ocurrió sin revelar información interna. (Propuesto) |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->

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

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 10/12/2026 | Creación del PRD y definición del problema, usuarios e historias de usuario. | Cristian Quesada Cossio y Adriano Figueroa Albarracin |
| 11/12/2026 | Elaboración de criterios de aceptación, reglas de negocio, delimitación del alcance y preguntas abiertas. | Adriano Figueroa Albarracin |



