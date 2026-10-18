Por defecto, ronin descubre todo por polling con el cron del [Setup](Setup). Con el **servidor de ronin** reacciona casi al instante: a una asignación, a un PR nuevo, actualizado o cerrado, a una review, a un comentario o comando (`@ronin-agent`, `/fix-comments`…), al label `ronin:auto-merge` o a un CI que termina.

El servidor (`src/server/`, servicio `ronin-server`) recibe los webhooks de GitHub. Por cada evento lanza un handler, un proceso aparte que corre solo los flujos que ese evento puede mover y solo sobre el issue o PR del evento. Los eventos que llegan juntos sobre lo mismo se agrupan durante `WEBHOOK_DEBOUNCE_MS`. El cron sigue corriendo todo como conciliación: levanta lo que un webhook perdido no hizo. Ver `docs/DESIGN.md` §14.

El mismo servidor sirve el [Tablero](Tablero), en un listener aparte que solo ve la tailnet.

## Qué tiene que ser alcanzable

GitHub tiene que poder llegar al **listener público** del servidor (`SERVER_PORT`, 3939). Si la máquina no tiene IP pública, exponelo con lo que ya tengas, por ejemplo un contenedor con `cloudflared` y nginx-proxy-manager, con un proxy host a `127.0.0.1:3939`. Eso es infraestructura fuera de este repo.

El listener público atiende solo `POST /api/webhooks/github` (y `/webhook`, la ruta anterior, mientras queden hooks apuntando ahí). Cualquier otra ruta responde 404, aunque el proxy reenvíe todo. El tablero nunca queda expuesto por ahí.

## Instalarlo

1. Generá un secreto con `openssl rand -hex 32` y completá `WEBHOOK_SECRET` en `.env`. Opcionalmente, ajustá `SERVER_PORT` y `WEBHOOK_DEBOUNCE_MS` (ver `.env.example`). `WEBHOOK_PORT`, el nombre anterior del puerto, se sigue leyendo.
2. `pnpm build`: el servidor corre el `dist/` compilado, igual que el cron.
3. `pnpm server:setup` instala el servidor como servicio systemd `--user` (`ronin-server`), con reinicio automático. Si encuentra el servicio anterior, `ronin-webhook`, lo desinstala, porque usan el mismo puerto.
   - Para sacarlo: `pnpm server:remove`.
   - Logs: `journalctl --user -u ronin-server -f`.
4. Exponé el puerto con tu proxy o túnel bajo una URL HTTPS, por ejemplo `https://ronin.tudominio.com`.
5. `pnpm init-webhooks https://ronin.tudominio.com/api/webhooks/github` registra el webhook en cada repo de `repos.json`, con los eventos `issues`, `pull_request`, `issue_comment`, `pull_request_review_comment`, `pull_request_review`, `check_suite`, `release` y `workflow_run` (el final del workflow de un release que publicó ronin, ver [Tablero → Despliegues](Tablero#despliegues)). Correrlo de nuevo actualiza los eventos del webhook que ya existe, sin duplicarlo.
   - Es idempotente. Si el repo ya tiene el hook de ronin, en la URL nueva o en la vieja del mismo dominio (`/webhook`), le actualiza la URL en vez de crear otro, que entregaría todo dos veces.
   - Si una versión de ronin suma un evento, volvé a correrlo.

## Al desplegar una versión nueva

```bash
git pull && pnpm install --frozen-lockfile && pnpm build && pnpm server:setup
```

Todo seguido: el proceso no recarga `dist/` solo, y mientras `pnpm build` reconstruye `dist/`, un evento que llegue falla (lo levanta el tick siguiente).

Para confirmar que GitHub llega, mirá en cada repo *Settings → Webhooks → Recent Deliveries*: tienen que dar 202. También podés mandar un ping con `gh api -X POST repos/<repo>/hooks/<id>/pings`.

Los webhooks pueden perderse (el túnel caído, un reinicio), así que no reemplazan al cron. Con el servidor andando, tiene sentido bajarle la frecuencia al cron en vez de sacarlo: `pnpm cron:setup 30`, cada 30 minutos.
