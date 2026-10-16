Una página de solo lectura con lo que está haciendo ronin. Se ve solo por la tailnet y pide entrar con GitHub. El diseño completo está en `docs/DESIGN.md` §15.

## Qué muestra

- ***Hoy*, la pantalla de inicio:** los totales del día (corridas, cuántas terminaron bien, duración mediana, costo, errores) y una línea de las últimas 12 horas con cada corrida de agente. Al hacerle clic, se abre esa corrida.
- **A la izquierda:**
  - *Necesitan a alguien*: los issues bloqueados.
  - Cada repo con sus issues en curso, las slices de cada uno y lo que espera ("esperando review en #881", "aprobado, falta el merge de #401").
  - El PR de exploración y lo que corrió en los últimos días.
- **En el centro:** el transcript de cada corrida, paso a paso, en vivo mientras corre.
- **A la derecha:** el motivo de un bloqueo y cómo destrabarlo, las slices con sus PRs y checks, la preview con su URL y los datos de la corrida (modelo, cuenta, duración, costo).
- **Abajo:** el uso de cada cuenta de Claude (ventana de 5 horas y semanal), los agentes corriendo, la cola, las previews y el último tick.

Se actualiza sola, sin recargar la página.

## Activarlo

El tablero lo sirve el servidor de ronin (ver [Webhooks](Webhooks)), en un listener que escucha en `127.0.0.1:3940` y que `pnpm server:setup` publica en la tailnet con `tailscale serve` en el puerto 8443. Mientras falte alguna de las variables de abajo, queda apagado y el servidor solo atiende los webhooks.

1. Creá una **OAuth App** en GitHub (*Settings → Developer settings → OAuth Apps*). Como *Homepage URL* poné `https://<host>.<tailnet>.ts.net:8443`, y como *Authorization callback URL*, `https://<host>.<tailnet>.ts.net:8443/api/auth/callback`. No pide scopes.
2. Completá en `.env`:
   - `DASHBOARD_GITHUB_CLIENT_ID` y `DASHBOARD_GITHUB_CLIENT_SECRET`, los de la OAuth App.
   - `DASHBOARD_SESSION_SECRET`: `openssl rand -hex 32`. Si lo cambiás, se cierran todas las sesiones.
   - `DASHBOARD_ALLOWED_USERS`: los logins de GitHub que pueden entrar, separados por coma.
   - `DASHBOARD_URL`: la URL de arriba, sin barra al final.
3. `pnpm build && pnpm server:setup`.

## Entrar

Abrí `DASHBOARD_URL` desde un equipo con Tailscale (desde la LAN también, por la misma URL) y entrá con GitHub. La sesión dura 7 días (`DASHBOARD_SESSION_DAYS`). Si alguien sale de `DASHBOARD_ALLOWED_USERS`, deja de entrar en el momento, aunque tenga la sesión abierta.

El 8443 queda fuera del rango que la política de Tailscale les abre a usuarios externos (el de las previews, 20000-20999), así que solo lo ve quien tiene acceso completo a la máquina.

## Si algo no anda

- **No carga:** revisá `tailscale serve status`, que tiene que mostrar el 8443 apuntando a `127.0.0.1:3940`, y `journalctl --user -u ronin-server`. Si al arrancar dice "tablero desactivado", ahí nombra la variable que falta.
- **El login vuelve con error:** revisá que el callback de la OAuth App sea exactamente `<DASHBOARD_URL>/api/auth/callback`.
- **"GitHub sin responder" en la barra de estado:** el tablero sigue mostrando la última lectura de GitHub, y el motivo está en el log del servidor.
- **No hay uso de una cuenta:** se mide en cada corrida de agente de esa cuenta. Hasta la primera, no hay dato.
