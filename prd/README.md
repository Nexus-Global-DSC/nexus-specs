# PRD del banco

Un PRD (Product Requirements Document) dice **qué se construye, para quién y cómo sabremos que quedó bien**. Nunca dice pantallas, tablas, clases ni tecnologías.

En Nexus, un PRD:

1. **Lo escribe la célula.**
2. **Lo revisa otra célula**, su célula espejo del otro equipo.
3. **Lo aprueba el Engineering Lead.**

## Por dónde empezar

| Archivo | Para qué sirve |
|---|---|
| [`_template.md`](_template.md) | La plantilla. Todos los PRD tienen las mismas ocho secciones, en el mismo orden. |
| [`example-transfer-between-accounts.md`](example-transfer-between-accounts.md) | Un PRD completo de referencia, escrito en la sesión F0·2. |
| [`../guides/how-to-write-a-prd.md`](../guides/how-to-write-a-prd.md) | Cómo llenar cada sección y cómo pasar del tablero al documento. |

## Las ocho funcionalidades de la entrega E1

Cada funcionalidad la escriben dos células, una de cada equipo. Son **células espejo**: cada una revisa el PRD de la otra, en la semana del 14 de diciembre.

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
| 01 | `prd/quantum/01-sign-in.md` | `prd/vertex/01-sign-in.md` |
| 02 | `prd/quantum/02-register-a-customer.md` | `prd/vertex/02-register-a-customer.md` |
| 03 | `prd/quantum/03-open-an-account.md` | `prd/vertex/03-open-an-account.md` |
| 04 | `prd/quantum/04-block-reactivate-and-close-an-account.md` | `prd/vertex/04-block-reactivate-and-close-an-account.md` |
| 05 | `prd/quantum/05-record-a-deposit.md` | `prd/vertex/05-record-a-deposit.md` |
| 06 | `prd/quantum/06-record-a-withdrawal.md` | `prd/vertex/06-record-a-withdrawal.md` |
| 07 | `prd/quantum/07-view-balance-and-transactions.md` | `prd/vertex/07-view-balance-and-transactions.md` |
| 08 | `prd/quantum/08-reverse-a-transaction.md` | `prd/vertex/08-reverse-a-transaction.md` |

La rama de la célula se llama `prd/<team>-<cell>`, en minúsculas. Por ejemplo: `prd/quantum-wave` o `prd/vertex-route`.

## Cómo se trabaja

El taller de la sesión F0·2 se hace en tres turnos, y en cada turno teclea una persona distinta:

| Turno | Secciones | Qué se hace en GitHub |
|---|---|---|
| 1 | Problema, usuarios e historias | Quien teclea crea el archivo y **abre el pull request** de la célula. |
| 2 | Criterios de aceptación: el camino principal y al menos dos escenarios de falla | Commit en la misma rama. |
| 3 | Reglas de negocio, fuera de alcance y preguntas abiertas | Commit en la misma rama. |

Recarga la página antes de empezar tu turno. Si la célula tiene cuatro personas, la cuarta revisa con la [lista de revisión](../guides/prd-review.md) y hace el commit de los ajustes.

El paso a paso en GitHub está en [`../guides/git-and-pull-requests.md`](../guides/git-and-pull-requests.md).

## Fechas

| Fecha | Qué pasa |
|---|---|
| Lunes 14 de diciembre | Cada PRD está completo en su pull request: los tres turnos y la lista de revisión pasada. Si tu célula no ha abierto su pull request, ábrelo hoy. |
| Martes 15 de diciembre | Cada célula envió la revisión del PRD de su célula espejo. Se hace en el espacio de cada célula, fuera de clase. |
| Miércoles 16 de diciembre | Los autores respondieron cada comentario y corrigieron el PRD con commits en la misma rama. |
| Viernes 18 de diciembre | El Engineering Lead aprueba los PRD. |

Cómo revisar: [`../guides/prd-review.md`](../guides/prd-review.md).
