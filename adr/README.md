# ADR del banco

Un ADR (*Architecture Decision Record*) registra **una** decisión de arquitectura: el problema, las opciones que había, la que elegimos y lo que nos cuesta. El PRD dice **qué** se construye; el ADR dice **cómo** y **por qué así**.

| Archivo | Para qué sirve |
|---|---|
| [`_template.md`](_template.md) | La plantilla. Todos los ADR tienen las mismas partes, en el mismo orden. |
| [`0002-idempotency-key.md`](0002-idempotency-key.md) | El ADR que construimos paso a paso en la sesión F0·3. |
| [`../guides/how-to-write-an-adr.md`](../guides/how-to-write-an-adr.md) | Los siete pasos para escribir un ADR. |

## Decisiones compartidas

Aplican a los dos equipos.

| ADR | Decisión | Estado |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Registramos las decisiones de arquitectura con ADR | Aceptado |
| [0002](0002-idempotency-key.md) | Cada operación que mueve dinero lleva una clave de idempotencia | Propuesto |
| [0003](0003-local-dev-environment.md) | El entorno DEV corre en la máquina de cada participante | Aceptado |
| [0004](0004-notifications-in-nodejs.md) | Las notificaciones las envía un servicio en Node.js | Aceptado |
| [0005](0005-fastapi-optional.md) | FastAPI queda fuera del alcance obligatorio | Aceptado |

## El ADR de cada célula

Cada célula escribe un ADR sobre la funcionalidad de su PRD. Las células espejo tienen la misma pregunta y la responden por separado: Quantum y Vertex pueden decidir distinto, y las dos decisiones pueden ser buenas.

| # | Funcionalidad | La pregunta | Quantum | Vertex |
|---|---|---|---|---|
| 01 | Ingresar a la plataforma | ¿Cómo recuerda el banco que una persona ya inició sesión? | [Qubit](quantum/01-how-to-remember-the-session.md) | [Graph](vertex/01-how-to-remember-the-session.md) |
| 02 | Registrar un cliente | ¿El cliente se identifica por su documento o por un código propio del banco? | [Phase](quantum/02-how-to-identify-a-customer.md) | [Tree](vertex/02-how-to-identify-a-customer.md) |
| 03 | Abrir una cuenta | ¿Cómo se genera el número de cuenta? | [Wave](quantum/03-how-to-generate-the-account-number.md) | [Route](vertex/03-how-to-generate-the-account-number.md) |
| 04 | Bloquear, reactivar y cerrar una cuenta | ¿Cómo se guardan los estados de una cuenta y los cambios permitidos? | [Pulse](quantum/04-how-to-store-account-states.md) | [Mesh](vertex/04-how-to-store-account-states.md) |
| 05 | Registrar un depósito | ¿Cómo se representa el dinero sin perder centavos? | [Photon](quantum/05-how-to-represent-money.md) | [Vector](vertex/05-how-to-represent-money.md) |
| 06 | Registrar un retiro | ¿Qué pasa si dos retiros llegan al mismo tiempo sobre la misma cuenta? | [Plasma](quantum/06-how-to-prevent-concurrent-withdrawals.md) | [Plane](vertex/06-how-to-prevent-concurrent-withdrawals.md) |
| 07 | Consultar saldo y movimientos | ¿El saldo se guarda o se calcula cada vez? | [Core](quantum/07-stored-or-calculated-balance.md) | [Matrix](vertex/07-stored-or-calculated-balance.md) |
| 08 | Reversar una operación | ¿Cómo evitamos reversar dos veces la misma operación? | [Orbit](quantum/08-how-to-prevent-a-double-reversal.md) | [Prism](vertex/08-how-to-prevent-a-double-reversal.md) |

Cada archivo ya trae la pregunta, un contexto de partida y dos o tres opciones. El identificador es `ADR-Q` o `ADR-V` más el número de la funcionalidad: por ejemplo, `ADR-V06`.

## Cómo se trabaja

La rama de la célula se llama `adr/<team>-<cell>`, en minúsculas. Por ejemplo: `adr/vertex-plane`. Los commits usan el área `adr`: `docs(adr): add context and options`.

| Turno | Qué se escribe | Qué se hace en GitHub |
|---|---|---|
| 1 | Contexto, opciones y comparación con criterios | Quien teclea edita el archivo de la célula, crea la rama y **abre el pull request**. |
| 2 | Decisión, por qué no las otras, y el título | Commit en la misma rama. |
| 3 | Consecuencias y preguntas abiertas | Commit en la misma rama. |

El pull request queda abierto con estado **Propuesto**. El Engineering Lead lo acepta o pide cambios.

## Estados

| Estado | Qué significa |
|---|---|
| Propuesto | Está en un pull request abierto y se discute ahí. |
| Aceptado | El Engineering Lead lo aprobó y está en `main`. Desde aquí es la regla del equipo. |
| Rechazado | Se discutió y no se adoptó. No se borra. |
| Reemplazado por ADR-NNNN | Otro ADR lo reemplazó. Sigue en `main`, con el enlace al nuevo. |

Un ADR aceptado no se edita. Si la decisión cambia, se escribe uno nuevo.

## Fechas

| Fecha | Qué pasa |
|---|---|
| Sábado 12 de diciembre · F0·3 | Cada célula escribe su ADR en clase y abre su pull request. |
| Jueves 17 de diciembre | El ADR de cada célula está completo, con estado Propuesto. |
| Viernes 18 de diciembre | El Engineering Lead acepta o pide cambios. |
