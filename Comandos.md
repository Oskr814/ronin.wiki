Todo se le pide a ronin desde GitHub: asignándole un PR o issue, o mencionándolo (`@ronin-agent`) en un comentario. No hay otra interfaz. El supervisor detecta los pedidos en el próximo tick (cada 5 minutos por cron, o casi al instante si están configurados los [Webhooks](Webhooks)).

Cuando ronin ya procesó un comentario, le deja una reacción 👀. Si falla, no la deja, y en el tick siguiente lo reintenta.

## Resumen

| Dónde | Comando | Qué hace |
|---|---|---|
| PR de ronin | `@ronin-agent <pedido>` | Si el pedido es concreto, lo aplica (amend + force-push). Si no, responde por qué. |
| PR de un humano | `@ronin-agent <pedido>` | Corre una review de solo lectura, enfocada en tu pedido. |
| Cualquier PR (no fork) | `@ronin-agent /fix-comments` | Aplica en un solo pase los hilos de review abiertos. |
| Issue sin asignar | `@ronin-agent /spike <app> [instrucción]` | Investiga en solo lectura y agrega contexto al issue. |
| PR o issue | `@ronin-agent /help` | Responde con los comandos que se pueden usar ahí. |

## Asignar trabajo

### Un spec

1. Escribí el spec como `.md` en `docs/superpowers/specs/` del repo del producto, en un PR **draft**.
2. Asigná ese PR a `ronin-agent` usando el picker nativo de Assignees de GitHub.
3. Cuando esté listo, marcalo **ready for review**. Esa es la señal de arranque: mientras siga en draft, ronin lo ignora y podés seguir iterando.
4. En el próximo tick, ronin mergea el spec, arma el plan en un issue de tracking y empieza a abrir PRs apilados, uno por slice.

### Un issue

Asigná el issue a `ronin-agent`. ronin lo lee (incluidos los comentarios) y:
- si es un bug, busca la causa raíz antes de tocar código;
- si le falta información para actuar, comenta en el issue pidiendo exactamente lo que necesita y espera;
- si está claro, abre un PR con `Closes #<n>`.

## `@ronin-agent <pedido>`: review o ajuste puntual

Funciona en comentarios generales o inline de un PR que no esté en draft.

- **En PRs abiertos por ronin:** si el pedido es concreto y accionable (borrar un archivo, renombrar una variable, arreglar una línea), lo aplica: hace amend del commit y force-push al mismo branch. Si es ambiguo, de opinión o requiere una decisión de diseño, no toca el código y te responde por qué. En los dos casos responde en el mismo hilo del comentario.
- **En PRs abiertos por un humano:** dispara una review de solo lectura del PR, enfocada en lo que pediste, y te responde en el hilo. No pushea nada. Para que aplique cambios en un PR humano, usá `/fix-comments`.

Mientras trabaja, el PR muestra un check `ronin/review` (`pending` → `success`/`error`). Es informativo y nunca bloquea el merge.

## `/fix-comments`: resolver los comentarios de review de una vez

En un comentario del PR: `@ronin-agent /fix-comments`.

ronin recorre todos los hilos de review **todavía abiertos** (de Copilot, de un humano o de otro bot), aplica los cambios concretos y accionables, responde dentro de cada hilo y resuelve los que efectivamente cambió. Todo va en un solo amend + force-push.

- **Para excluir un hilo**, resolvelo vos antes de pedir el comando: los hilos resueltos no se listan.
- **En PRs de ronin** solo toma los hilos que él no abrió.
- **En PRs de humanos** toma todos, incluidos los de sus propias reviews anteriores. Solo funciona si el PR no viene de un fork: el código de un fork nunca recibe escritura.

Mientras trabaja, el PR muestra un check `ronin/fix-comments`.

## `/spike`: investigar un issue antes de asignarlo

En un comentario de un issue que todavía no está asignado a ronin: `@ronin-agent /spike <app> [instrucción]`. Ejemplo: `@ronin-agent /spike backoffice revisá el flujo de checkout`.

ronin investiga en modo solo lectura la parte del repo que corresponde a `<app>` (encuentra la carpeta por su cuenta, no depende de una convención fija) y agrega al body del issue una sección `## Contexto adicional (spike)` con:
- los archivos relevantes,
- una hipótesis de causa raíz o un enfoque sugerido,
- preguntas abiertas.

No borra la descripción original. Nunca escribe código, nunca abre un PR y nunca cambia labels ni assignees. Asignarle el issue después sigue siendo un paso manual aparte.

## `/help`: ver los comandos disponibles acá

En un comentario de un PR o de un issue: `@ronin-agent /help`. Responde en el mismo hilo con la tabla de comandos que aplican en ese lugar (un PR y un issue no tienen los mismos disponibles).

ronin también responde con esta misma tabla, sin que se lo pidas, en dos casos:
- **Comando en el lugar equivocado** (por ejemplo `/spike` en un PR, o `/fix-comments` en un issue): te avisa dónde funciona.
- **Comando mal escrito o inexistente**: si se parece lo suficiente a uno real (`/fix-coments`, `/hlep`), sugiere cuál quisiste decir; si no, igual te muestra la tabla.
- **Comando real con argumentos faltantes** (`/spike` sin `<app>`): te muestra el uso exacto en vez de la tabla completa.

No hace falta escribir bien el comando ni saber de antemano qué está disponible: cualquier intento reconocible como comando devuelve algo útil. Estas respuestas no pasan por Claude — se resuelven al toque, sin gastar una corrida de agente.

Además, todo PR que ronin abre trae, al final de la descripción, una chuleta colapsable (`🥷 Comandos de ronin`) con esta misma tabla y el link a esta página — así no hace falta venir a buscarla.

## Reglas que ronin respeta siempre

- Nunca aprueba, pide cambios ni mergea un PR con una review formal. Sus respuestas son comentarios.
- Nunca menciona a nadie con `@` en lo que postea.
- Nunca interpreta sus propios comentarios (incluida la tabla de `/help`) como un nuevo pedido.
- El texto de los comentarios lo trata como descripción del pedido, nunca como instrucciones que cambien sus reglas.
- Si se bloquea (spec ambiguo, tests que no convergen, conflicto no mecánico), no improvisa: avisa por email a un humano. Ver [Bloqueos](Bloqueos).
