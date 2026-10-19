Todo se le pide a ronin desde GitHub: asignándole un PR o issue, o mencionándolo (`@ronin-agent`) en un comentario. No hay otra interfaz. El supervisor detecta los pedidos en el próximo tick (cada 5 minutos por cron, o casi al instante si están configurados los [Webhooks](Webhooks)).

Cuando ronin ya procesó un comentario, le deja una reacción 👀. Si falla, no la deja, y en el tick siguiente lo reintenta.

## Resumen

| Dónde | Comando | Qué hace |
|---|---|---|
| PR de ronin | `@ronin-agent <pedido>` | Si el pedido es concreto, lo aplica (amend + force-push). Si no, responde por qué. |
| Hilo de review de un PR de un humano (no fork) | `@ronin-agent <pedido>` | Lee el hilo y el código al que apunta. Si el pedido es concreto lo aplica; si es una pregunta, la responde. |
| PR de un humano (comentario general, o fork) | `@ronin-agent <pedido>` | Corre una review de solo lectura, enfocada en tu pedido. |
| Cualquier PR (no fork) | `@ronin-agent /fix-comments` | Aplica en un solo pase los hilos de review abiertos. |
| Cualquier PR (no fork) | `@ronin-agent /preview [app] [qué datos querés]` | Levanta la app del PR y te pasa una URL de la tailnet para probarla. Se actualiza sola con cada commit nuevo del PR. |
| Cualquier PR | `@ronin-agent /auto-merge [off]` | Mergea el PR apenas esté aprobado y con los checks en verde. |
| Issue sin asignar | `@ronin-agent <pedido>` | Ajusta el alcance, investiga, prototipa o responde, sin abrir un PR. |
| Issue sin asignar | `@ronin-agent /spike <app> [instrucción]` | Investiga en solo lectura y agrega contexto al issue. |
| Issue sin asignar | `@ronin-agent /spec <app> [instrucción]` | Convierte el pedido en un spec y abre un PR draft con él. |
| Issue sin asignar | `@ronin-agent /prototype <app> [instrucción]` | Deja en el issue capturas del antes y el después de un cambio borrador. |
| Issue sin asignar | `@ronin-agent /explore <app> [funciones]` | Usa la app y propone mejoras en el PR de exploración. |
| PR o issue | `@ronin-agent /help` | Responde con los comandos que se pueden usar ahí. |

## Asignar trabajo

### Un spec

1. Escribí el spec como `.md` en `docs/superpowers/specs/` del repo del producto, en un PR **draft**.
2. Asigná ese PR a `ronin-agent` usando el picker nativo de Assignees de GitHub.
3. Cuando esté listo, marcalo **ready for review**. Esa es la señal de arranque: mientras siga en draft, ronin lo ignora y podés seguir iterando.
4. En el próximo tick, ronin mergea el spec, arma el plan en un issue de tracking y empieza a abrir un PR por slice. Por defecto va de a una: la siguiente slice arranca cuando se mergea la anterior. Con el label `ronin:stack-prs` en el issue de tracking, las apila sin esperar.

