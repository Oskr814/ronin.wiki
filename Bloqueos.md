"Bloqueado" significa que **ronin no puede seguir sin una decisión humana**. No es lo mismo que "esperando": un PR esperando review o un CI corriendo son parte normal del ciclo y no generan aviso.

## Cuándo se bloquea y avisa por email

- **E2E que no converge:** los checks de una slice siguen fallando después de 2 intentos de fix.
- **Review que no converge:** el PR sigue con cambios pedidos después de 3 intentos de fix. Un pedido que contradice el spec no bloquea: si trae una razón concreta lo aplica, y si no, responde por qué no.
- **CI que nunca termina:** los checks del PR siguen pendientes durante 60 ticks (unas 5 h).
- **Stack sin retarget:** el PR del fondo del stack sigue apuntando a una rama que no es la raíz.
- **Errores repetidos:** procesar el issue falla varias veces seguidas con un error inesperado.
- **Plan vacío o slices huérfanas:** el plan no dejó ninguna slice, o quedan slices sin mergear pero ningún PR abierto.
- **Falta información:** a un issue asignado le falta contexto para actuar sin adivinar. ronin deja las preguntas en el issue y, si está habilitado, abre una conversación de Remote Control para contestarlas más rápido.

## Cuándo NO se bloquea

- PR esperando review o approval humano.
- CI corriendo o en cola.
- Comentarios de review accionables (los resuelve y sigue).
- PR aprobado y en verde esperando que un humano lo mergee.
- Cuota de Claude agotada: espera y se reanuda solo.

## Qué ves cuando se bloquea

- El issue de tracking recibe la label `ronin:blocked`.
- Un email con el link al issue y al PR afectado, el motivo en una oración y, cuando lo hay, el detalle relevante (por ejemplo, cuántos intentos lleva contra qué límite).

Para retomar, resolvé lo que falta y volvé a pasar el issue a `ronin:in-progress`.

Criterio completo y fuente de verdad: [`docs/BLOCKING.md`](https://github.com/Oskr814/ronin/blob/main/docs/BLOCKING.md), versionado en el repo porque el código lo implementa y lo referencia.
