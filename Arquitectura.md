El diseño vive en el repo, no en esta wiki: el código lo referencia desde sus comentarios (por ejemplo, "ver docs/DESIGN.md §7.1"), así que se versiona junto al código que describe.

- [`docs/DESIGN.md`](https://github.com/Oskr814/ronin/blob/main/docs/DESIGN.md): arquitectura completa y decisiones tomadas (descubrimiento de specs, supervisor, identidad del agente, permisos, concurrencia entre runners, exploración, previews, auto-merge).
- [`docs/BLOCKING.md`](https://github.com/Oskr814/ronin/blob/main/docs/BLOCKING.md): cuándo ronin se bloquea y avisa.
- [`docs/superpowers/specs/`](https://github.com/Oskr814/ronin/tree/main/docs/superpowers/specs) y [`plans/`](https://github.com/Oskr814/ronin/tree/main/docs/superpowers/plans): el diseño y el plan de implementación de los features más viejos. Los nuevos se documentan directo en `DESIGN.md`.

## Mapa rápido de `src/`

| Archivo | Rol |
|---|---|
| `tick.ts` | Orquestador: un tick recorre specs, issues, PRs, reviews externas, spikes y releases. |
| `agent-task.ts` | Un prompt por tipo de tarea y la ejecución de `claude -p` en su worktree. |
| `claude-runner.ts` | Invocación headless de Claude Code y detección de cortes de cuota. |
| `github.ts` | Capa de acceso a GitHub vía `gh`. |
| `mentions.ts` | Detección de `@ronin-agent` y de los comandos en comentarios. |
| `external-review.ts` | Qué PRs de humanos necesitan review o `/fix-comments`. |
| `spike.ts` / `issue-request.ts` | `/spike`, `/spec` y los pedidos en palabras en issues sin asignar. |
| `prototype.ts` | `/prototype`: antes y después de un cambio borrador. |
| `exploration-*.ts` | La exploración: inventario, plan, corrida, PR de exploración y programación nocturna. |
| `app-manifest.ts` / `app-runtime.ts` / `app-browser.ts` | Leer `ronin.app.json`, levantar la app en su worktree y entrar con cada rol. |
| `preview.ts` | `/preview`: la app del PR publicada en la tailnet. |
| `auto-merge.ts` | `/auto-merge` y el label `ronin:auto-merge`. |
| `help.ts` | `/help`, comandos mal escritos y la chuleta de los PRs. |
| `changelog.ts` | Qué releases faltan publicar en el repo de changelog. |
| `worktree.ts` | Un worktree aislado por tarea. |
| `stack.ts` / `checklist.ts` | PRs apilados y checklist de slices del issue de tracking. |
| `claim.ts` / `concurrency.ts` | Coordinación entre runners y paralelismo dentro de un tick. |
| `server/` | El servidor de ronin: los webhooks de GitHub (un handler por evento), el login y la API del tablero, con Ajustes (el equipo y sus permisos, los repos). |
| `web/` | La aplicación web del tablero. |
| `settings.ts` / `notifications.ts` | Los valores de Ajustes por encima de `.env`, y a quién del equipo va cada correo. |
| `run-record.ts` / `claude-usage.ts` | El registro de cada corrida de agente y el uso de cada cuenta de Claude, que lee el tablero. |
