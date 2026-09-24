El diseño vive en el repo, no en esta wiki: el código lo referencia desde sus comentarios (por ejemplo, "ver docs/DESIGN.md §7.1"), así que se versiona junto al código que describe.

- [`docs/DESIGN.md`](https://github.com/Oskr814/ronin/blob/main/docs/DESIGN.md): arquitectura completa y decisiones tomadas (descubrimiento de specs, supervisor, identidad del agente, permisos, concurrencia entre runners).
- [`docs/superpowers/specs/`](https://github.com/Oskr814/ronin/tree/main/docs/superpowers/specs): un documento de diseño por feature, con el razonamiento detrás de cada una.
- [`docs/superpowers/plans/`](https://github.com/Oskr814/ronin/tree/main/docs/superpowers/plans): el plan de implementación de cada una de esas features.

## Mapa rápido de `src/`

| Archivo | Rol |
|---|---|
| `tick.ts` | Orquestador: un tick recorre specs, issues, PRs, reviews externas, spikes y releases. |
| `agent-task.ts` | Un prompt por tipo de tarea y la ejecución de `claude -p` en su worktree. |
| `claude-runner.ts` | Invocación headless de Claude Code y detección de cortes de cuota. |
| `github.ts` | Capa de acceso a GitHub vía `gh`. |
| `mentions.ts` | Detección de `@ronin-agent` y de los comandos en comentarios. |
| `external-review.ts` | Qué PRs de humanos necesitan review o `/fix-comments`. |
| `spike.ts` | Qué issues tienen un `/spike` pendiente. |
| `changelog.ts` | Qué releases faltan publicar en el repo de changelog. |
| `worktree.ts` | Un worktree aislado por tarea. |
| `stack.ts` / `checklist.ts` | PRs apilados y checklist de slices del issue de tracking. |
| `claim.ts` / `concurrency.ts` | Coordinación entre runners y paralelismo dentro de un tick. |
| `webhook-server.ts` | Servidor opcional que adelanta ticks ante eventos de GitHub. |
