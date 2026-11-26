# Requisitos no funcionales — Galactum MVP v0.12

Galactum · Equipo 3 (Mundo y Combate) · Proyecto APT, Duoc UC 2026 · Lucas Orellana, Mateo Orellana y Juan Castro.

Los requisitos se agrupan según las características de calidad de la norma ISO/IEC 25010. Cada uno indica cómo se comprueba y su estado al 26/11/2026. Los valores salen de la configuración y el código del repositorio técnico (`mvp-v0.12/`) y de las pruebas ejecutadas ese día ([Pruebas](../Pruebas/Plan_y_Resultados_de_Pruebas_Galactum.md)).

Estados: **Cumple** (verificado con prueba o ejecución), **Parcial** (implementado, falta una parte de la verificación), **Pendiente** (fuera del alcance del MVP).

## Eficiencia de desempeño

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-01 | El servidor simula el mundo a un ritmo fijo, independiente de los clientes. | Tick de 2 Hz (`tick_hz` en `config_world.json`). | Configuración y bucle `_tick` de `game_server.gd`. | Cumple |
| RNF-02 | La galaxia se genera rápido al iniciar el servidor. | 16 sistemas y 3.372 entidades en menos de 1 s. | `server_smoke` del 26/11: `world gen ms=77 entities=3372`. | Cumple |
| RNF-03 | El cliente recibe solo lo que tiene cerca (área de interés) y luego solo los cambios. | Radio de visión máximo 90 casillas; la vista inicial del jugador pesa menos de 32 KB; después se envían deltas por versión `rev`. | `server_smoke`: `player_view bytes=16278`. | Cumple |
| RNF-04 | El juego es fluido en un teléfono Android de gama media. | Renderizador de compatibilidad (OpenGL ES 3), APK arm64-v8a. | APK v0.12.4 ejecutado con sus recursos en Linux a la resolución de un teléfono (1560×720). | Parcial: falta medir FPS en un teléfono real. |

## Seguridad

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-05 | Las contraseñas nunca se guardan en texto plano. | PBKDF2-HMAC-SHA256 con salt aleatorio por cuenta y 4.000 iteraciones; comparación en tiempo constante. | `auth.gd`; `features_checks` (cuentas, 21 comprobaciones). | Cumple |
| RNF-06 | Las sesiones caducan y se pueden renovar sin volver a escribir la contraseña. | Token de acceso JWT HS256 de 15 min; token de renovación de 30 días, rotado en cada uso, guardado como hash SHA-256, máximo 5 sesiones por cuenta. | `features_checks`: emisión, verificación, rotación y rechazo de tokens alterados o vencidos. | Cumple |
| RNF-07 | Se frenan los intentos de adivinar contraseñas. | Tras 5 intentos fallidos la cuenta se bloquea 5 minutos. | `features_checks`: "tras 5 intentos fallidos la cuenta se bloquea 5 minutos". | Cumple |
| RNF-08 | El servidor es la única fuente de verdad. | El cliente solo envía intenciones; toda acción se valida en el servidor y se rechaza con un código de error (por ejemplo `INSUFFICIENT_RESOURCES`, `AUTH_INVALID_TOKEN`). | Pruebas de servidor y de cuentas; demo "Probar token alterado". | Cumple |
| RNF-09 | Los secretos no se versionan. | El secreto de los JWT se lee de `GALACTUM_JWT_SECRET` (`.env` ignorado por Git); Compose no arranca sin él. | `docker compose config` sin la variable falla ([verificación](../Docker/VERIFICACION_2026-11-26.md)). | Cumple |
| RNF-10 | El despliegue expone lo mínimo. | Puertos publicados solo en `127.0.0.1`; el contenedor del servidor no corre como root (uid 10001). | `docker-compose.yml` y `Dockerfile`. | Cumple |
| RNF-11 | Las conexiones fuera del PC van cifradas. | WSS/HTTPS con certificado. | — | Pendiente |

