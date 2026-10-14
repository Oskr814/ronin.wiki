
Por defecto, todo se descubre por polling cada 5 minutos vía el cron del [Setup](Setup). Si preferís reaccionar casi al instante a una asignación, un PR nuevo/actualizado/cerrado, una review, un comentario/comando (`@ronin-agent`, `/fix-comments`…), el label `ronin:auto-merge` o el CI terminando en un PR, podés levantar `webhook-server.ts`: un proceso separado que escucha esos webhooks de GitHub y dispara un tick anticipado (usando el mismo `flock` sobre `.tick.lock` que el cron, así nunca hay dos ticks corriendo a la vez) en vez de esperar al próximo slot del cron. La lógica de qué hacer sigue siendo exactamente la misma — los webhooks solo adelantan cuándo corre.

Requiere que la máquina donde corre `ronin` sea alcanzable desde GitHub. Si no tiene IP pública, exponé `webhook-server` a través de lo que ya tengas (ej. un contenedor con `cloudflared` + nginx-proxy-manager: agregá un proxy host apuntando a `127.0.0.1:$WEBHOOK_PORT` y dejá que el túnel/certificado lo resuelva) — eso es infraestructura fuera de este repo, `ronin` solo necesita el puerto local.

1. Generar un secreto: `openssl rand -hex 32` → completar `WEBHOOK_SECRET` en `.env` (y opcionalmente `WEBHOOK_PORT`/`WEBHOOK_DEBOUNCE_MS`, ver `.env.example`).
2. `pnpm build` (igual que para el cron, `webhook-server` corre el `dist/` compilado).
3. `pnpm webhook:setup` — instala `webhook-server` como servicio systemd `--user` (`ronin-webhook`), con reinicio automático. `pnpm webhook:remove` para sacarlo. Logs: `journalctl --user -u ronin-webhook -f`.
4. Exponer ese puerto públicamente vía tu reverse proxy/túnel (ver arriba) bajo una URL HTTPS, ej. `https://ronin-webhooks.tudominio.com/webhook`.
5. `pnpm init-webhooks https://ronin-webhooks.tudominio.com/webhook` — registra (o actualiza, es idempotente) el webhook en cada repo de `repos.json`, con los eventos `issues`, `pull_request`, `issue_comment`, `pull_request_review_comment`, `pull_request_review`, `check_suite` y `release`. Si se suma un evento nuevo en una versión de ronin, volvé a correrlo para que los hooks existentes lo reciban, y reiniciá el servicio (`systemctl --user restart ronin-webhook`) después de cada `pnpm build`: el proceso no recarga `dist/` solo.

Los webhooks pueden perderse (downtime del túnel, reinicio de la máquina, etc.), así que esto no reemplaza al cron — es un adelanto, no un sustituto. Con webhooks andando, tiene sentido bajarle la frecuencia al cron de reconciliación en vez de sacarlo: `pnpm cron:setup 30` (cada 30 min).

