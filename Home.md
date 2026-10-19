> *Del japonés 浪人 (rōnin): samurai sin señor, que actúa por su propio juicio.*

ronin orquesta agentes autónomos (Claude Code) para desarrollo dirigido por specs. Un humano le asigna un spec o un issue en GitHub y ronin:

- trocea el trabajo en slices chicos y revisables, un PR por slice (en secuencia, o apilados si se lo pedís);
- corre los tests e2e y arregla lo que falla en CI por su cuenta;
- responde a pedidos y comentarios de review en los PRs, y revisa los PRs de humanos;
- levanta una preview del PR en la tailnet para probarlo, que se actualiza sola con cada commit nuevo, y sus PRs se mergean solos apenas alguien los aprueba (auto-merge);
- usa la app de noche y propone mejoras con capturas del antes y el después;
- se reanuda solo tras cortes de cuota, sin sesión continua;
- escala a un humano por email cuando se bloquea de verdad, en vez de improvisar;
- corre en paralelo entre varios runners sin pisarse.

## Documentación

**Para usarlo desde GitHub**
- [Comandos](Comandos): asignar trabajo, `@ronin-agent`, `/fix-comments`, `/preview`, `/auto-merge`, `/spike`, `/spec`, `/prototype`, `/explore`, `/help`
- [Bloqueos](Bloqueos): cuándo ronin se detiene y avisa a un humano
- [Portal de pedidos](Portal-de-pedidos): ajustes chicos pedidos por la gente que usa las apps, sin GitHub, y cómo seguirlos desde el tablero

**Para operar un runner**
- [Setup](Setup): instalación, cuenta de GitHub, cron
- [Webhooks](Webhooks): el servidor de ronin, para reaccionar al instante en vez de esperar al próximo tick
- [Tablero](Tablero): ver qué está haciendo ronin, desde la tailnet
- [Changelog](Changelog): publicación automática de releases

**Para desarrollar ronin**
- [Arquitectura](Arquitectura): diseño y specs de cada feature
