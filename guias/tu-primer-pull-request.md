# Tu primer pull request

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

## Paso a paso: tu presentación

1. Abre `nexus-specs` y entra a la carpeta [`participantes`](../participantes).
2. Pulsa **Add file → Create new file** y nombra el archivo `tu-usuario.md`, con tu usuario de GitHub.
3. Copia el contenido de [`participantes/_plantilla.md`](../participantes/_plantilla.md), pégalo y llénalo con tus datos.
4. Pulsa **Commit changes**:
   - **Commit message:** `Agrega mi presentación`.
   - Elige **Create a new branch for this commit and start a pull request**.
   - **Nombre de la rama:** `presentacion/tu-usuario`.
5. Pulsa **Propose changes** y luego **Create pull request**.

## Paso a paso: el PRD de tu célula

### Turno 1 · quien teclea abre el pull request

1. Entra a la carpeta de tu equipo: [`prd/quantum`](../prd/quantum) o [`prd/vertex`](../prd/vertex).
2. Pulsa **Add file → Create new file** y usa el nombre de archivo que aparece en la tabla de [`prd/README.md`](../prd/README.md). Por ejemplo: `03-abrir-una-cuenta.md`.
3. Copia el contenido de [`prd/_plantilla.md`](../prd/_plantilla.md), pégalo y escribe las secciones 1, 2 y 3.
4. Pulsa **Commit changes**, elige **Create a new branch…** y nombra la rama `prd/<equipo>-<célula>`. Por ejemplo: `prd/quantum-wave`.
5. Pulsa **Propose changes** y luego **Create pull request**. El título del pull request es `PRD · <Funcionalidad> · <Célula>`.

### Turnos 2 y 3 · commit en la misma rama

1. **Recarga la página** antes de empezar tu turno.
2. Abre el pull request de tu célula, ve a la pestaña **Files changed** y, en el archivo, pulsa **⋯ → Edit file**. También puedes cambiar a la rama de la célula en la página principal y abrir el archivo.
3. Escribe tus secciones.
4. Pulsa **Commit changes** y elige **Commit directly to the `prd/<equipo>-<célula>` branch**. Nunca crees otra rama ni otro pull request para el mismo PRD.

## Mensajes de commit

Un buen mensaje dice qué hiciste, en presente y en una línea:

- `Agrega problema, usuarios e historias`
- `Agrega criterios de aceptación y escenarios de falla`
- `Corrige escenario 2 según la revisión`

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
