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

## Quién revisa a quién

Cada célula revisa el PRD de su **célula espejo**, la del otro equipo con la misma funcionalidad. La tabla está en [`prd/README.md`](../prd/README.md).

Un PRD queda **Aprobado** cuando lo aprueba el Engineering Lead.

## Cómo comentar

- Comenta el texto, no a la persona: «Este escenario tiene dos Cuando», no «Te equivocaste».
- Sé concreto: señala la línea y propón una alternativa.
- Si algo está bien resuelto, dilo también.
