# Revisión de un PRD

Léanlo como quien lo va a construir. Esta lista la usa la célula **antes de pedir revisión** y la usa la célula espejo **cuando revisa**.

## Lista de revisión

| | Pregunta | Sección |
|---|---|---|
| ☐ | ¿El problema se entiende sin haber estado en clase? | Problema |
| ☐ | ¿Cada escenario tiene datos concretos y un solo **Cuando**? | Criterios |
| ☐ | ¿Hay al menos dos escenarios de falla? | Criterios |
| ☐ | ¿Se coló alguna pantalla o alguna tecnología? | Todo el PRD |
| ☐ | ¿Lo que no se sabe quedó como pregunta abierta? | Preguntas |

## Cómo se revisa en GitHub

1. Abre el pull request del PRD que vas a revisar y entra a la pestaña **Files changed**.
2. Para comentar una línea, pasa el cursor sobre ella y pulsa **+**. Di qué falta o qué no se entiende, y propón cómo quedaría.
3. Al terminar, pulsa **Review changes** y elige:
   - **Comment** si solo dejas preguntas.
   - **Request changes** si algo de la lista no se cumple.
   - **Approve** si la lista se cumple completa.
4. La célula autora responde cada comentario, hace los ajustes con un commit en su rama y marca la conversación como **Resolved**.

`main` exige **una aprobación** y **todas las conversaciones resueltas** antes de integrar un pull request.

## Cada comentario lleva su etiqueta

Empieza cada comentario con una de estas etiquetas, para que los autores sepan qué atender primero.

| Etiqueta | Cuándo | Ejemplo |
|---|---|---|
| **[bloqueante]** | Hay que corregirlo antes de aprobar. | [bloqueante] El escenario 2 no dice el saldo inicial. Sin ese dato no se puede comprobar el Entonces. |
| **[sugerencia]** | Mejora el texto; los autores deciden. | [sugerencia] Propongo partir el escenario 4 en dos: tiene dos Cuando. |
| **[pregunta]** | No entendiste algo. | [pregunta] ¿Un administrador también puede hacer esto, o solo el cliente? |
| **[bien hecho]** | Algo que conviene que los demás copien. | [bien hecho] Cada falla dice que el saldo no cambia. Así se puede comprobar. |

## Lo que más se repite en los PRD de la entrega E1

Revisa esto primero:

- **Pantallas y tecnología.** «Un botón para reintentar» o «hace clic en aprobar» dicen cómo se ve. El PRD dice lo que pasa en el banco: «el retiro queda rechazado y AH-000123 sigue con USD 50».
- **Datos genéricos.** «Un monto válido» o «una cuenta» no se pueden comprobar. Escribe el número de cuenta, el saldo y el monto.
- **El sistema como usuario.** Los usuarios son personas: el cliente, el cajero, el administrador.
- **Decisiones inventadas.** Lo que nadie ha decidido va a preguntas abiertas, no a las reglas.

El PRD de Registrar un retiro de Vertex es un buen modelo: cada escenario tiene datos concretos y un solo Cuando, y cada regla tiene su escenario de falla.

## Quién revisa a quién

Cada célula revisa el PRD de su **célula espejo**, la del otro equipo con la misma funcionalidad. La tabla está en [`prd/README.md`](../prd/README.md).

La revisión se hace **fuera de clase**, en el espacio de cada célula. Cada integrante deja al menos dos comentarios desde su propia cuenta.

Un PRD queda **Aprobado** cuando lo aprueba el Engineering Lead.

## Fechas

| Fecha | Qué pasa |
|---|---|
| Lunes 14 de diciembre | Cada PRD está completo en su pull request. Si el de tu espejo todavía no está, revísalo el martes. |
| Martes 15 de diciembre | Cada célula envió su revisión. |
| Miércoles 16 de diciembre | Los autores respondieron y corrigieron. Empiecen por los **[bloqueante]**. |

Si tu célula espejo no entregó su PRD, avísale al tutor.

## Cómo comentar

- Comenta el texto, no a la persona: «Este escenario tiene dos Cuando», no «Te equivocaste».
- Sé concreto: señala la línea y propón una alternativa.
- Si algo está bien resuelto, dilo también.
