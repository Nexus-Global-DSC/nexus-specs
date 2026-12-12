# Cómo escribir un ADR

Un ADR registra **una** decisión. Es corto: una o dos páginas. Sirve para que dentro de seis meses alguien entienda por qué el banco está construido así sin tener que preguntarle a quien lo decidió.

El ejemplo completo, construido paso a paso en la sesión F0·3, está en [`../adr/0002-idempotency-key.md`](../adr/0002-idempotency-key.md).

## ¿Esto merece un ADR?

Sí, si cumple las tres:

1. **Hay opciones reales.** Al menos dos caminos razonables.
2. **Cuesta deshacerla.** Cambiarla después obliga a rehacer trabajo.
3. **Afecta a otros.** Otra célula o el sprint siguiente tienen que respetarla.

Cómo se representa el dinero merece un ADR. El nombre de una variable no.

## Los siete pasos

| Paso | Qué haces | En el ejemplo |
|---|---|---|
| 1. Parte de una pregunta | Una pregunta abierta de un PRD, o una que surge al leerlo. | «¿Qué hace que dos solicitudes sean la misma?», del PRD de Registrar un retiro. |
| 2. Escribe el contexto | El problema y lo que lo limita, con un caso con datos. Sin decidir nada. | AH-000123 tiene USD 200; el retiro de USD 80 se aplica, la respuesta se pierde y la app lo reenvía. Dos retiros iguales pueden ser reales. |
| 3. Lista las opciones | Al menos dos, descritas con justicia, sin adjetivos. | Bloquear el botón, comparar datos, clave de idempotencia. |
| 4. Compáralas con criterios | Los mismos criterios para todas, tomados del contexto. | ¿Cubre el doble clic? ¿Cubre el reintento de la red? ¿Respeta dos retiros reales iguales? ¿Qué cuesta? |
| 5. Decide y di por qué | Qué eliges, por qué, y por qué no las otras. | La clave, porque es la única que protege al banco y no solo a la pantalla. |
| 6. Escribe lo que cuesta | Consecuencias buenas y malas, y lo que queda abierto. | Hay que guardar las claves. ¿Cuánto tiempo? Lo decide el Engineering Lead. |
| 7. Ponle título al final | La decisión en una frase. | «Cada operación que mueve dinero lleva una clave de idempotencia». |

El título va al final a propósito: escribirlo primero es la forma más común de decidir antes de pensar.

## Lo que más se equivoca

| Parte | Así no |
|---|---|
| Título | «Idempotencia»: es el tema, no la decisión. |
| Contexto | Contar la solución en el contexto. |
| Opciones | Una opción buena y dos de relleno, escritas para perder. |
| Comparación | Criterios que no aparecen en el contexto. |
| Decisión | «Usaremos buenas prácticas.» No dice qué se eligió ni contra qué. |
| Consecuencias | Solo cosas positivas. Si no cuesta nada, quizá no era una decisión. |
| Preguntas abiertas | Inventar lo que no se sabe. |

## Antes de pedir revisión

- [ ] El título dice la decisión, no el tema.
- [ ] El contexto se entiende sin haber estado en la célula y tiene un caso con datos.
- [ ] Hay al menos dos opciones y cada una tiene algo a favor y algo en contra.
- [ ] La comparación usa criterios que salen del contexto.
- [ ] La decisión dice por qué no se eligieron las otras.
- [ ] Las consecuencias incluyen al menos un costo.
- [ ] El estado es **Propuesto**.

El paso a paso en GitHub es el mismo del PRD: [`git-and-pull-requests.md`](git-and-pull-requests.md). La rama es `adr/<team>-<cell>` y los commits usan el área `adr`.