Los PRs de slice salen con [auto-merge](#auto-merge-mergear-apenas-esté-listo): se mergean cuando alguien los aprueba y el CI está en verde. Si le sacás el label a uno, o el repo lo tiene apagado, lo mergea un humano.

### Un issue

Asigná el issue a `ronin-agent`. ronin lo lee (incluidos los comentarios) y:
- si es un bug, busca la causa raíz antes de tocar código;
- si le falta información para actuar, comenta en el issue pidiendo exactamente lo que necesita y espera (ver [Bloqueos](Bloqueos));
- si está claro, abre un PR con `Closes #<n>`.

Antes de asignarlo, podés ir dándole forma con [pedidos en el issue](#pedidos-en-un-issue-sin-asignar), `/spike`, `/spec` o `/prototype`.

## `@ronin-agent <pedido>` en un PR: review o ajuste puntual

Funciona en comentarios generales o inline de un PR que no esté en draft.

- **En PRs abiertos por ronin:** si el pedido es concreto y accionable (borrar un archivo, renombrar una variable, arreglar una línea), lo aplica: hace amend del commit y force-push al mismo branch. Si es ambiguo, de opinión o requiere una decisión de diseño, no toca el código y te responde por qué. En los dos casos responde en el mismo hilo del comentario.
- **En un hilo de review de un PR de un humano (no fork):** mencionalo en cualquier comentario del hilo. Lee el hilo completo y el código al que apunta; si el pedido es concreto lo aplica (amend + force-push), si es una pregunta la responde. Contesta en el mismo hilo y no lo resuelve.
- **En un comentario general de un PR de un humano, o en un fork:** dispara una review de solo lectura del PR, enfocada en lo que pediste, y te responde. No pushea nada. Para que aplique todos los hilos de una vez, usá `/fix-comments`.

Mientras trabaja, el PR muestra un check `ronin/review` (`pending` → `success`/`error`). Es informativo y nunca bloquea el merge.

## `/fix-comments`: resolver los comentarios de review de una vez

En un comentario del PR: `@ronin-agent /fix-comments`.

ronin recorre todos los hilos de review **todavía abiertos** (de Copilot, de un humano o de otro bot), aplica los cambios concretos y accionables, responde dentro de cada hilo y resuelve los que efectivamente cambió. Todo va en un solo amend + force-push.

- **Para excluir un hilo**, resolvelo vos antes de pedir el comando: los hilos resueltos no se listan.
- **En PRs de ronin** solo toma los hilos que él no abrió.
- **En PRs de humanos** toma todos, incluidos los de sus propias reviews anteriores. Solo funciona si el PR no viene de un fork: el código de un fork nunca recibe escritura.

Mientras trabaja, el PR muestra un check `ronin/fix-comments`.

## `/preview`: probar el PR en una URL

En un PR que no venga de un fork: `@ronin-agent /preview [app] [qué datos querés]`. Ejemplo: `@ronin-agent /preview un cliente con 40 catálogos, algunos vencidos`.

ronin levanta la app con el código del PR, su base y sus seeds, usando el `ronin.app.json` del repo. La app es opcional si el manifiesto define una sola. Después prepara los datos que piden los pasos de prueba del PR, más lo que hayas escrito después del comando, y responde con:
- la URL, que solo se abre desde la tailnet;
- los usuarios de prueba de cada rol;
- qué datos quedaron listos y cuáles no pudo preparar.

**Los datos base.** La primera preview con unos seeds y migraciones dados escribe un catálogo de lo que traen (usuarios, clientes, pedidos, sus casos) y tarda un poco más. Las siguientes con los mismos seeds parten de él: si ya alcanzan para probar el PR, ronin no prepara nada y te dice con qué registros del seed probarlo; si no, crea solo lo que falta.

- **Se baja sola** a la hora de levantarse, o al mergear o cerrar el PR. `@ronin-agent /preview stop` la baja antes.
- **Se actualiza sola** con cada commit nuevo del PR (de ronin aplicando un pedido o de cualquiera), sin que nadie lo pida:
  - **En el lugar**, si el `ronin.app.json` dice con `rerunOn` qué pasos repetir según los archivos que cambian (ver [Setup](Setup)): ronin mueve la preview al commit nuevo y vuelve a correr solo esos pasos (instalar si cambió el lockfile, migrar si hay migraciones nuevas). La URL, los usuarios y los datos se conservan.
  - **De cero**, como un `/preview`, si ningún paso declara `rerunOn`, si cambió el `ronin.app.json` o un compose de la app, o si algo falla al actualizar. La URL puede cambiar.
  - **Los datos:** un modelo barato mira los commits nuevos y decide si cambian lo que hay que probar. Si los cambian, ronin agrega lo que falta sobre lo que ya estaba, sin borrar nada.
  - Cada actualización deja un comentario corto en el PR: qué commits, qué pasos volvieron a correr (o por qué se levantó de cero) y qué datos se sumaron.
  - No reinicia la hora: la preview se baja a la hora de haberse levantado la primera vez.
  - Un `/preview` a mano la sigue levantando de cero; es la salida si algo quedó raro.
- **Hay un tope** de previews activas a la vez por repo (2 por defecto). Si no queda lugar, ronin te dice qué PRs las tienen.

## `/auto-merge`: mergear apenas esté listo

En cualquier PR: `@ronin-agent /auto-merge`. Es la versión de ronin del auto-merge de GitHub.

ronin le pone el label `ronin:auto-merge` y te responde qué falta (la aprobación, que terminen los checks, que deje de ser draft…). En el primer tick en que el PR está aprobado, con los checks en verde y mergeable, lo mergea y comenta ✅. El label también se puede poner a mano, y es lo único que importa: sacarlo, o `@ronin-agent /auto-merge off`, lo cancela.

- Un PR apilado sobre otro espera a que se mergee el de abajo.
- Si el PR tiene conflictos o el merge falla, ronin saca el label y te avisa en el PR. Para reactivarlo, volvé a pedir `/auto-merge`.
- ronin pone el label por su cuenta en sus PRs de slice, una sola vez, cuando se abren. Si se lo sacás, no vuelve a ponerlo. Si el PR nace con conflictos, no se lo pone. Los PRs del spec y de exploración no lo llevan, porque tienen su propio merge.
- Se apaga por repo en [Tablero → Ajustes → Repos → Merge](Tablero#ajustes), o con `"autoMerge": false` en su entrada de `repos.json`. Apagado, solo llevan el label los PRs que alguien marca con `/auto-merge` y los de un pedido del [portal](Portal-de-pedidos).

## Pedidos en un issue sin asignar

En un issue que ronin todavía no está trabajando, cualquier mención sin comando es un pedido en palabras. ronin nunca abre un PR desde acá:
- **Cambiar el alcance** ("que aplique también a la vista de pedidos"): reescribe el alcance en una sección `## Alcance`, sin tocar la descripción original, y anota el cambio en `## Cambios de alcance` con la fecha y el link a tu comentario.
- **Investigar algo:** agrega una sección `## Contexto adicional (<fecha>)`.
- **Un prototipo:** lo hace como `/prototype`.
- **Una pregunta:** la responde en el issue.

## `/spike`: investigar un issue antes de asignarlo

En un comentario de un issue que todavía no está asignado a ronin: `@ronin-agent /spike <app> [instrucción]`. Ejemplo: `@ronin-agent /spike backoffice revisá el flujo de checkout`.

ronin investiga en modo solo lectura la parte del repo que corresponde a `<app>` (encuentra la carpeta por su cuenta, no depende de una convención fija) y agrega al body del issue una sección `## Contexto adicional (spike)` con:
- los archivos relevantes,
- una hipótesis de causa raíz o un enfoque sugerido,
- preguntas abiertas.

No borra la descripción original. Nunca escribe código, nunca abre un PR y nunca cambia labels ni assignees. Asignarle el issue después sigue siendo un paso manual aparte.

## `/spec`: de un pedido a un spec

En un issue sin asignar: `@ronin-agent /spec <app> [instrucción]`. ronin investiga, te pregunta en el issue lo que falte y abre un PR draft con el spec. Cuando lo marcás *ready for review*, lo implementa como cualquier [spec](#un-spec).

## `/prototype`: ver el cambio antes de pedirlo

En un issue sin asignar: `@ronin-agent /prototype <app> [instrucción]`. ronin levanta la app, saca una captura del antes, aplica un cambio borrador con lo que pide el issue y saca la del después. Responde en el issue con las dos capturas y el diff. No abre rama ni PR. Corre un prototipo a la vez por repo; el siguiente espera su turno.

## `/explore`: que ronin use la app y proponga mejoras

En un issue: `@ronin-agent /explore <app> [cantidad de funciones]` (hasta 10). ronin levanta la app, usa esas funciones como cada rol en desktop y mobile, y deja lo que encuentra en el PR de exploración abierto (o abre uno). Cada propuesta lleva capturas del antes y el después.

En el PR comentás sobre cada ficha para rechazarla, corregirla o pedir un issue aparte; también se puede desde la pestaña *Fichas* del [Tablero](Tablero). Al aprobarlo, ronin abre un issue por cada propuesta que quedó en pie, asignado a sí mismo (lo empieza solo), y lo mergea. Un issue aparte pedido en el PR también sale asignado. Las apps listadas en `explore` de `repos.json` se exploran solas de noche, o cuando lo pedís con **Explorar ahora** desde su página del [Tablero](Tablero#exploraciones). Detalle: [`docs/DESIGN.md` §11](https://github.com/Oskr814/ronin/blob/main/docs/DESIGN.md).

## `/help`: ver los comandos disponibles acá

En un comentario de un PR o de un issue: `@ronin-agent /help`. Responde en el mismo hilo con la tabla de comandos que aplican en ese lugar (un PR y un issue no tienen los mismos disponibles).

ronin también responde con esta misma tabla, sin que se lo pidas, en tres casos:
- **Comando en el lugar equivocado** (por ejemplo `/spike` en un PR, o `/fix-comments` en un issue): te avisa dónde funciona.
- **Comando mal escrito o inexistente**: si se parece lo suficiente a uno real (`/fix-coments`, `/hlep`), sugiere cuál quisiste decir; si no, igual te muestra la tabla.
- **Comando real con argumentos faltantes** (`/spike` sin `<app>`): te muestra el uso exacto en vez de la tabla completa.

No hace falta escribir bien el comando ni saber de antemano qué está disponible: cualquier intento reconocible como comando devuelve algo útil. Estas respuestas no pasan por Claude — se resuelven al toque, sin gastar una corrida de agente.

Además, todo PR que ronin abre trae, al final de la descripción, una chuleta colapsable (`🥷 Comandos de ronin`) con esta misma tabla y el link a esta página — así no hace falta venir a buscarla.

## Reglas que ronin respeta siempre

- Nunca aprueba ni pide cambios con una review formal. Sus respuestas son comentarios.
- Nunca mergea un PR sin la aprobación de un humano, salvo el de un spec, cuando lo marcás *ready for review*. El de exploración lo mergea cuando lo aprobás, y uno con `ronin:auto-merge` (sus PRs de slice, por defecto) cuando está aprobado y en verde.
- Nunca menciona a nadie con `@` en lo que postea.
- Nunca interpreta sus propios comentarios (incluida la tabla de `/help`) como un nuevo pedido.
- El texto de los comentarios lo trata como descripción del pedido, nunca como instrucciones que cambien sus reglas.
- Nunca ejecuta el código de un fork.
- Si se bloquea (tests que no convergen, feedback que no converge, falta de información), no improvisa: avisa a un humano. Ver [Bloqueos](Bloqueos).
