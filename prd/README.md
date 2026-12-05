# PRD del banco

Un PRD (Product Requirements Document) dice **qué se construye, para quién y cómo sabremos que quedó bien**. Nunca dice pantallas, tablas, clases ni tecnologías.

En Nexus, un PRD:

1. **Lo escribe la célula.**
2. **Lo revisa otra célula**, su célula espejo del otro equipo.
3. **Lo aprueba el Engineering Lead.**

## Por dónde empezar

| Archivo | Para qué sirve |
|---|---|
| [`_plantilla.md`](_plantilla.md) | La plantilla. Todos los PRD tienen las mismas ocho secciones, en el mismo orden. |
| [`ejemplo-transferir-entre-cuentas.md`](ejemplo-transferir-entre-cuentas.md) | Un PRD completo de referencia, escrito en la sesión F0·2. |
| [`../guias/como-escribir-un-prd.md`](../guias/como-escribir-un-prd.md) | Cómo llenar cada sección y cómo pasar del tablero al documento. |

## Las ocho funcionalidades de la entrega E1

Cada funcionalidad la escriben dos células, una de cada equipo. Son **células espejo**: el 12 de diciembre cada una revisa el PRD de la otra.

| # | Funcionalidad | Requerimientos | Quantum | Vertex |
|---|---|---|---|---|
| 01 | Ingresar a la plataforma | RF-002 · RF-094 | Qubit | Graph |
| 02 | Registrar un cliente | RF-004 | Phase | Tree |
| 03 | Abrir una cuenta | RF-007 · RF-087 | Wave | Route |
| 04 | Bloquear, reactivar y cerrar una cuenta | RF-009 · RF-012 | Pulse | Mesh |
| 05 | Registrar un depósito | RF-013 · RF-016 · RF-018 | Photon | Vector |
| 06 | Registrar un retiro | RF-014 · RF-016 · RF-018 | Plasma | Plane |
| 07 | Consultar saldo y movimientos | RF-008 · RF-010 · RF-011 | Core | Matrix |
| 08 | Reversar una operación | RF-020 · RF-021 | Orbit | Prism |

## Dónde va el PRD de tu célula

Cada PRD vive en la carpeta de su equipo, con el número y el nombre de la funcionalidad:

| # | Quantum | Vertex |
|---|---|---|
| 01 | `prd/quantum/01-ingresar-a-la-plataforma.md` | `prd/vertex/01-ingresar-a-la-plataforma.md` |
| 02 | `prd/quantum/02-registrar-un-cliente.md` | `prd/vertex/02-registrar-un-cliente.md` |
| 03 | `prd/quantum/03-abrir-una-cuenta.md` | `prd/vertex/03-abrir-una-cuenta.md` |
| 04 | `prd/quantum/04-bloquear-reactivar-y-cerrar-una-cuenta.md` | `prd/vertex/04-bloquear-reactivar-y-cerrar-una-cuenta.md` |
| 05 | `prd/quantum/05-registrar-un-deposito.md` | `prd/vertex/05-registrar-un-deposito.md` |
| 06 | `prd/quantum/06-registrar-un-retiro.md` | `prd/vertex/06-registrar-un-retiro.md` |
| 07 | `prd/quantum/07-consultar-saldo-y-movimientos.md` | `prd/vertex/07-consultar-saldo-y-movimientos.md` |
| 08 | `prd/quantum/08-reversar-una-operacion.md` | `prd/vertex/08-reversar-una-operacion.md` |

La rama de la célula se llama `prd/<equipo>-<célula>`, en minúsculas. Por ejemplo: `prd/quantum-wave` o `prd/vertex-route`.

## Cómo se trabaja

El taller de la sesión F0·2 se hace en tres turnos, y en cada turno teclea una persona distinta:

| Turno | Secciones | Qué se hace en GitHub |
|---|---|---|
| 1 | Problema, usuarios e historias | Quien teclea crea el archivo y **abre el pull request** de la célula. |
| 2 | Criterios de aceptación: el camino principal y al menos dos escenarios de falla | Commit en la misma rama. |
| 3 | Reglas de negocio, fuera de alcance y preguntas abiertas | Commit en la misma rama. |

Recarga la página antes de empezar tu turno. Si la célula tiene cuatro personas, la cuarta revisa con la [lista de revisión](../guias/revision-de-un-prd.md) y hace el commit de los ajustes.

El paso a paso en GitHub está en [`../guias/tu-primer-pull-request.md`](../guias/tu-primer-pull-request.md).

## Fechas

| Fecha | Qué pasa |
|---|---|
| Antes del sábado 12 de diciembre | Cada célula termina su PRD: los tres turnos completos y la lista de revisión pasada. El pull request queda abierto. |
| Sábado 12 de diciembre · F0·3 | Cada célula revisa por pull request el PRD de su célula espejo. |
