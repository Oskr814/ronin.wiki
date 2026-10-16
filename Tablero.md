Una página con lo que está haciendo ronin, desde la que también se le pueden pedir los comandos más usados y revisar los PRs de exploración. Se ve solo por la tailnet y pide entrar con GitHub; lo que hagas desde ahí queda en GitHub a tu nombre. El diseño completo está en `docs/DESIGN.md` §15.

## Qué muestra

- ***Hoy*, la pantalla de inicio:** los totales del día (corridas, cuántas terminaron bien, duración mediana, costo, errores) y una línea de las últimas 12 horas con cada corrida de agente. Al hacerle clic, se abre esa corrida.
- **A la izquierda:**
  - *Necesitan a alguien*: los issues bloqueados.
  - Cada repo con sus issues en curso, las slices de cada uno y lo que espera ("esperando review en #881", "aprobado, falta el merge de #401").
  - El PR de exploración y lo que corrió en los últimos días.
- **En el centro, la ficha del issue o PR:**
  - Su estado: si el PR tiene conflictos, sus checks y la review.
  - Lo que hicieron los agentes: la última corrida, o la que está corriendo con sus últimos pasos en vivo.
  - Pestañas con la descripción del issue, la de su PR y los comentarios, como en GitHub.
  - En un PR de exploración, primero la pestaña **Fichas**, para revisarlo (ver abajo).
  - El transcript completo de cada corrida, paso a paso, se abre desde ahí.
- **A la derecha:** el motivo de un bloqueo y cómo destrabarlo, las slices con sus PRs y checks, la preview con su URL (mientras ronin prepara los datos de prueba, lo dice y la URL todavía no se abre) y los datos de la corrida (modelo, cuenta, duración, costo).
- **Abajo:** el uso de cada cuenta de Claude (ventana de 5 horas y semanal), los agentes corriendo, la cola, las previews y el último tick.

Se actualiza sola, sin recargar la página.

## Pedirle algo a ronin

El botón **Acciones** de la ficha muestra lo que se le puede pedir a ese issue o PR en ese momento:
- Resolver conflictos (`/resolve-conflicts`).
- Levantar, actualizar o bajar la preview (`/preview`, `/preview stop`). Podés agregar qué preparar.
- Activar o desactivar el auto-merge (`/auto-merge`).
- En un issue bloqueado, **Responder y destrabar**: escribís la respuesta, queda comentada a tu nombre en el issue y ronin lo vuelve a pasar a `ronin:in-progress`.

El tablero escribe el comando por vos, con tu cuenta de GitHub: por ejemplo `@ronin-agent /resolve-conflicts` en el PR. Antes de enviarlo ves el comentario tal como va a quedar. Desde ahí es igual que si lo hubieras escrito en GitHub: ronin le pone 👀, lo hace y responde en el mismo issue o PR. Para lo demás (`/fix-comments`, `/spike`, pedidos en palabras) se sigue comentando en GitHub; ver [Comandos](Comandos).

## Revisar un PR de exploración

En la ficha de un PR de exploración, la pestaña **Fichas** muestra las propuestas que trae, sin pasar por "Files changed":
- **A la izquierda**, la lista agrupada: por decidir, esperando a ronin, respondidas por ronin, listas para aprobar, aprobadas y rechazadas, con filtros por tipo y viewport y cuántas llevás revisadas.
- **A la derecha**, la ficha: qué pasa y qué se esperaba, el antes y el después lado a lado (con un clic se ven en grande, y si ronin rehízo el después podés ver el anterior), la propuesta, los pasos, la evidencia, el cambio borrador y su conversación.
- `j`/`k` pasa de ficha. La ficha abierta queda en la URL, para compartirla.

Para decidir sobre una ficha:

| Botón | Qué queda comentado en la ficha, a tu nombre |
|---|---|
| **Rechazar** (`r`) | `Rechazo esta ficha: <motivo>`. El motivo va a `knowledge.md` y no se vuelve a proponer |
| **Pedir cambios** (`c`) | Lo que hay que cambiar; podés marcar que rehaga la captura del después |
| **Más → Pedir un issue aparte** | `Abrí un issue aparte: <qué>` |
| **Más → Preguntar**, o la caja de la conversación | Tu texto |
| **Aprobar** (`a`) | Nada todavía: la marca como *Para aprobar* en tu navegador y cuenta para lo revisado. Se aprueba de verdad cuando aprobás el PR |

