# PRD · Abrir una cuenta

| Campo | Valor |
|---|---|
| Equipo · squad · célula | Vertex · Node · Route |
| Autores | Francisco Pérez, Erika Bernal, Andrés Felipe Vargas Jaramillo |
| Estado | Borrador |
| Caso de uso | CU-004 Abrir una cuenta |
| Requerimientos | RF-007, RF-087 |
| Reglas de negocio | RN-004, RN-005, RN-006, RN-007, RN-008 |
| Criterios del cliente | CA-001, CA-020 |

## 1. Problema

El banco Nexus Global DSC necesita crear cuentas asociadas a sus clientes en la moneda de su país origen para registrar transacciones o movimientos. Actualmente el admnistrador financiero debe consultar varias plataformas para saber qué pagó quién y cuándo. De no contar con esta funcionalidad, esencial para un banco, sencillamente es imposible obtener en tiempo real el saldo actual de una obligación, y resulta muy complejo habilitar funcionalidades como notificaciones y conciliación automatizada.

Abrir una cuenta es una de las primeras funcionalidades a entregar, originada como parte de los requerimientos funcionales.

## 2. Usuarios

- **Administrador financiero.** Registrar obligaciones y pagos asociados a clientes; supervisar todo el dinero y sus movimientos.

## 3. Historias de usuario

- **H1.** Como administrador financiero, quiero crear una cuenta de un cliente, para registrar sus pagos y obligaciones y determinar su saldo.

## 4. Criterios de aceptación

### Escenario 1 · Apertura de cuenta

- **Dado** un cliente activo
- **Y** una moneda habilitada
- **Cuando** el administrador financiero abre la cuenta
- **Entonces** queda creada con su número 
- **Y** saldo cero.

### Escenario 2 · Cierre con saldo

- **Dado** una cuenta con USD 10
- **Cuando** el administrador financiero intenta cerrar
- **Entonces** se rechaza la operación
- **Y** muestra un mensaje de aviso.

### Escenario 3 · Apertura de cuenta cliente no activo

- **Dado** un cliente no activo
- **Y** una moneda habilitada
- **Cuando** el administrador financiero intenta abrir la cuenta
- **Entonces** la operación se rechaza 
- **Y** muestra un mensaje de aviso.

### Escenario 4 · Apertura de cuenta moneda no habilitada.

- **Dado** un cliente activo
- **Y** una moneda no habilitada
- **Cuando** el administrador financiero intenta abrir la cuenta
- **Entonces** la operación se rechaza 
- **Y** muestra un mensaje de aviso.

## 5. Reglas de negocio

| Regla | Qué exige |
|---|---|
| RN-004 | Una cuenta tiene un único titular y una sola moneda, que no cambia. |
| RN-005 | Sólo una cuenta activa opera. Una bloqueada se puede consultar; una cerrada no vuelve a abrirse.|
| RN-006 | Una cuenta se cierra solo con saldo cero y sin operaciones pendientes |
| RN-007 | El número de cuenta es único y nunca se reutiliza. |
| RN-008 | Una cuenta nace con saldo cero; su saldo solo cambia por movimientos. |

## 6. Fuera de alcance

Este PRD no cubre las siguientes opciones:
- Bloquear, reactivar y cerrar una cuenta; cubierto en el PRD 04
- Registrar un depósito; cubierto en el PRD 05
- Registrar un retiro; cubierto en el PRD 06
- Consultar saldo y movimientos; cubierto en el PRD 07
- Reversar una operación; cubierto en el PRD 08

Por otro lado, en esta etapa no están cubiertas las siguientes funcionalidades:
- Manejar fondos reales, gestionar tarjetas, créditos ni inversiones; es una característica que requiere licencia bancaria y permisos de operación para cada país integrado. A incluir en futuras versiones al cubrir las dependencias indicadas.

## 7. Preguntas abiertas

- ¿Qué tipos de cuenta serán soportados? Lo decide la dirección de Nexus Global DSC.
- ¿Monedas adicionales en futuras versiones? Lo decide el administrador financiero.
- ¿Se permitirá que un cliente activo solicite la apertura de una nueva cuenta directamente desde el sistema? Lo decide la dirección de Nexus Global DSC.
- ¿Se permitirá que un prospecto que aún no es cliente solicite la apertura de una cuenta y qué requisitos deberá cumplir para convertirse en cliente? Lo decide la dirección de Nexus Global DSC.
  
## 8. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-11 | Primera versión, agregando problema, usuarios e historias | Francisco Pérez |
| 2026-12-11 | Agregando criterios de aceptación, escenarios fallidos | Erika Bernal |
| 2026-12-11 | Agregando reglas de negocio | Erika Bernal |
| 2026-12-11 | Agregando alcance y preguntas abiertas | Francisco Pérez |
| 2026-12-14 | Agregando preguntas abiertas sobre la solicitud de apertura de cuentas para clientes activos y prospectos, propuestas por Francisco Pérez | Andrés Felipe Vargas Jaramillo |
