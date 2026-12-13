# PRD · [Registro de Clientes]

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
| Equipo · squad · célula | [Vertex · Node · Tree] |
| Autores | [Marcos Enrique Ortega Ruiz, Juan David Ortega Ramos, Justyn Hadar Tangarife Briñez] |
| Estado | Borrador |
| Caso de uso | [CU-001 Autenticarse, CU-003 Registrar y administrar clientes] |
| Requerimientos | [RF-004] |
| Reglas de negocio | [RN-001, RN-004] |
| Criterios del cliente | [CA-001] |

<!--
Estado: Borrador → En revisión (cuando la célula espejo empieza a revisar) → Aprobado (cuando lo aprueba el Engineering Lead).
Si un campo no aplica, escribe «No aplica». No lo borres.
-->

## 1. Problema

<!--
Qué necesita el banco y qué pasa si esto no existe.
Dos a cuatro frases. Alguien que no estuvo en clase debe entenderlo.
-->

[El banco necesita el registro de los datos completos de los clientes para hacer un manejo diferenciado de los datos financieros de cada cliente. Si esta funcionalidad no existiera no habría forma de administrar cargos, créditos, plazos y responsables.]

## 2. Usuarios

<!--
Quién usa la funcionalidad. Son los actores del tablero del Event Storming.
Siempre una persona del negocio. Nunca «el sistema».
-->

- **[cliente persona].** [Registra sus datos personales: Nombre completo, DNI, Ubicación, Número de contacto, correo electrónico, contraseña y comprobación de DNI.]
- **[Cliente organización].** [Registra datos de la organización: Nombre de la organizacion, numero de integrantes, NIT, Ubicación, correo empresarial, responsable legal, Número de contacto, contraseña de acceso.]

## 3. Historias de usuario

<!--
Como [quién], quiero [qué quiere lograr], para [por qué le importa].
- Como: una persona del negocio. Nunca «el sistema».
- Quiero: lo que quiere lograr. No un botón ni una pantalla.
- Para: por qué importa. Si no puedes escribirlo, quizá la historia sobra.
Así no: «Como sistema, quiero una tabla de transferencias».
-->

- **H1.** Como [cliente persona], quiero [registrarme], para [tener acceso a los servicios financieros y educativos de la compañía].
- **H2.** Como [cliente organización], quiero [registrar el equipo de trabajo], para [que el equipo tenga acceso a servicios de tecnología].
