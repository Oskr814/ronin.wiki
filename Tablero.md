Una página con lo que está haciendo ronin, desde la que también se le pueden pedir los comandos más usados, decidir los PRs de ronin desde su descripción, revisar cualquier PR archivo por archivo, seguir las exploraciones de cada app y, quien tenga permiso, desplegar. Desde **Ajustes** se configura casi todo sin tocar el servidor. Se ve solo por la tailnet y pide entrar con GitHub; lo que hagas desde ahí queda en GitHub a tu nombre. El diseño completo está en `docs/DESIGN.md` §15.

## Qué muestra

- ***Hoy*, la pantalla de inicio:**
  - Los números del día (corridas, cuántas terminaron bien, duración mediana, costo), cada uno con una mini línea de la semana.
  - *Necesitan tu atención*: los issues bloqueados con su motivo, los PRs de ronin que esperan tu review o tu merge (el que más espera primero), el PR de exploración y las previews arriba. Cada fila abre su ficha; la del PR de exploración, la página de su app.
  - Con Linear (ver abajo), el ciclo actual: cuántos issues están hechos, en review, bloqueados o sin empezar, un gráfico de issues en el ciclo contra hechos día por día, el desglose por proyecto y quién tiene lo que falta.
  - Una línea de las últimas 12 horas con cada corrida de agente. Al hacerle clic, se abre esa corrida.
- **A la izquierda, issues:**
  - *Necesitan a alguien*: los issues bloqueados.
  - *Exploraciones*: cada app que ronin explora, con su estado (explorando, fichas por decidir, esperando a ronin o sin PR). El buscador también la encuentra por el nombre de la app o el número de su PR.
  - Cada repo con los issues de ronin con sus slices y los issues sobre los que ronin trabajó en los últimos días. Cada fila dice lo que espera ("esperando review en #881", "conflictos en #904", "aprobado, falta el merge de #401").
  - Los PRs viven dentro de su issue: el de una slice, el que cierra el issue ("Closes #N") o el que lleva su número en la rama (`feat/405-…`). El PR de una persona aparece en la fila del issue ("PR #910 de dev-ejemplo").
  - **El buscador** encuentra cualquier issue abierto del repo, de ronin o no, por título, número, `RED-n` o el número de uno de sus PRs (muestra el issue con la slice resaltada). Si escribís un número que no está en la lista, ofrece **Abrir #N**, aunque el issue esté cerrado o sea un PR sin issue.
  - Un PR sin issue o el changelog solo aparecen mientras corren (*Corriendo ahora*) y en *Hoy*.
- **En el centro, la ficha del issue o PR:**
  - Su estado: si el PR tiene conflictos, sus checks y la review.
  - Lo que hicieron los agentes: la última corrida, o la que está corriendo con sus últimos pasos en vivo.
  - Pestañas con la descripción del issue, la de su PR y los comentarios, como en GitHub. La del PR dice además dónde está: abierto, draft, mergeado o cerrado; si está aprobado y por quién (o quién pidió cambios); si tiene auto-merge (`ronin:auto-merge`); sus checks y si tiene conflictos.
  - En un PR de ronin, la descripción por secciones y las decisiones en el encabezado: **Aprobar y mergear**, **Pedir un ajuste** o **Cerrar** (ver abajo).
  - La pestaña **Archivos**, con el diff del PR, para revisarlo (ver abajo).
  - El PR de exploración se abre como la página de su app, con las pestañas **Fichas**, **Corridas** e **Inventario** (ver abajo).
  - El transcript completo de cada corrida, paso a paso, se abre desde ahí.