## Confiabilidad

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-12 | No se pierde el progreso. | Guardado atómico (`.tmp` + renombrar) cada 60 s y al cerrar; cuentas guardadas al registrarse. | `server_smoke`: "Estado restaurado desde user://smoke_save.json"; Docker: datos intactos tras `down`/`up` (10/11). | Cumple |
| RNF-13 | Las operaciones económicas son atómicas e idempotentes. | Si falta un recurso no cambia ningún saldo; la misma clave no abona dos veces. | `run_tests`: "apply rechaza saldos negativos", "rollback", "idempotencia". | Cumple |
| RNF-14 | El combate es reproducible. | Mismo ejército + misma semilla + misma `combat_version` ⇒ mismo resultado. | `run_tests`: determinismo y propiedad "el total de tropas nunca crece" en 300 combates aleatorios. | Cumple |
| RNF-15 | El servicio se recupera solo si falla. | Chequeo de salud WebSocket cada 10 s; `restart: unless-stopped`; la web espera a que el servidor esté sano. | `healthcheck.py`, `docker-compose.yml`; servidor `healthy` el 10/11. | Cumple |
| RNF-16 | El servidor soporta muchos jugadores a la vez. | Cientos de clientes concurrentes sin degradar el tick. | Hoy: 72 bots simulados + jugadores humanos; demo con 2 clientes (`Ejecutar_Demo_2_Clientes.bat`). | Parcial: falta prueba de carga. |

## Portabilidad y compatibilidad

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-17 | Un solo proyecto corre en varias plataformas. | Android (APK firmado), Windows (exe) y navegador (HTML5/WebAssembly); servidor dedicado en Linux (Docker). | APK v0.12.4, exe v0.12.4 y versión web en Docker. | Cumple |
| RNF-18 | Cliente y servidor rechazan versiones incompatibles. | Protocolo versionado `galactum-mvp-1`; guardados con `save_version` 5. | `hello` con otro protocolo recibe `PROTOCOL_MISMATCH`; un guardado de otra versión no se carga. | Cumple |
| RNF-19 | El mismo servidor sirve para jugar solo o en línea. | El servidor autoritativo se ejecuta embebido (sin red) o dedicado por WebSocket, sin cambiar su código. | `server_smoke` (embebido) y Docker/cliente WebSocket (dedicado). | Cumple |

## Mantenibilidad y capacidad de prueba

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-20 | El balance se ajusta sin tocar código. | Tropas, salas, investigación, ítems, xenoformas y eventos en `data/*.json`. | 18 catálogos JSON + `config_world.json`. | Cumple |
| RNF-21 | El código está organizado por responsabilidades. | Módulos `server/sss` (mundo, flotas, rallies), `server/sgm` (economía, progresión), `server/net` (red, cuentas), `client/` y `ui/`; GDScript tipado. | Estructura del repositorio y [arquitectura](../../docs/ARCHITECTURE.md). | Cumple |
| RNF-22 | Todo cambio se puede verificar automáticamente. | Suites sin interfaz gráfica; cada error corregido agrega una prueba de regresión. | 255 comprobaciones + prueba de humo, 0 fallas (26/11). | Cumple |
| RNF-23 | El balance del combate se mantiene dentro de rango. | Triángulo Infantería > Drones > Pilotos > Infantería con 60–75 % de victorias en N1–N5. | Arnés de 10.000 combates por enfrentamiento: 15/15 en rango (61,9–70,2 %). | Cumple |

## Usabilidad

| ID | Requisito | Criterio medible | Cómo se verifica | Estado |
|---|---|---|---|---|
| RNF-24 | El juego está en español e inglés. | Todos los textos de la interfaz traducidos; números con el formato de cada idioma (1.500 / 1,500). | `tools/check_i18n.py`; `run_tests` (formato de números). | Cumple |
| RNF-25 | La interfaz se adapta a la pantalla. | Legible en PC (desde 1280×720) y en relación de aspecto de teléfono (≈ 20:9). | Capturas en 1280×720 y 1560×720. | Cumple |
| RNF-26 | Las acciones imposibles se avisan antes de enviarlas. | Botones deshabilitados y costos en rojo cuando faltan recursos; mensajes de error del servidor como avisos. | Tienda, flotas, salas e investigación. | Cumple |
