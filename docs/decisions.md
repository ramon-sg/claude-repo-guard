# Decisiones

Por qué claude-repo-guard hace lo que hace. Una entrada por decisión: qué se decidió, por qué y qué se descartó. La más nueva va primero.

## En npm y en `.agents/runner.json`, sin crear el archivo en repos del modo viejo (#23)

**Qué:** desde la v0.8.0 el guard se publica en npm como `@ramon-sg/claude-repo-guard`, empaquetado con `@ramon-sg/runner` adentro, y anota su versión en `.agents/runner.json`. Con ese archivo, los atajos se escriben con `writeScripts` (que crea `package.json` si falta) y los mensajes muestran `bun x --bun …@<versión>` o `npx --yes …@<versión>`. Sin el archivo pero con el manifiesto de una instalación anterior, el repo queda en el modo de antes. Sin ninguno de los dos, es una instalación nueva y el guard crea `runner.json`.

**Por qué:** agent-kitchen decide el modo de un repo por la existencia de `runner.json` y migra todas las herramientas juntas. Si el guard lo creara en un repo del modo viejo, el repo quedaría a medio migrar: `runner.json` con el guard y las demás herramientas en `devDependencies`.

**Cómo se arma sin escribir antes de confirmar:** `writeRunnerConfig` y `writeScripts` escriben en disco. El guard las corre sobre una copia en un directorio temporal y usa el resultado como el "después" del diff; así `--dry-run` y la confirmación siguen igual.

**Descartado:**
- Crear `runner.json` siempre que falte, como dice el diseño general: rompe los repos del modo viejo que actualiza agent-kitchen.
- No crearlo nunca: un guard instalado solo no sabría con qué ejecutor mostrar sus comandos.
- Reimplementar la escritura de `package.json` en el guard: dos lógicas para el mismo archivo se desalinean.

## Los comandos internos de git que arman commits piden confirmación (#18)

**Qué:** en todo repo, `git commit-tree`, `git merge-tree`, `git update-ref`, `git hash-object`, `git read-tree` y `git push --no-verify` piden confirmación. Donde nadie contesta (`claude -p`, `--permission-prompts none`), se rechazan. `git commit`, `git merge` y `git push` normales no preguntan.

**Por qué:** Claude Code no deja que un comando escriba `.claude/`, `.agents/skills/` ni `.mcp.json` dentro del sandbox, para que un agente no reescriba sus propias instrucciones ni sus permisos. Pero esos comandos de git arman un commit escribiendo solo dentro de `.git`, sin tocar los archivos. Un agente podría commitear un cambio a una skill, subirlo y, después de un `git pull`, la próxima sesión cargaría esa skill. Es justo la auto-modificación que la protección quiere evitar.

**Lo que no cubre:** las reglas comparan cómo empieza el comando. Probado con sesiones reales de Claude Code y la regla `Bash(git commit-tree*)`:

| Comando | Resultado |
| --- | --- |
| `git commit-tree …` | Pide confirmación |
| `env git commit-tree …` | Pide confirmación |
| `cd . && git commit-tree …` | Pide confirmación |
| `git -c user.name=a commit-tree …` | Pasa |
| `git -C . commit-tree …` | Pasa |
| `bash -c 'git commit-tree …'` | Pasa |

Atrapan un uso directo, no a quien quiere esquivarlas. La protección de fondo está en GitHub: `CODEOWNERS` con revisión obligatoria para esas rutas, de modo que un cambio a skills o settings no entre a la rama principal sin que alguien lo apruebe.

**Descartado:**
- Bloquear la escritura en `.git/objects` o `.git/refs`: rompería todo commit.
- Bloquear el push de cambios a skills: muchas veces la persona los pidió, y en la nube no hay sandbox.
- Cambios por la API de GitHub: los cubre la revisión del PR.

## git no puede tocar las skills ni los settings dentro del sandbox (#15, #17)