- **A la derecha:** los links al issue o PR en GitHub y, si tiene, a su issue de Linear (con estado, proyecto y ciclo); el motivo de un bloqueo y cómo destrabarlo, las slices con sus PRs y checks, la preview con su URL y el commit en el que está (mientras ronin prepara los datos de prueba, lo dice y la URL todavía no se abre; mientras se actualiza con un commit nuevo, dice "actualizándose") y los datos de la corrida (modelo, cuenta, duración, costo).
- **Abajo:** el uso de cada cuenta de Claude (ventana de 5 horas y semanal), los agentes corriendo, la cola, las previews y el último tick.

Se actualiza sola, sin recargar la página.

**Con el teclado,** en la ficha y mientras no estés escribiendo:

| Teclas | Qué hace |
|---|---|
| `1`–`9` | Va a una pestaña, en el orden en que aparecen |
| `j` / `k` | Siguiente o anterior sección de la descripción, comentario, archivo (en Archivos) o ficha (en Fichas) |
| `d` / `u` | Media página abajo o arriba |
| `gg` / `G` | Al inicio o al final |
| `]p` / `[p` | Siguiente o anterior PR de ronin que espera tu decisión, en el orden de la barra lateral, repo por repo, desde el PR abierto |
| `A` / `P` / `X` | En un PR de ronin: aprobar y mergear, pedir un ajuste o cerrar |
| `M` | Abre o cierra el menú **Acciones**; ahí `1`–`9` piden una acción, `j`/`k` (o `↓`/`↑`) se mueven y `↵` pide la elegida |
| `?` | La ayuda con todos los atajos |

