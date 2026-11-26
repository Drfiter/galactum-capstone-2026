# Modelo de datos — Galactum MVP v0.12

![Modelo de datos de Galactum](./Modelo_de_Datos_Galactum.png)

Archivos: [PNG](./Modelo_de_Datos_Galactum.png) · [SVG (vectorial)](./Modelo_de_Datos_Galactum.svg) · [Word](./Modelo_de_Datos_Galactum.docx)

## Decisión de persistencia

Galactum no usa una base de datos relacional. El servidor autoritativo mantiene todo el estado del juego en memoria y lo guarda como **un documento JSON** (`galactum_server_save.json`, `save_version` 5):

- **Guardado atómico:** se escribe un archivo `.tmp` y luego se renombra, así un corte nunca deja un archivo a medias.
- **Frecuencia:** cada 60 s (`save_interval_sec` en `config_world.json`), al cerrar el servidor y, en el caso de las cuentas, en cuanto alguien se registra.
- **Docker:** el archivo vive en el volumen `galactum-data` (`/data`), que sobrevive a `docker compose down`.
- **Versión:** al cargar, un guardado con otra `save_version` se descarta en vez de leerse mal.

Se eligió JSON porque el estado es un árbol de diccionarios que el servidor ya tiene en memoria, el mundo se simula en el servidor (no se consulta con SQL) y un solo archivo es fácil de respaldar, inspeccionar y montar en Docker. La contrapartida es que no hay consultas ad hoc ni escrituras concurrentes desde varios procesos; para más de un servidor habría que migrar a una base de datos (ver "Evolución").

El diagrama muestra cada colección del JSON como una entidad. La **PK** es la clave del diccionario y las **FK** son ids que apuntan a otra colección; el servidor mantiene esa integridad por código.

## Entidades

| Entidad | Ruta en el JSON | Contenido principal |
|---|---|---|
| CUENTA | `accounts[usuario]` | Usuario, `salt` y `hash` PBKDF2-HMAC-SHA256 (4000 iteraciones), intentos fallidos y bloqueo, id del jugador. Nunca se guarda la contraseña. |
| TOKEN_RENOVACION | `accounts[u].refresh[sha256]` | Hash SHA-256 de cada token de renovación y su vencimiento (30 días). Máximo 5 sesiones por cuenta; se rotan en cada uso. |
| JUGADOR | `players[id]` | Comandante humano (`plr_`) o bot (`bot_`): recursos, tropas, ítems, investigación, colas, escudos, misiones y la referencia a su nave. |
| SALA_JUGADOR | `players[id].rooms[room_id]` | Nivel y producción pendiente de cada sala de la nave. |
| TRIPULANTE | `players[id].crew.owned[crew_id]` | Tripulantes reclutados, sus estrellas y cuáles están activos. |
| MOVIMIENTO_ECONOMICO | `players[id].ledger[]` | Libro de movimientos: cada cambio de recursos con motivo, fecha y clave de idempotencia (`Eco.apply`). |
| INFORME | `reports[player_id][]` | Informes de combate, espionaje y eventos. |
| ALIANZA | `alliances[tag]` | Nombre, líder, modo de ingreso, tesorería, chat, invitaciones y ciclo de gremio. |
| SISTEMA | `galaxy.systems[id]` | Los 16 sistemas estelares: semilla, apertura y terreno (portal, planetas). |
| ENTIDAD | `systems[s].entities[id]` | Objetos del mapa: naves (`base`), asteroides, xenoformas y plataformas, con posición y versión `rev` para enviar solo cambios. |
| FLOTA | `systems[s].fleets[id]` | Flotas en vuelo: misión, objetivo, tiempos, tropas, carga, tripulantes y formación. |
| CATÁLOGOS | `data/*.json` | Balance de solo lectura: tropas, salas, investigación, ítems, tripulantes, Armería, xenoformas, asteroides y parámetros del mundo. |

## Reglas de integridad que aplica el servidor

- Ninguna operación deja un saldo negativo: `Eco.apply` comprueba todos los recursos antes de modificar alguno y, si falta uno, no cambia nada.
- La misma clave de idempotencia no abona dos veces (por ejemplo, la entrega de una flota).
- Un asteroide tiene como máximo una flota ocupándolo (`occupant`).
- Una cuenta corresponde a un único jugador y un nombre de comandante no se repite.

Estas reglas tienen pruebas automáticas (`run_tests`: "apply rechaza saldos negativos", "rollback", "idempotencia"; `features_checks`: cuentas).

## Fuente

La estructura se extrajo de un guardado real generado el 26/11/2026 con el servidor del repositorio técnico (semilla 1234, una cuenta registrada) y se contrastó con `server/game_server.gd` (`new_player`, `save`), `server/net/auth.gd`, `server/sss/fleets.gd`, `server/sgm/economy.gd` y `server/reports.gd`.

## Evolución

Para varios servidores o para análisis de datos, la migración natural es a una base relacional (por ejemplo PostgreSQL) con tablas `cuenta`, `token_renovacion`, `jugador`, `alianza`, `sistema`, `entidad`, `flota` e `informe`, y `ledger` como tabla de movimientos. Las claves de este diagrama ya están pensadas para esa migración.
