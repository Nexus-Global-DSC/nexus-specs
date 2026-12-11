# PRD · Registrar un cliente

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Quantum · Spin · Phase |
| Autores | Jhon Freder Estupiñán Rodríguez, Abrahan Jussep Badel Palmett, Kevin Javier Leon Alvarado |
| Estado | Borrador |
| Caso de uso | [CU-000 Registrar un cliente · confirmar código] |
| Requerimientos | RF-004 |
| Reglas de negocio | [RN-000 · confirmar códigos del documento de requerimientos] |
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

| Regla | Qué exige |
|---|---|
| [RN-000] | Un cliente se identifica de forma única por su tipo y número de documento; no se permiten duplicados. |
| [RN-000] | Todos los datos obligatorios definidos por el banco deben estar completos y ser válidos antes de confirmar el registro. |
| [RN-000] | Una solicitud rechazada no crea registros parciales y deja constancia del motivo de rechazo. |
| [RN-000] | Si la misma solicitud de registro llega más de una vez, se aplica una sola vez y devuelve el resultado original. |

## 6. Fuera de alcance

- Apertura de una cuenta bancaria para el cliente registrado (corresponde al PRD `03-open-an-account.md`, `RF-007`).
- Ingreso o autenticación del cliente en la plataforma (corresponde al PRD `01-sign-in.md`, `RF-002`).
- Bloqueo, reactivación o cierre de cuentas (corresponde al PRD `04-block-reactivate-and-close-an-account.md`, `RF-009`, `RF-012`).
- Actualización posterior de datos o verificación con entidades externas (por confirmar si entra en otra entrega).

## 7. Preguntas abiertas

- ¿Cuáles son exactamente los datos obligatorios, formatos válidos y tipos de documento aceptados para `RF-004`? Lo confirma el documento de requerimientos / el banco.
- ¿Existe una edad mínima o restricción legal específica para registrar a un cliente? Lo decide el banco.
- ¿Todo cliente recién registrado queda activo de inmediato o puede quedar en estado pendiente de verificación? Lo decide el Engineering Lead con el banco.
- ¿Cuáles son los códigos exactos de `CU`, `RN` y `CA` asignados a `RF-004`? Los completa la célula con base en el documento de requerimientos.

## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-09 | Primera versión (borrador base), escrita en la sesión F0·2 | Jhon Freder Estupiñán Rodríguez|
| 2026-12-10 | Implementación de los 4 escenarios de los criterios de aceptación: registro exitoso, documento ya registrado, datos obligatorios incompletos y solicitud repetida | Kevin Javier Leon Alvarado |
