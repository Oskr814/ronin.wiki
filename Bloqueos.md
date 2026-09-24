"Bloqueado" significa que **ronin no puede seguir sin una decisión humana**. No es lo mismo que "esperando": un PR esperando review o un CI corriendo son parte normal del ciclo y no generan aviso.

## Cuándo se bloquea y avisa por email

- **Spec ambiguo:** no puede armar el plan de slices sin inventar requisitos.
- **E2E que no converge:** los tests siguen fallando después de 2 intentos de fix sobre la misma causa.
- **Conflicto de merge no mecánico:** un rebase choca en lógica, no solo en líneas desplazadas.
- **Review que contradice el spec sin justificación clara:** no se desvía del spec por su cuenta.
- **Loop guard:** 3 intentos de dejar mergeable el PR de una misma slice sin lograrlo.

## Cuándo NO se bloquea

- PR esperando review o approval humano.
- CI corriendo o en cola.
- Comentarios de review accionables (los resuelve y sigue).
- Cuota de Claude agotada: espera y se reanuda solo.

## Qué ves cuando se bloquea

- El issue de tracking recibe la label `ronin:blocked` y una sección "Bloqueo" con el motivo, siempre las dos cosas juntas.
- Un email con el link al issue y al PR afectado, el motivo en una oración y el fragmento de log relevante.

Criterio completo y fuente de verdad: [`docs/BLOCKING.md`](https://github.com/Oskr814/ronin/blob/main/docs/BLOCKING.md), versionado en el repo porque el código lo implementa y lo referencia.