**Pedidos del portal:** lo que la gente pide desde el portal de pedidos tiene su propia página en el tablero (`/pedidos`), que abre con los pendientes, con la actividad de cada pedido y su issue y su PR, y sus cuentas en [Ajustes → Usuarios](#ajustes). Ver [Portal de pedidos](Portal-de-pedidos).

## Pedirle algo a ronin

El botón **Acciones** de la ficha muestra lo que se le puede pedir a ese issue o PR en ese momento:
- Resolver conflictos (`/resolve-conflicts`).
- Levantar, actualizar o bajar la preview (`/preview`, `/preview stop`). Podés agregar qué preparar. Con cada commit nuevo del PR la preview se actualiza sola; *Actualizar la preview* la levanta de cero.
- Activar o desactivar el auto-merge (`/auto-merge`).
- En un issue bloqueado, **Responder y destrabar**: escribís la respuesta, queda comentada a tu nombre en el issue y ronin lo vuelve a pasar a `ronin:in-progress`.

**Nuevo issue:** el botón **+** de cada repo, a la izquierda, crea un issue en GitHub a tu nombre. Tiene título y descripción en markdown, con vista previa, y después de crearlo podés:
- solo crearlo;
- asignárselo a ronin, que lo toma como cualquier issue asignado;
- pedirle `/spike <app>` o `/spec <app>`, con una instrucción opcional. Queda comentado a tu nombre en el issue, y el diálogo te muestra el comentario antes.

Al terminar, el issue aparece en la lista y se abre su ficha. Con la sincronización, aparece también en Linear.

El tablero escribe el comando por vos, con tu cuenta de GitHub: por ejemplo `@ronin-agent /resolve-conflicts` en el PR. Antes de enviarlo ves el comentario tal como va a quedar; el diálogo abre con el foco en el texto y `Ctrl ↵` comenta. Desde ahí es igual que si lo hubieras escrito en GitHub: ronin le pone 👀, lo hace y responde en el mismo issue o PR. En un PR de ronin, los ajustes se piden con **Pedir un ajuste** (ver abajo). Para lo demás (`/spike`, pedidos en palabras) se sigue comentando en GitHub; ver [Comandos](Comandos).

## Decidir un PR de ronin

Un PR que abrió ronin se decide leyendo su descripción, que viene siempre con las mismas secciones: **Qué se pidió**, **Qué cambió** (con las capturas), **Cómo se verificó** (lo que probó y lo que no), **Decisiones propias** y **Fuera de alcance**. La pestaña **Descripción** las muestra por separado y destaca las decisiones propias: lo que el pedido no definía y ronin decidió por su cuenta, con el porqué. Es lo que más vale mirar.

En el encabezado de la ficha, en todas las pestañas, están las tres decisiones. Cada una se despliega debajo del botón y te muestra qué se va a mandar, a tu nombre:
- **Aprobar y mergear** (`A`, y `↵` confirma): aprueba el PR y le pide el auto-merge a ronin (`@ronin-agent /auto-merge`), que lo mergea cuando pasen los checks. Si ya tiene auto-merge o tiene conflictos, solo aprueba.
- **Pedir un ajuste** (`P`, y `Ctrl ↵` manda): escribís qué debería cambiar y queda comentado como `@ronin-agent <lo que escribiste>`. ronin lo aplica y responde. Si dejaste comentarios en líneas de **Archivos**, van con el ajuste: se manda tu revisión y después `@ronin-agent /fix-comments` con tu texto.
- **Cerrar** (`X`, y `Ctrl ↵` confirma): un motivo opcional, que queda como comentario, y el PR cerrado. **Cerrar también el issue** viene marcado: si el issue queda abierto, ronin lo bloquea y te avisa, porque se queda sin PR para seguir.

Mientras escribís, el texto no se pierde con los refrescos del tablero. Con el foco fuera del texto, `1`–`3` suman una frase rápida al ajuste, `I` marca o desmarca *Cerrar también el issue* y `Ctrl ↵` manda igual; cualquier otra tecla vuelve al texto.

En un PR de ronin, **Archivos** sirve para comentar líneas pero no tiene **Terminar revisión**: tus comentarios pendientes los lleva **Pedir un ajuste**, y la barra dice cuántos hay. Un PR de ronin en draft (un spec) se revisa como el de una persona.

## Revisar un PR

Así se revisa el PR de una persona; uno de ronin se decide como dice arriba. La pestaña **Archivos** de la ficha de un PR es "Files changed" en el tablero (en un issue, muestra los del PR que avanza):
- **A la izquierda**, los archivos por carpeta, con filtro, sus +/−, las conversaciones sin resolver, lo que tenés pendiente (✎) y cuántos marcaste como vistos.
- **A la derecha**, el diff, unificado o lado a lado, con cada conversación bajo su línea. "Mostrar más líneas" abre el código de alrededor. Los diffs muy grandes y los archivos vistos empiezan plegados.
- `j`/`k` pasa de archivo, `v` lo marca como visto y salta al siguiente, `r` abre la revisión (en un PR de persona).

Todo lo que hacés queda en GitHub a tu nombre, igual que en "Files changed":
- **Comentar una línea:** clic en su número. Con Shift+clic en otro número elegís varias líneas. **Comentar archivo**, en el encabezado, comenta el archivo entero.
- **Sugerir un cambio:** en el editor, **± Sugerir cambio** pone el código de esas líneas para que lo edites; en GitHub queda como sugerencia, con el botón para aplicarla.
- **Conversaciones:** **Responder…** y **Resolver conversación** (o **Reabrir**).
- **Visto:** es el mismo "Viewed" de GitHub. Si el archivo cambia, GitHub lo vuelve a marcar sin ver.

**La revisión.** Como en GitHub, podés **Comentar ya** o **Empezar una revisión**. Una revisión empezada es la revisión pendiente de GitHub: lo que sumás queda como *Pendiente* (con editar y borrar), nadie más lo ve, y la encontrás igual en github.com o en otro dispositivo. Para mandarla, **Terminar revisión ▾** (arriba en la ficha, en la barra de Archivos, o `r`), que se despliega debajo del botón:
- un resumen opcional;
- **Comentar**, **Aprobar** o **Pedir cambios**. En tu propio PR solo podés comentar, porque GitHub no deja aprobarlo ni pedirle cambios;
- en un draft de ronin, **Que ronin los atienda ahora**: después de la revisión le comenta `@ronin-agent /fix-comments` a tu nombre. Hace falta porque ronin no lee el resumen de una revisión, y comentar solo no hace que corrija;
- **Descartar** borra la revisión pendiente con todo lo que tenía.

Al aprobar o pedir cambios, el PR lo muestra enseguida (*aprobado*, *cambios pedidos*) en la ficha, la lista, Hoy y el pedido, sin esperar a la próxima lectura de GitHub.

En un PR de exploración la revisión no aparece: se aprueba desde **Fichas**.

## Exploraciones

El botón **Exploraciones**, arriba a la izquierda, abre la lista de las apps que ronin explora (las de `explore` en `repos.json`). El número al lado son las fichas que esperan que alguien decida. Cada app muestra:
- su estado: explorando ahora (y qué función), fichas por decidir, esperando a ronin o sin PR;
- el PR de exploración de su repo y cuántas fichas trae;
- cuándo fue la última corrida y cuándo toca la próxima de la noche.

Al abrir una app se ve su página. Si tiene un PR de exploración abierto, es la página de ese PR con el nombre de la app arriba, y desde ahí se revisan sus fichas (ver abajo). Si no, la página lo explica y pasa sola al PR cuando ronin lo abre. Hay un solo PR de exploración por repo: las corridas se van sumando a él hasta que lo aprobás.

- **Corridas:** cada corrida de la app:
  - quién la lanzó (de noche, con `/explore` en un issue, o a pedido de alguien desde el tablero) y cómo terminó;
  - cuánto duró y cuánto costó;
  - las funciones que exploró, con su ángulo (*charter*) y si fue en desktop o en mobile;
  - las fichas que propuso, cuántas descartó y la semilla, para poder repetirla;
  - el transcript de cada agente, que se abre ahí mismo.

  Las corridas de antes del 18 de octubre de 2026 aparecen como "sin registro", con menos datos.
- **Inventario:** las funciones que ronin encontró en la app, con su prioridad (alta, excluida o retirada), cuándo se exploró cada una por última vez y qué ángulos ya se le aplicaron. Arriba dice cuántas se exploraron al menos una vez. Se edita en el repo (`docs/exploration/<app>/inventory.yml`).
- **Explorar ahora:** lanza una corrida sin esperar a la noche. Elegís:
  - cuántas funciones explorar (de 1 a 10);
  - un tope de tiempo (1, 2 o 4 horas, o ninguno);
  - **Cuenta como la de esta noche**, marcada por defecto: esa noche ya no corre otra de esa app, porque el límite semanal de Claude es el mismo que usa el trabajo de día. Desmarcada, esa noche corre otra igual.

  Qué funciones y con qué ángulo las sigue eligiendo ronin, igual que de noche. La app dice "arrancando…" hasta que ronin la levanta, y la corrida queda en **Corridas** a tu nombre. Hay una exploración por repo a la vez: mientras corre una, el botón queda deshabilitado y dice por qué. `/explore` en un issue sigue funcionando ([Comandos](Comandos)).

### Revisar las fichas

En la página de una app con PR abierto, la pestaña **Fichas** muestra las propuestas que trae, sin pasar por "Files changed":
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
- **Aprobar…**: muestra qué fichas abren su issue (asignado a ronin, que lo empieza solo) y cuáles quedan rechazadas, y te avisa si alguna quedó sin revisar. Aprueba el PR a tu nombre; ronin marca las fichas, abre un issue por cada una, se lo asigna y mergea. No deja aprobar mientras ronin está aplicando un comentario.

## Despliegues

Para administradores, y para quien tenga permiso de desplegar ese repo ([Ajustes → Usuarios](#ajustes)). El botón **Despliegues**, arriba a la izquierda, abre una página para publicar los releases de cada repo desde el tablero. Un despliegue es un release de GitHub: ronin sube el tag que escribas y crea el release, y el workflow del repo hace el resto (construir, desplegar). Mientras corre el workflow de un release, el botón dice *en curso*. Cada administrador ve solo los repos a los que tiene acceso, y solo en esos puede publicar.

Cada repo con `deploy` en `repos.json` tiene su tarjeta:
- **Lo mergeado sin desplegar,** un cambio por PR, con las apps que toca y "del pedido P-n" si salió del portal. Donde el repo lo permite, cada PR tiene **Desplegar solo este**.
- **Los últimos releases,** con *Latest*, *Pre-release* o *Solo elegidos*, cuándo se publicaron y quién los publicó. Los que publicó ronin muestran además el estado de su workflow (en curso, desplegado, falló), con un enlace a cada run, y qué pedidos llevaron. Los publicados a mano en GitHub dicen *publicado en GitHub*.

**Nuevo despliegue** abre un diálogo como *Draft a new release* de GitHub:
- **Tag:** lo escribís vos, con el último release a la vista (y el último pre-release, si el repo los usa). Avisa si ya existe o no es válido.
- **Pre-release:** solo en los repos que los usan (por ejemplo, para QA). Lo compara con el último pre-release.
- **Qué entra:** *Todo lo de la rama* o, donde el repo lo permite, **Solo lo que elijas**, con una casilla por PR. Con *Solo lo que elijas*, ronin aplica esos PRs sobre el último release y prueba que entren limpio antes de dejarte publicar. Si uno choca, dice en qué archivos y qué otro PR tenés que elegir también.
- **Título y notas:** **Generar notas** pone la lista de lo que entra. Si las dejás vacías, ronin pone esa lista.
- **Publicar** se habilita cuando ronin terminó de revisarlo y no hay problemas. Publica exactamente lo que viste: si mientras tanto se mergeó algo o salió otro release, te lo vuelve a mostrar para revisarlo.

**Cuando el workflow termina bien,** cada pedido del portal que entró en el release lo anota en su actividad, y su persona recibe "Ya está en la aplicación". Un pre-release solo se anota, sin correo.

**Si el workflow falla,** podés volver a correrlo desde GitHub (*Re-run jobs*) durante los 30 días en que GitHub lo permite. ronin lo sigue mirando: el release vuelve a *en curso* y, si termina bien, queda *desplegado* y avisa a sus pedidos como cualquier otro.

**Para activarlo:**
1. En `repos.json`, un bloque `deploy` en cada repo que se despliega desde ronin:
   ```json
   "deploy": { "prerelease": true, "selective": true }
   ```
   - `prerelease`: el repo despliega pre-releases (QA).
   - `selective`: un release puede llevar solo algunos PRs. Solo si el workflow del repo despliega el commit al que apunta el tag aunque no esté en la rama. Si el workflow solo acepta commits de la rama, dejalo afuera.
2. `DEPLOYS_DATA_DIR` en `.env` (opcional, `deploys-data` por defecto): guarda qué llevó cada release y es la única copia. Respaldalo.
3. Que los webhooks reciban `workflow_run` (ver [Webhooks](Webhooks)). Sin eso, ronin sigue el workflow igual, pero con el tick, cada 30 minutos.

El diseño completo está en `docs/DESIGN.md` §18.

## Linear

Si el repo sincroniza sus issues con Linear, el tablero y ronin lo aprovechan:
- **Sin configurar nada:** cada PR de slice lleva `Part of RED-n` (o `Fixes RED-n` en la última), así Linear lo muestra en su issue y lo mueve de estado. La ficha muestra `RED-n ↗`.
- **Con una API key del workspace** (`"linear": { "apiKeyEnv": "LINEAR_API_KEY_REDMOTOS" }` en la entrada del repo en `repos.json`, y la key en `.env`):
  - Cada issue muestra su proyecto y su ciclo, en la lista, en la ficha y en el panel de la derecha.
  - A la izquierda, un filtro **Ciclo N / Todos** y otro por proyecto. Con el filtro, la lista muestra todos los issues abiertos del ciclo o del proyecto, también los del equipo. El navegador recuerda los filtros.
  - *Hoy* suma el ciclo actual (ver arriba).
  - Si no alcanzan los lugares para agentes, ronin toma primero los issues del ciclo actual.
  - En **Nuevo issue** elegís, si querés, el proyecto y el ciclo. El issue se crea en GitHub, y apenas la sincronización lo crea en Linear, ronin le pone lo que elegiste.
  - El issue de tracking que nace de un spec toma el proyecto del issue del que salió, si lo tiene y el nuevo todavía no tiene uno.
  - Opcional: los issues que abre la exploración pueden ir a un proyecto fijo por app (`"explorationProject": { "backoffice": "<proyecto>" }` dentro de `linear` en `repos.json`). Sin eso, quedan sin proyecto.

Sin key, nada de esto aparece y el tablero funciona igual.

## Ajustes

El engranaje junto a *ronin*, arriba a la izquierda, abre **Ajustes** (`/ajustes`): la configuración de ronin que antes solo se cambiaba en el servidor, en `.env` o en `repos.json`. Cada campo se guarda al salir de él, vale al momento (sin reiniciar) y queda en el **Registro**. El diseño completo está en `docs/DESIGN.md` §19.

**Tu cuenta,** para todos:
- **Perfil:** tu nombre, tu correo (GitHub no se lo da al tablero: sin él no te llega ningún correo), quién sos en cada equipo de Linear y el tema.
- **Notificaciones:** qué correos de ronin te llegan, repo por repo: *Pedido para el equipo*, *Pedido para revisar*, *Propuestas de una reunión* y *Bloqueos*. Las elegís vos y nadie más las cambia. Hasta que elijas, te llega lo de antes (si tu correo estaba en `portal.notifyTo` o en `NOTIFY_TO`). Lo que no le llega a nadie va a `NOTIFY_TO`.

**Administración,** solo para administradores:
- **General:** duración de las sesiones del tablero y del portal, cuánto se reusa lo leído de GitHub y los pedidos por día del portal.
- **Usuarios:** todos en un solo lugar, con un filtro *Todos · Equipo · Portal*.
  - **El equipo** entra con GitHub. Su **rol** es *Administrador* o *Miembro*; los de `DASHBOARD_ADMINS` son administradores de respaldo y no se les quita el rol desde aquí.
  - **Entrada:** "quien tenga acceso en GitHub" o "solo la lista". Mientras nadie la elija, manda `DASHBOARD_ALLOWED_USERS`, como antes.
  - **Qué puede hacer un miembro en cada repo:** un conjunto (*Todo*, que es como antes; *Reuniones y pedidos*; *Solo lectura*) o *Personalizado*, sobre subir notas, aprobar reuniones y las acciones del tablero. **Desplegar** se da aparte, repo por repo. También se le puede ocultar un repo. Nunca más de lo que le da GitHub.
  - **Los usuarios del portal** (rol *Usuario*) son las cuentas del [Portal de pedidos](Portal-de-pedidos): sus apps, sus pedidos por día, el enlace de la contraseña y desactivarlas. *Agregar persona* pregunta si es del equipo o del portal.
- **Repos:** una página por repo con lo que se escribe en `repos.json`: nombre en el portal, rama base, las apps (en el portal, nombre, descripción, exploración nocturna y proyecto de Linear), la key de Linear (el nombre de la variable de `.env`), el auto-merge de los PRs de ronin, despliegues y el modelo de los agentes del repo. Antes de escribir, ronin lo valida y guarda una copia del anterior. Agregar o quitar un repo, y sus rutas, se sigue haciendo en el archivo.
- **Agentes:** modelo y esfuerzo (también por tipo de tarea), topes de tiempo, concurrencia y reintentos antes de bloquear.
- **Exploración** y **Previews:** la ventana nocturna y sus topes; cuánto vive una preview y cuántas a la vez.
- **Conexiones:** si cada credencial de `.env` está y si GitHub responde (y cuándo vence el token), nunca su valor; y un correo de prueba.

Cada valor dice de dónde viene (`.env`, *Por defecto* o *Cambiado en el tablero*) y ofrece *Volver al de .env*. Los secretos, rutas y puertos solo se ven: se cambian en `.env`.

## Quién entra y qué ve

- **Administradores** (`DASHBOARD_ADMINS` y los que se hagan administradores en Ajustes): ven todos los repos, despliegan y manejan Ajustes.
- **Cualquier otra persona** ve los repos de `repos.json` en los que puede gestionar issues (*triage* o más) en GitHub. El tablero se lo pregunta a GitHub con su sesión y lo vuelve a consultar cada 10 minutos: si le dan o le sacan acceso a un repo, el tablero lo sigue. Solo lectura no alcanza, porque el tablero muestra transcripts, costos y previews.
- **Qué queda afuera:** de un repo que no ve, nada aparece en la lista, en *Hoy*, en la búsqueda, en la cola ni en el uso de las cuentas de Claude. Si lo pide por número, el tablero responde que no existe.
- **Quién entra:** quien tenga al menos un repo que ver. La *Entrada* de Ajustes (o, mientras no se elija, `DASHBOARD_ALLOWED_USERS`) limita además quién entra.
- **Qué puede hacer en cada repo:** lo que diga [Ajustes → Usuarios](#ajustes); sin configurar, todo menos desplegar.
- **Panel de la derecha:** en *Hoy*, dice con qué acceso entraste.
- **La red:** para que otra persona llegue al tablero, también necesita acceso por Tailscale al puerto 8443 de la máquina (ver abajo).

## Activarlo

El tablero lo sirve el servidor de ronin (ver [Webhooks](Webhooks)), en un listener que escucha en `127.0.0.1:3940` y que `pnpm server:setup` publica en la tailnet con `tailscale serve` en el puerto 8443. Mientras falte alguna de las variables de abajo, queda apagado y el servidor solo atiende los webhooks.

1. Creá una **OAuth App** en GitHub (*Settings → Developer settings → OAuth Apps*). Como *Homepage URL* poné `https://<host>.<tailnet>.ts.net:8443`, y como *Authorization callback URL*, `https://<host>.<tailnet>.ts.net:8443/api/auth/callback`. El scope no se configura en la app: el tablero pide `repo` al entrar.
2. Completá en `.env`:
   - `DASHBOARD_GITHUB_CLIENT_ID` y `DASHBOARD_GITHUB_CLIENT_SECRET`, los de la OAuth App.
   - `DASHBOARD_SESSION_SECRET`: `openssl rand -hex 32`. Si lo cambiás, se cierran todas las sesiones.
   - `DASHBOARD_ADMINS`: los logins de GitHub que ven todo, separados por coma. Son los administradores de respaldo; los demás se agregan en Ajustes.
   - `DASHBOARD_ALLOWED_USERS` (opcional): si tiene logins, solo ellos y los administradores entran, hasta que se elija la Entrada en Ajustes. Vacío, entra quien pueda gestionar issues en algún repo.
   - `DASHBOARD_URL`: la URL de arriba, sin barra al final.
3. `pnpm build && pnpm server:setup`.

Lo que se cambia en Ajustes queda en `SETTINGS_DATA_DIR` (por defecto `settings-data/`, fuera de git): es la única copia, respaldalo como `portal-data/`.

## Entrar

Abrí `DASHBOARD_URL` desde un equipo con Tailscale (desde la LAN también, por la misma URL) y entrá con GitHub. GitHub te pide aceptar el permiso `repo`: con él el tablero comenta y aprueba a tu nombre. Si lo destildás, no te deja entrar. La sesión dura 7 días (`DASHBOARD_SESSION_DAYS`) y guarda ese permiso cifrado; al salir, el tablero lo revoca en GitHub. Si alguien sale de la lista (con la Entrada en "solo la lista"), deja de entrar en el momento, aunque tenga la sesión abierta. Si pierde en GitHub el acceso a todos los repos, deja de entrar en 10 minutos como mucho.

Si en la pantalla de GitHub aparece **Request access** junto a una organización (por ejemplo `redmotos`), pedilo y que un admin lo apruebe: sin eso, el tablero no puede comentar en sus repos.

El 8443 queda fuera del rango que la política de Tailscale les abre a usuarios externos (el de las previews, 20000-20999), así que solo lo ve quien tiene acceso completo a la máquina. Para sumar a alguien sin acceso completo, hay que abrirle también `tcp:8443` en la política.

## Si algo no anda

- **No carga:** revisá `tailscale serve status`, que tiene que mostrar el 8443 apuntando a `127.0.0.1:3940`, y `journalctl --user -u ronin-server`. Si al arrancar dice "tablero desactivado", ahí nombra la variable que falta.
- **El login vuelve con error:** revisá que el callback de la OAuth App sea exactamente `<DASHBOARD_URL>/api/auth/callback`.
- **Un comentario en una línea vuelve con "line must be part of the diff":** el PR cambió mientras lo revisabas. Esperá a que la página lea el diff nuevo (o recargá) y comentá de nuevo.
- **"GitHub no te deja escribir en …" al comentar o aprobar:** la organización restringe las OAuth Apps. Un admin tiene que aprobar el tablero en *Settings → Third-party access* de la organización.
- **Te pide entrar de nuevo al comentar:** GitHub ya no acepta tu token (lo revocaste, o se cambió el permiso). Entrá otra vez.
- **"GitHub sin responder" en la barra de estado:** el tablero sigue mostrando la última lectura de GitHub, y el motivo está en el log del servidor.
- **Alguien entra y no ve un repo:** en GitHub tiene que poder gestionar issues (*triage* o más) en ese repo, no solo leerlo. Si la organización restringe las OAuth Apps, hasta que un admin apruebe el tablero no ve sus repos privados.
- **Te dice que no tenés acceso a este tablero:** no sos administrador y GitHub no te da *triage* en ningún repo de `repos.json`.
- **Un release quedó *en curso* mucho tiempo:** ronin espera hasta 2 horas a que aparezca un run del workflow con ese tag; si no aparece, lo marca *sin workflow* (el repo no despliega con ese tag). Si el webhook no tiene `workflow_run`, el estado se actualiza recién con el tick.
- **Un release dice *falló*, pero lo volviste a correr en GitHub y terminó bien:** se actualiza con el webhook `workflow_run` del re-run, o con el tick. Pasados 30 días del fallo ronin deja de mirarlo.
- **"Se subió el tag, pero no se pudo crear el release":** el tag ya está en GitHub, y un workflow que corre con tags puede estar desplegando. Creá el release a mano en GitHub sobre ese tag, o borrá el tag si no querías desplegar.
- **No aparece *Despliegues*:** la ven los administradores y quien tenga permiso de desplegar, y solo si algún repo tiene `deploy` en `repos.json`.
- **"No tienes permiso para …" al pedir algo:** tus permisos en ese repo no lo incluyen. Un administrador los ve y los cambia en Ajustes → Usuarios.
- **No te llegan correos:** revisá que tu Perfil tenga correo y qué elegiste en Notificaciones. *Ajustes → Conexiones → Mandar prueba* (para administradores) dice si Gmail manda.
- **Un cambio en Ajustes → Repos no se guardó:** el aviso dice qué regla de `repos.json` no pasaba; el archivo queda como estaba. Las copias anteriores están en `settings-data/repos-json/`.
- **No hay uso de una cuenta:** se mide en cada corrida de agente de esa cuenta. Hasta la primera, no hay dato.
