# Cómo escribir un PRD

Un PRD dice **qué hace la funcionalidad, para quién y cómo sabremos que quedó bien**. Nunca dice pantallas, tablas, clases ni tecnologías: eso se decide después, en los ADR y en el código.

| Documento | Responde | Parte de | Cuándo |
|---|---|---|---|
| **PRD** | Qué hace la funcionalidad, para quién y cómo sabremos que quedó bien. | El tablero del Event Storming. | F0·2, 5 de diciembre |
| **ADR** | Cómo lo vamos a resolver y por qué elegimos ese camino. | Un PRD revisado. | F0·3, 12 de diciembre |
| **Código** | Si lo construido cumple cada criterio del PRD. | El PRD y los ADR. | Desde el sprint 1, 9 de enero |

## Del tablero al documento

Lo que mapeamos en el Event Storming ya es medio PRD:

| En el tablero | En el PRD |
|---|---|
| **Actor** | Usuarios, y el «Como…» de la historia. |
| **Comando** | El «quiero…» de la historia y el **Cuando** de cada escenario. |
| **Eventos** | El **Entonces** de cada escenario. |
| **Reglas** | Reglas de negocio, y un escenario de falla por cada una. |
| **Políticas** | Un «Y…» al final del escenario, o fuera de alcance si llega después. |
| **Dudas** | Preguntas abiertas. |

Si nadie responde las dudas por escrito, cada quien programa su propia respuesta. Ese escrito es el PRD.

## Las ocho secciones

Todos los PRD del banco tienen las mismas secciones, en el mismo orden. La plantilla está en [`prd/_plantilla.md`](../prd/_plantilla.md) y el ejemplo completo en [`prd/ejemplo-transferir-entre-cuentas.md`](../prd/ejemplo-transferir-entre-cuentas.md).

| # | Sección | Qué responde |
|---|---|---|
| 1 | Problema | Qué necesita el banco y qué pasa si esto no existe. |
| 2 | Usuarios | Quién usa la funcionalidad. |
| 3 | Historias de usuario | Como, quiero, para. |
| 4 | Criterios de aceptación | Dado, Cuando, Entonces. |
| 5 | Reglas de negocio | Lo que no se puede romper. |
| 6 | Fuera de alcance | Lo que este PRD no cubre. |
| 7 | Preguntas abiertas | Lo que nadie ha decidido. |
| 8 | Historial | Qué cambió, cuándo y quién. |

## Historias de usuario: quién, qué y para qué

> **Como** cliente, **quiero** transferir dinero de una de mis cuentas a otra cuenta del banco, **para** mover mi saldo sin depender de un trámite manual.

- **Como:** una persona del negocio. Nunca «el sistema».
- **Quiero:** lo que quiere lograr. No un botón ni una pantalla.
- **Para:** por qué importa. Si no puedes escribirlo, quizá la historia sobra.

**Así no:** «Como sistema, quiero una tabla de transferencias». No hay una persona, no hay un para qué y ya decidió la solución.

## Criterios de aceptación: Dado, Cuando, Entonces

- **Dado:** el estado inicial, con datos concretos.
- **Cuando:** una sola acción.
- **Entonces:** el resultado que cualquiera puede comprobar.

```markdown
### Escenario 1 · Transferencia confirmada

- **Dado** que la cuenta AH-000123 está activa y tiene un saldo de USD 500
- **Y** la cuenta AH-000456 está activa y tiene un saldo de USD 100
- **Cuando** el cliente transfiere USD 200 de AH-000123 a AH-000456
- **Entonces** AH-000123 queda con USD 300
- **Y** AH-000456 queda con USD 300
```

### Lo que falla también se escribe

Por cada regla de negocio, una pregunta: **¿qué pasa si no se cumple?** Ahí hay un escenario.

| Escenario | Regla | Qué pasa |
|---|---|---|
| Saldo insuficiente | RN-017 · sin sobregiros | Se rechaza y ningún saldo cambia. |
| Cuenta de destino bloqueada | RN-005 · cuenta activa | Se rechaza y ningún saldo cambia. |
| Solicitud repetida | RN-013 · una sola vez | No se descuenta dos veces. |
| Falla a mitad de camino | RN-018 · todo o nada | Ninguna cuenta cambia. |

Cada PRD tiene el camino principal y **al menos dos escenarios de falla**.

### Un buen criterio se puede comprobar

| Así no | Así sí |
|---|---|
| «La transferencia debe ser rápida y segura.» | Datos concretos: cuentas, montos y estados. |
| «El sistema valida los datos.» | Un solo **Cuando** por escenario. |
| «Se guarda en la tabla de movimientos.» | Un **Entonces** que cualquiera puede observar. |
| | Ninguna pantalla ni tecnología. |

Los de la izquierda no dicen con qué dato, qué resultado ni cómo se comprueba, y el último ya decidió la solución. **Si dos personas lo leen y esperan lo mismo, está bien escrito.**

## Fuera de alcance y preguntas abiertas

- **Fuera de alcance.** Decir que no también es diseñar: evita que alguien lo construya por su cuenta. Indica dónde va lo que no entra: otro PRD, otra entrega o ninguna.
- **Preguntas abiertas.** Lo que no se sabe se pregunta; no se inventa. Indica quién lo decide: el banco, el Engineering Lead u otra célula.

## Antes de pedir revisión

Pasa la [lista de revisión](revision-de-un-prd.md).
