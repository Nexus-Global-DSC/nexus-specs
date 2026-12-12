# Git y pull requests

Todo se hace desde github.com, sin instalar nada.

## Cuatro palabras de Git

| Palabra | Qué es |
|---|---|
| **Repositorio** | La carpeta del proyecto, con toda su historia. El nuestro se llama `nexus-specs`. |
| **Rama** | Una copia de trabajo para cambiar cosas sin tocar `main`, la versión oficial. |
| **Commit** | Un cambio guardado, con un mensaje que dice qué hiciste. |
| **Pull request** | La propuesta de llevar tu rama a `main`. Ahí se conversa y se revisa. |

```text
main  ──●──●─────────────────────────●──●──
              \                     /
rama           ●──── ● ──── ● ─────
            commit commit commit   pull request
```

`main` está protegida: **nadie puede cambiarla directamente**. Todo cambio entra por un pull request que otra persona aprueba.

## Paso a paso: el PRD de tu célula

### Turno 1 · quien teclea abre el pull request

1. Entra a la carpeta de tu equipo: [`prd/quantum`](../prd/quantum) o [`prd/vertex`](../prd/vertex).
2. Pulsa **Add file → Create new file** y usa el nombre de archivo que aparece en la tabla de [`prd/README.md`](../prd/README.md). Por ejemplo: `03-open-an-account.md`.
3. Copia el contenido de [`prd/_template.md`](../prd/_template.md), pégalo y escribe las secciones 1, 2 y 3.
4. Pulsa **Commit changes**. En **Commit message** escribe `docs(prd): add problem, users and stories`. Elige **Create a new branch…** y nombra la rama `prd/<team>-<cell>`. Por ejemplo: `prd/quantum-wave`.
5. Pulsa **Propose changes** y luego **Create pull request**. El título del pull request es `docs(prd): <feature> · <cell>`, en inglés y en minúsculas. Por ejemplo: `docs(prd): open an account · wave`.

### Turnos 2 y 3 · commit en la misma rama

1. **Recarga la página** antes de empezar tu turno.
2. Abre el pull request de tu célula, ve a la pestaña **Files changed** y, en el archivo, pulsa **⋯ → Edit file**. También puedes cambiar a la rama de la célula en la página principal y abrir el archivo.
3. Escribe tus secciones.
4. Pulsa **Commit changes**, escribe el mensaje en inglés (mira la sección siguiente) y elige **Commit directly to the `prd/<team>-<cell>` branch**. Nunca crees otra rama ni otro pull request para el mismo PRD.

## Mensajes de commit

Los mensajes de commit y los títulos de pull request van **en inglés**, aunque el documento esté en español. Usamos el formato *conventional commits*:

```text
<tipo>(<área>): <qué hiciste>
```

- **Tipo:** `docs` para documentos. Más adelante, en el código, también usaremos `feat`, `fix`, `test` y `refactor`.
- **Área:** `prd` para un PRD, `adr` para un ADR, `guides` para las guías.
- **Qué hiciste:** en inglés, en imperativo, en minúsculas y sin punto final. Una sola línea.

| Cuándo | Mensaje |
|---|---|
| Turno 1 | `docs(prd): add problem, users and stories` |
| Turno 2 | `docs(prd): add acceptance criteria and failure scenarios` |
| Turno 3 | `docs(prd): add business rules, scope and open questions` |
| Ajuste tras la revisión | `docs(prd): fix scenario 2 after review` |
| ADR, turno 1 | `docs(adr): add context and options` |
| ADR, turno 2 | `docs(adr): add decision and title` |
| ADR, turno 3 | `docs(adr): add consequences and open questions` |

**Así no:** `cambios`, `update file`, `Agrega mis secciones.` No dicen qué cambió, o no siguen el formato.

## Markdown en un minuto

| Escribes | Se ve |
|---|---|
| `# Título` | Un título |
| `## Sección` | Una sección |
| `- elemento` | Un elemento de lista |
| `**negrita**` | **negrita** |
| `` `código` `` | `código` |

En GitHub, la pestaña **Preview** muestra el resultado antes de guardar.

## Si algo sale mal

| Qué pasó | Qué hacer |
|---|---|
| GitHub dice que no puedo hacer commit en `main`. | Está bien: `main` está protegida. Elige **Create a new branch…**. |
| Creé el archivo en la carpeta equivocada. | En la rama, abre el archivo, pulsa **Edit** y corrige la ruta en el nombre del archivo. GitHub lo mueve. |
| Mi célula abrió dos pull requests para el mismo PRD. | Dejen uno abierto y cierren el otro sin integrarlo. Copien antes lo que haga falta. |
| No veo el botón **Add file** ni puedo crear ramas. | Revisa que aceptaste la invitación a la organización `Nexus-Global-DSC`. Entra a Lab → Conexiones. |