ronin aplica cada comentario como si lo hubieras escrito en GitHub y responde en la conversación de la ficha; la página lo muestra sola.

Arriba, en el PR:
- **Comentario general**: para decidir sobre varias fichas a la vez ("los de mobile se resuelven con F-0003") o lo que no querés que vuelva a proponer.
- **Aprobar…**: muestra qué fichas abren su issue y cuáles quedan rechazadas, y te avisa si alguna quedó sin revisar. Aprueba el PR a tu nombre; ronin marca las fichas, abre un issue por cada una y mergea. No deja aprobar mientras ronin está aplicando un comentario.

## Activarlo

El tablero lo sirve el servidor de ronin (ver [Webhooks](Webhooks)), en un listener que escucha en `127.0.0.1:3940` y que `pnpm server:setup` publica en la tailnet con `tailscale serve` en el puerto 8443. Mientras falte alguna de las variables de abajo, queda apagado y el servidor solo atiende los webhooks.

1. Creá una **OAuth App** en GitHub (*Settings → Developer settings → OAuth Apps*). Como *Homepage URL* poné `https://<host>.<tailnet>.ts.net:8443`, y como *Authorization callback URL*, `https://<host>.<tailnet>.ts.net:8443/api/auth/callback`. El scope no se configura en la app: el tablero pide `repo` al entrar.
2. Completá en `.env`:
   - `DASHBOARD_GITHUB_CLIENT_ID` y `DASHBOARD_GITHUB_CLIENT_SECRET`, los de la OAuth App.
   - `DASHBOARD_SESSION_SECRET`: `openssl rand -hex 32`. Si lo cambiás, se cierran todas las sesiones.
   - `DASHBOARD_ALLOWED_USERS`: los logins de GitHub que pueden entrar, separados por coma.
   - `DASHBOARD_URL`: la URL de arriba, sin barra al final.
3. `pnpm build && pnpm server:setup`.

## Entrar

Abrí `DASHBOARD_URL` desde un equipo con Tailscale (desde la LAN también, por la misma URL) y entrá con GitHub. GitHub te pide aceptar el permiso `repo`: con él el tablero comenta y aprueba a tu nombre. Si lo destildás, no te deja entrar. La sesión dura 7 días (`DASHBOARD_SESSION_DAYS`) y guarda ese permiso cifrado; al salir, el tablero lo revoca en GitHub. Si alguien sale de `DASHBOARD_ALLOWED_USERS`, deja de entrar en el momento, aunque tenga la sesión abierta.

Si en la pantalla de GitHub aparece **Request access** junto a una organización (por ejemplo `redmotos`), pedilo y que un admin lo apruebe: sin eso, el tablero no puede comentar en sus repos.

El 8443 queda fuera del rango que la política de Tailscale les abre a usuarios externos (el de las previews, 20000-20999), así que solo lo ve quien tiene acceso completo a la máquina.

## Si algo no anda

- **No carga:** revisá `tailscale serve status`, que tiene que mostrar el 8443 apuntando a `127.0.0.1:3940`, y `journalctl --user -u ronin-server`. Si al arrancar dice "tablero desactivado", ahí nombra la variable que falta.
- **El login vuelve con error:** revisá que el callback de la OAuth App sea exactamente `<DASHBOARD_URL>/api/auth/callback`.
- **"GitHub no te deja escribir en …" al comentar o aprobar:** la organización restringe las OAuth Apps. Un admin tiene que aprobar el tablero en *Settings → Third-party access* de la organización.
- **Te pide entrar de nuevo al comentar:** GitHub ya no acepta tu token (lo revocaste, o se cambió el permiso). Entrá otra vez.
- **"GitHub sin responder" en la barra de estado:** el tablero sigue mostrando la última lectura de GitHub, y el motivo está en el log del servidor.
- **No hay uso de una cuenta:** se mide en cada corrida de agente de esa cuenta. Hasta la primera, no hay dato.
