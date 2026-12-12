# PRD · Consultar saldo y movimientos

| Campo | Valor |
|---|---|
| Equipo · Squad · Célula | Quantum · Orbital · Core |
| Autores | Turno 1 · Quantum Core - David Alejandro Diaz Cruz - Wilmer Hinestroza palacios - Jose Ignacio Ocampo Medina - Rafael Hernandez Valle|
| Estado | Borrador |
| Caso de uso | CU-005 · Consultar cuentas, saldos y movimientos |
| Requerimientos | RF-008, RF-010, RF-011 |
| Reglas de negocio | RN-001, RN-002, RN-003, RN-004, RN-005, RN-006. |
| Criterios del cliente | CA-001 · Pendiente · Turno 2 |

---

## 1. Problema

NEXUS GLOBAL DSC necesita ofrecer a los usuarios autorizados una forma centralizada de consultar la información de las cuentas financieras y conocer los saldos y movimientos asociados a cada una.

Actualmente, la gestión de información financiera puede presentar dificultades cuando los datos se encuentran distribuidos entre diferentes registros y plataformas. Esta situación puede dificultar la identificación de operaciones, la verificación de saldos y el seguimiento de las transacciones realizadas.

Por esta razón, la plataforma debe permitir consultar la información de las cuentas, conocer su saldo de acuerdo con las operaciones financieras registradas y confirmadas, y visualizar el historial de movimientos de manera organizada.

La consulta debe proporcionar información suficiente para identificar cada operación, incluyendo su tipo, fecha, importe, moneda, estado y referencia. Además, debe garantizar que cada usuario acceda únicamente a la información que tiene autorización para consultar.

## 2. Usuarios

- **Usuario autorizado:** Consulta la información de las cuentas a las que tiene acceso, incluyendo su titular, moneda, estado y saldo registrado.

- **Administrador financiero:** Consulta la información de las cuentas financieras para realizar seguimiento de los saldos y verificar los movimientos asociados a las operaciones registradas.

## 3. Historias de usuario

- **H1.** Como usuario autorizado, quiero consultar la información de una cuenta financiera, para conocer su titular, moneda, estado y saldo registrado.

- **H2.** Como usuario autorizado, quiero consultar el saldo de una cuenta considerando las operaciones financieras registradas y confirmadas, para conocer el valor disponible reflejado por el sistema.

- **H3.** Como usuario autorizado, quiero consultar el historial de movimientos de una cuenta, para identificar las operaciones realizadas y verificar su tipo, fecha, importe, moneda, estado y referencia.

- **H4.** Como administrador financiero, quiero consultar las cuentas y sus movimientos asociados, para realizar seguimiento de las operaciones financieras y atender solicitudes relacionadas con la información de las cuentas.

---

## 4. Criterios del cliente 

### Escenario 1 · Consulta exitosa de saldo y movimientos (H1–H4)

- **Dado** que un cliente consulta una cuenta de su titularidad, o que un administrador financiero tiene permiso para consultar esa cuenta, y que la cuenta tiene movimientos registrados,
- **Cuando** el usuario abre el detalle de la cuenta y consulta su historial,
- **Entonces** el sistema muestra el titular, el tipo de cuenta, la moneda, el estado y el saldo.
- **Y** el saldo coincide con la suma de los importes de los movimientos confirmados de esa cuenta, aplicando el signo de cada operación y excluyendo los movimientos sin confirmar.
- **Y** el historial muestra los movimientos de esa cuenta con su tipo, fecha, importe, moneda, estado y referencia.

### Escenario 2 · Falla por falta de permisos

- **Dado** que un cliente intenta acceder a una cuenta de otro titular, o que un administrador financiero carece de permiso para consultar la cuenta,
- **Cuando** solicita el detalle, el saldo o el historial de esa cuenta, incluso mediante un enlace directo,
- **Entonces** el sistema rechaza la consulta e informa que el acceso no está permitido, sin mostrar datos de la cuenta, su saldo ni sus movimientos.

### Escenario 3 · Falla al recuperar el historial

- **Dado** que el usuario tiene permiso para consultar una cuenta y ocurre un error al recuperar sus movimientos,
- **Cuando** solicita el historial,
- **Entonces** el sistema informa que no pudo cargar los movimientos y permite reintentar la consulta.
- **Y** el error se distingue del estado de una cuenta cuyo historial está vacío.

### Escenario 4 · Consulta de una cuenta sin movimientos

- **Dado** que el usuario tiene permiso para consultar una cuenta que no tiene movimientos registrados,
- **Cuando** consulta su saldo e historial,
- **Entonces** el sistema muestra un saldo de cero en la moneda de la cuenta e indica que todavía no hay movimientos registrados.
  
## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-001 | Cada cliente podrá consultar únicamente las cuentas asociadas a su titularidad. El sistema deberá impedir el acceso a cuentas pertenecientes a otros clientes. |
| RN-002 | La información mostrada deberá incluir titular, tipo de cuenta, moneda, estado y saldo correspondiente. |
| RN-003 | El saldo deberá calcularse mediante la suma de los movimientos confirmados asociados a la cuenta. |
| RN-004 | El saldo no podrá modificarse manualmente. Cualquier variación deberá estar respaldada por movimientos financieros registrados y confirmados. |
| RN-005 | El sistema deberá validar los permisos del usuario antes de permitir la consulta de cuentas y movimientos. |
| RN-006 | Los movimientos deberán conservar su información y trazabilidad dentro del historial de la cuenta. |

## 6. Fuera de alcance

La funcionalidad "Consultar cuentas, saldos y movimientos" no contempla lo siguiente:
- Realizar transferencias, depósitos, retiros ni pagos desde las cuentas consultadas. Estas operaciones corresponden a los módulos de Depósitos, retiros y transferencias (RF-013 a RF-015, CU-006 a CU-008) y Obligaciones y pagos (RF-028 a RF-030, CU-010).
- Editar, eliminar, cancelar o revertir movimientos financieros. La reversión de operaciones corresponde al caso de uso CU-016 (RF-020 y RF-021).
- Crear, modificar, activar, bloquear ni cerrar cuentas financieras. Estas operaciones corresponden al módulo de Cuentas (RF-007, RF-009 y RF-086).
- Modificar la titularidad de las cuentas ni asociar cuentas a nuevos clientes.
- Generar ni descargar extractos bancarios oficiales.

## 7. Preguntas abiertas

- ¿Qué roles, además del cliente, tendrán permiso para consultar los saldos y movimientos de las cuentas, y qué alcance tendrá su acceso? Lo decide el banco.

- ¿El historial de movimientos permitirá aplicar filtros por fecha, tipo de operación, moneda o estado? Lo decide el banco, con apoyo del Engineering Lead para evaluar su implementación.

- ¿Las fechas y horas de los movimientos deberán mostrarse según la zona horaria local de cada usuario? Lo decide el banco.

- ¿Cómo deberán visualizarse los movimientos reversados en el historial? ¿Se mostrarán tanto la operación original como su reverso? Lo decide el banco, con apoyo del Engineering Lead para definir su implementación.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-10 | Primera versión: problema, usuarios e historias de usuario (Turno 1). | Quantum · Core Wilmer Hinestroza palacios|
| 2026-12-11 | Se añadieron: Reglas de negocio, Fuera de alcance, y Preguntas abiertas (Turno 3). | Quantum · Core Jose Ignacio Ocampo Medina|
| 2026-12-12 | Se añadieron los criterios de aceptación y los escenarios de falla (Turno 2). | David Alejandro Diaz Cruz |
