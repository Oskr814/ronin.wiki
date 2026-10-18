Un portal público, `https://ronin-agent.redmotoshn.com`, para que la gente que usa las aplicaciones le pida a ronin ajustes chicos sin cuenta de GitHub. Desde el [Tablero](Tablero), el equipo sigue cada pedido y administra quién entra. El diseño completo está en `docs/DESIGN.md` §16.

## Cómo funciona un pedido

1. **La persona entra** con correo y contraseña, elige la aplicación y le cuenta a ronin qué necesita, con texto y capturas.
2. **ronin lo lee y revisa el código.** Puede preguntarle algo (hasta 3 veces), responderle si no hay nada que cambiar, o decidir si es un ajuste chico o algo para el equipo. Ante la duda, lo pasa al equipo.
3. **Si es chico, le muestra un prototipo:** capturas del antes y el después, hechas con la app levantada y un cambio borrador. La persona lo aprueba, pide un ajuste (hasta 3 prototipos en total) o elige *No me sirve*.
4. **Aprobado:** ronin abre un issue asignado a sí mismo, con label `ronin:portal`, hace el cambio en un PR y le pone `ronin:auto-merge`. El PR **se mergea cuando un dev lo aprueba** y el CI está verde. La persona recibe "listo, sale en la próxima actualización" y, cuando el release que lo lleva termina de desplegarse (ver [Tablero → Despliegues](Tablero#despliegues)), "ya está en la aplicación".
5. **Si es grande, o la persona no aprueba el prototipo:** ronin abre un issue para el equipo, sin asignar. Cuando se cierra, la persona recibe un correo: resuelto si se cerró como completado, o que no se hará por ahora si se cerró como no planeado.

**Cancelar:** la persona puede cancelar un pedido mientras nadie lo tomó. Si ya tenía issue del equipo sin asignar, ese issue se cierra como no planeado.

**Los correos:**
- **A la persona:** cada respuesta de ronin, el prototipo, el paso al equipo, el merge, el despliegue ("ya está en la aplicación") y el cierre.
- **Al equipo de ese repo:** el issue de un pedido que es suyo y el PR que espera aprobación. Le llega a quien eligió esos avisos del repo en [Tablero → Ajustes → Notificaciones](Tablero#ajustes); mientras nadie elige, a `portal.notifyTo` de `repos.json`, y si no hay nadie, a `NOTIFY_TO`.

## Los pedidos en el tablero

En el [Tablero](Tablero), **Pedidos del portal** (`/pedidos`) muestra todos los pedidos de los repos que ves. La página tiene dos pestañas: *Pedidos*, para cualquiera que vea el repo, y *Usuarios*, solo para administradores.

- **La lista** dice en qué está cada pedido y a quién espera:
  - **la persona**, para responder o decidir sobre el prototipo;
  - **ronin**, para leerlo, armar el prototipo, abrir el issue o hacer el cambio;
  - **el equipo**, para su issue o para aprobar el PR.

  Abre en **Pendientes**, los que siguen abiertos. Los filtros: *Pendientes* | *Esperan a la persona* · *ronin trabajando* · *Esperan al equipo* | *Cerrados* · *Todos*; los pedidos viejos están en los dos últimos. La lista va de 25 en 25, con los números de página abajo. A la izquierda, *Pedidos en curso* lista los que siguen abiertos.
- **La ficha de un pedido** (`/pedidos/<n>`):
  - **Las etapas:** Pedido → Conversación → Prototipo → Aprobación → Issue → PR → Listo.
  - **Ahora:** qué falta y quién lo tiene que hacer. Si ronin está trabajando, muestra la corrida en vivo.
  - **Actividad:** todo en orden, con su hora: los mensajes con sus imágenes, cada corrida del agente con su duración y costo, la clasificación, la decisión, cada correo (y si salió), el issue, el PR, el merge, el release que lo llevó (publicado, desplegado o fallado), y también las fallas y los workers que relanza el tick. Cuando su release terminó de desplegarse, el encabezado dice *en la app desde <tag>*.
  - **Conversación:** lo mismo que ve la persona en el portal.
  - **Para el equipo:** por qué es chico o grande, el resumen técnico de ronin, lo que se le pidió al prototipo y el diff de cada prototipo.
  - **Issue y PR** (*Issue* mientras no hay PR): el issue que salió del pedido y su PR, como en su ficha: estado, labels, checks, review, slices, la descripción y la conversación, con un selector para pasar de uno al otro. **Revisar el PR** abre su ficha en *Archivos*; para comentar o pedirle algo a ronin, **Abrir la ficha**.
  - **Corridas:** todas las del pedido, incluidas las del issue y el PR que salieron de él, con su transcripción.
  - **A la derecha:** quién lo pidió, la app, cuántas preguntas y prototipos lleva, el issue y el PR, el costo total y los correos.
- **El issue o PR que salió de un pedido** dice "del pedido P-n" en su ficha, con enlace al pedido. En *Hoy*, una corrida de un pedido abre su ficha.

Los pedidos anteriores al 17 de octubre de 2026 no guardaban su historial de eventos: su actividad muestra los mensajes, la clasificación, la decisión y las corridas, pero no los correos ni las fallas.

## Usuarios

Nadie se registra solo. En **[Ajustes → Usuarios](Tablero#ajustes)** del tablero (filtro *Portal*; son las personas con el rol *Usuario*), un administrador:
- **invita a alguien:** nombre, correo, las aplicaciones que puede pedir y, si querés, un tope de pedidos por día distinto del general (`PORTAL_DAILY_LIMIT`, 5 por defecto);
- **cambia sus aplicaciones,** desactiva la cuenta o le manda otro enlace para la contraseña.

La persona recibe un correo con un enlace para crear su contraseña, que vence a las 24 horas. Si el correo no sale, el tablero muestra el enlace para pasárselo por otro medio.

## Activarlo

1. En `.env`:
   - `PORTAL_URL`: `https://ronin-agent.redmotoshn.com`.
   - `PORTAL_SESSION_SECRET`: `openssl rand -hex 32`, distinto del del tablero.
   - Opcionales: `PORTAL_SESSION_DAYS` (30), `PORTAL_DAILY_LIMIT` (5) y `PORTAL_DATA_DIR` (`portal-data`).
2. En `repos.json`, un bloque `portal` en cada repo que se ofrece:
   ```json
   "portal": {
     "name": "Red Motos",
     "apps": { "backoffice": { "name": "Backoffice", "description": "Pedidos, catálogo e inventario" } }
   }
   ```
   Las claves de `apps` son las de `ronin.app.json` del repo. El nombre y las apps también se cambian desde [Ajustes → Repos](Tablero#ajustes). Quién del equipo recibe los correos lo elige cada uno en Ajustes → Notificaciones; `notifyTo` (una lista de correos) queda como respaldo para quien todavía no eligió. El login no nombra ninguna: la persona elige entre las suyas después de entrar.
3. nginx-proxy-manager le tiene que pasar al 3939 todas las rutas del dominio, no solo la de los webhooks.
4. `pnpm build` y `systemctl --user restart ronin-server`.

Los pedidos y las cuentas viven en `PORTAL_DATA_DIR`, fuera de git. `accounts.json` es la única copia de las cuentas: respaldalo.

## Si algo no anda

- **Un pedido parece trabado:** en su ficha, la tarjeta *Ahora* dice a quién espera. Si espera a ronin y lo último fue una falla, el error está ahí, y el tick lanza otro worker en su próxima vuelta.
- **La persona dice que no le llegó un correo:** en la ficha, la actividad y la columna de la derecha muestran cada correo y si salió. Los que fallan quedan también en el log del tick.
- **No aparece Pedidos del portal en el tablero:** solo aparece si hay pedidos en algún repo que ves, o si sos administrador.
- **No aparecen las cuentas del portal en Ajustes → Usuarios:** son solo para administradores, y con `PORTAL_URL` y `PORTAL_SESSION_SECRET` configurados.
