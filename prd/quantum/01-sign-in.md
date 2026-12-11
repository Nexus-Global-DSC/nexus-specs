# PRD · Ingresar a la plataforma

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Qubit |
| Autores | Andres Felipe Posada Valencia, Edison Norvey Luis Sanchez |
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

- **Dado** que [estado inicial con datos concretos]
- **Y** [otra condición, si hace falta]
- **Cuando** [actor] [una sola acción]
- **Entonces** [resultado que se puede comprobar]
- **Y** [otro resultado, si hace falta]

### Escenario 2 · [Falla: qué regla no se cumple]

- **Dado** que [estado inicial con datos concretos]
- **Cuando** [actor] intenta [una sola acción]
- **Entonces** [la operación queda rechazada, o lo que corresponda]
- **Y** [lo que no debe cambiar]

### Escenario 3 · [Falla: qué regla no se cumple]

- **Dado** que [estado inicial con datos concretos]
- **Cuando** [actor] intenta [una sola acción]
- **Entonces** [resultado]

## 5. Reglas de negocio

<!--
Lo que no se puede romper. Usa los códigos RN del documento de requerimientos.
Cada regla debería tener al menos un escenario de falla en la sección 4.
-->

| Regla | Qué exige |
|---|---|
| RN-000 | [Lo que la regla exige, en una frase.] |
| RN-000 | [Lo que la regla exige, en una frase.] |

## 6. Fuera de alcance

<!--
Lo que este PRD no cubre, y por qué o dónde va.
Decir que no también es diseñar: evita que alguien lo construya por su cuenta.
-->

- [Lo que no entra. Dónde va: otro PRD, otra entrega o ninguna.]

## 7. Preguntas abiertas

<!--
Lo que nadie ha decidido. Son las dudas del tablero.
Lo que no se sabe se pregunta; no se inventa.
Indica quién lo decide: el banco, el Engineering Lead, otra célula.
-->

- [¿Pregunta?] Lo decide [quién].

## 8. Historial

<!--
Agrega una fila por cada cambio importante. La más reciente al final.
-->

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión, escrita en la sesión F0·2 | Andres Felipe Posada Valencia, Edison Norvey Luis Sanchez|
