# PRD · Registrar un cliente

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Phase |
| Autores | Jhon Freder Estupiñán Rodríguez, Abrahan Jussep Badel Palmett, Kevin Javier Leon Alvarado |
| Estado | Borrador |
| Caso de uso | [CU-000 Registrar un cliente · confirmar código] |
| Requerimientos | RF-004 |
| Reglas de negocio | Códigos RN pendientes de confirmar en el documento de requerimientos |
| Criterios del cliente | [CA-000 · confirmar códigos] |

## 1. Problema

El banco necesita registrar la información básica de una persona antes de que pueda abrir cuentas o realizar operaciones financieras. Si no existe un registro único y validado de clientes, se pueden crear perfiles duplicados para una misma persona o habilitar productos sin verificar su identidad y datos mínimos. El banco requiere que cada cliente quede identificado de forma única, validado según las reglas vigentes y disponible para los demás procesos del banco.

## 2. Usuarios

- **Solicitante (futuro cliente).** Proporciona sus datos de identificación para vincularse al banco.
- **Asesor comercial.** Registra y valida los datos de un nuevo cliente cuando atiende una solicitud de vinculación.

## 3. Historias de usuario

- **H1.** Como solicitante, quiero registrarme como cliente del banco con mis datos de identificación, para quedar habilitado y acceder a los productos del banco sin trámites repetitivos.
- **H2.** Como asesor comercial, quiero registrar a un nuevo cliente verificando que no exista previamente, para mantener un registro único y confiable en el banco.

## 4. Criterios de aceptación

### Escenario 1 · Registro exitoso de un cliente

- **Dado** que no existe un cliente con el documento de tipo `DOC-A` y número `ID-000101`
- **Y** que la solicitud para `Persona Ejemplo Uno` cumple las condiciones de vinculación y contiene todos los datos obligatorios válidos
- **Cuando** el asesor comercial presenta la solicitud de registro
- **Entonces** el banco confirma el registro e informa el identificador único asignado al cliente
- **Y** el documento `DOC-A` / `ID-000101` queda asociado a un único registro de cliente con ese identificador

### Escenario 2 · Falla: documento ya registrado

- **Dado** que el documento `DOC-A` / `ID-000202` ya está asociado al cliente `CLI-000202`
- **Y** que hay una solicitud nueva para ese documento que cumple las demás condiciones de registro
- **Cuando** el asesor comercial presenta la nueva solicitud
- **Entonces** el banco rechaza la solicitud por documento duplicado
- **Y** el documento sigue asociado únicamente a `CLI-000202` y los datos de ese cliente permanecen intactos

### Escenario 3 · Falla: datos obligatorios incompletos

- **Dado** que no existe un cliente con el documento `DOC-A` / `ID-000303`
- **Y** que la solicitud cumple las demás condiciones de registro, pero el nombre completo está vacío
- **Cuando** el asesor comercial presenta la solicitud de registro
- **Entonces** el banco rechaza la solicitud e indica que falta el nombre completo
- **Y** el documento `DOC-A` / `ID-000303` sigue sin estar asociado a un registro de cliente

### Escenario 4 · Falla: solicitud repetida

- **Dado** que la solicitud `SOL-000404` para el documento `DOC-A` / `ID-000404` ya fue confirmada y creó al cliente `CLI-000404`
- **Cuando** el banco recibe un reintento de esa misma solicitud con los mismos datos
- **Entonces** el banco devuelve la confirmación original con el identificador `CLI-000404`
- **Y** el documento sigue asociado a un único registro de cliente con ese identificador

## 5. Reglas de negocio

| Código | Regla |
|---|---|
| Pendiente de confirmar | **Identidad única.** La combinación de tipo y número de documento identifica como máximo a un cliente. Si ya está registrada, se rechaza la nueva solicitud y se conserva intacto el cliente existente (escenario 2). |
| Pendiente de confirmar | **Datos completos y válidos.** El registro se confirma solo si contiene todos los datos obligatorios y válidos definidos por el banco. Si falta alguno, se rechaza la solicitud y se indica qué dato falta (escenario 3). |
| Pendiente de confirmar | **Sin registros parciales.** Una solicitud rechazada no crea un cliente ni modifica los datos de un cliente existente. |
| Pendiente de confirmar | **Reintento seguro.** Recibir de nuevo una solicitud ya confirmada no crea otro cliente y devuelve el resultado original, incluido el identificador asignado (escenario 4). |

## 6. Fuera de alcance

- Abrir una cuenta para el cliente registrado. Va en el PRD `03-open-an-account.md` (RF-007, RF-087).
- Ingresar a la plataforma. Va en el PRD `01-sign-in.md` (RF-002, RF-094).
- Bloquear, reactivar o cerrar una cuenta. Va en el PRD `04-block-reactivate-and-close-an-account.md` (RF-009, RF-012).
- Modificar los datos de un cliente que ya está registrado. Ninguna funcionalidad de la entrega E1 lo cubre.
- Comprobar la identidad del solicitante contra una entidad externa al banco. No forma parte de RF-004; si el banco lo exige, corresponde a otra entrega.
- Avisar al solicitante que su registro quedó confirmado. No forma parte de RF-004 ni de la entrega E1.

## 7. Preguntas abiertas

- ¿Cuáles son los datos obligatorios, los formatos válidos y los tipos de documento que acepta RF-004? Lo decide el banco, en el documento de requerimientos.
- ¿Qué condiciones de vinculación exige el banco además del documento único y de los datos obligatorios, por ejemplo una edad mínima? Lo decide el banco.
- ¿Una misma persona con dos documentos distintos puede quedar registrada como dos clientes? Lo decide el banco.
- El escenario 1 deja al cliente en estado activo. ¿Ese es el estado que exige el banco al registrar, o el cliente puede quedar pendiente de verificación? Lo decide el banco con el Engineering Lead.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-09 | Primera versión (borrador base), escrita en la sesión F0·2 | Jhon Freder Estupiñán Rodríguez, Abrahan Jussep Badel Palmett, Kevin Javier Leon Alvarado |
| 2026-12-10 | Implementación de los 4 escenarios de los criterios de aceptación: registro exitoso, documento ya registrado, datos obligatorios incompletos y solicitud repetida | Kevin Javier Leon Alvarado |
| 2026-12-10 | Se agregaron las reglas de negocio, el fuera de alcance y las preguntas abiertas | Abraham Badel Palmett |