**Qué:** no se abre nada. Un `git merge`, `git pull` o `git switch` que cambia `.agents/skills/`, `.claude/skills` o `.claude/settings.json` falla dentro del sandbox con `Operation not permitted`; esos merges se hacen desde la terminal. El documento generado lo avisa.

**Por qué:** Claude Code bloquea esas rutas a propósito. Abrirlas dejaría que cualquier comando las cambie, no solo git, y desarmaría esa protección. El costo es hacer algunos merges a mano.

**Descartado:** abrir esas rutas en `allowWrite`.

## La caché de npm queda abierta en todo repo (#14)

**Qué:** el sandbox deja escribir `~/.npm/_cacache` (descargas) y `~/.npm/_npx` (donde `npx` instala lo que corre). Se cierra con `"npmCache": false`.

**Por qué:** sin eso, `npx` de un paquete que no está en el repo falla con `EPERM`. Se abre en todo repo porque `npx` se usa aunque el repo use bun o pnpm. Solo `_cacache` no alcanza: `npx` también escribe en `_npx`.

**Riesgo aceptado:** la caché la comparten todos los repos. Un comando de Claude podría alterar un paquete guardado, y otro repo lo correría así fuera del sandbox. Es un riesgo del mismo tipo que el del socket de Docker: protege contra accidentes, no contra un agente manipulado. El documento generado lo avisa.

**Descartado:**
- Cerrada por defecto: cada repo tendría que abrirla, y `npx` fallaría sin explicación hasta entonces.
- Una caché dentro del worktree (`npm_config_cache`): no sale del repo, pero baja todo de nuevo en cada worktree y agrega carpetas y variables que mantener.

## La caché de bun queda abierta en repos con bun (#9)

**Qué:** en repos con bun, el sandbox deja escribir `~/.bun/install/cache`. Se cierra con `"bunCache": false`. En repos sin bun no se abre.

**Por qué:** sin eso, `bun install` falla con `EPERM`. bun crea su carpeta temporal dentro de la caché, así que basta con abrir esa ruta.

**Riesgo aceptado:** el mismo que con npm: la caché la comparten todos los repos con bun.

**Descartado:** una caché dentro del worktree, por lo mismo que con npm.

## `install` pasa a llamarse `apply` (v0.5.0)

**Qué:** un solo comando, `apply`, instala, actualiza y aplica cambios de configuración. `install` falla con un mensaje que lo dice.

**Por qué:** las tres cosas son lo mismo por dentro: dejar el repo como dicen la versión y la configuración. `install` sugería algo de una sola vez.

**Descartado:**
- Comandos separados (`install`, `update`): harían lo mismo, y cada uno fallaría en casos que el otro resuelve.
- Dejar `install` como alias: dos nombres para lo mismo.

## Claude no puede cambiar los archivos del guard (v0.9.0)

**Qué:** `deny` lleva siempre `Edit(...)` de `.claude/repo-guard.auto-mode.json`, `.config.json` y `.manifest.json`, y de `.agents/runner.json` (qué versión de la herramienta se corre), además de `protectedPaths`.

**Por qué:** en el sandbox, Claude Code protege `.claude/settings.json`, pero no estos. Desde Bash, un agente podía ampliar los dominios o el contexto del modo auto, y la próxima sesión o el próximo `apply` lo tomaba. Una regla `Edit` en `deny` rige también para los comandos del sandbox.

**Costo:** un `git merge` o `git pull` que cambie esos archivos falla dentro del sandbox, igual que con `.claude/settings.json`. Se hace desde la terminal.

**Riesgo aceptado:** `package.json` sigue editable, porque se cambia en el trabajo normal, y ahí están los atajos `claude:*`. El documento generado lo avisa y `doctor` compara esos atajos.

**Descartado:**
- Ponerlos en `protectedPaths` por defecto: un repo con su propia lista quedaría sin ellos.
- `Edit(/.claude/repo-guard.*)`: en Linux el sandbox solo acepta comodines al final de una carpeta.
