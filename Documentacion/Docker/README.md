# Docker — Galactum MVP v0.12

Galactum se ejecuta en dos contenedores orquestados con Docker Compose:

| Servicio | Imagen | Qué hace | Puerto |
|---|---|---|---|
| `server` | `galactum-server:0.12` | Servidor dedicado autoritativo (Godot 4.6.2 sin interfaz). Guarda cuentas, mundo y jugadores en el volumen `galactum-data` (`/data`). | `127.0.0.1:9100` (WebSocket) |
| `web` | `galactum-web:0.12` | nginx sirve el cliente HTML5/WebAssembly y reenvía `/ws` al servidor. | `127.0.0.1:8080` |

```text
 Navegador ──http :8080──▶ web (nginx) ──/ws──▶ server :9100 ──▶ volumen galactum-data
 PC / Android ─────────────── ws :9100 ─────────▶ server
```

## Archivos de esta carpeta

| Archivo | Para qué sirve |
|---|---|
| [`Dockerfile`](./Dockerfile) | Construcción en etapas: `base` (Godot + proyecto importado), `server`, `webexp` (exporta a HTML5) y `web` (nginx). El servidor corre como usuario sin privilegios (uid 10001) y tiene chequeo de salud. |
| [`docker-compose.yml`](./docker-compose.yml) | Levanta `server` y `web`, el volumen de datos y los puertos (solo en `127.0.0.1`). `web` espera a que `server` esté sano. |
| [`.env.example`](./.env.example) | Plantilla de variables. `GALACTUM_JWT_SECRET` firma los tokens JWT; el `.env` real no se sube a Git. |
| [`nginx.conf`](./nginx.conf) | Sirve el cliente web con los tipos `.wasm`/`.pck`, compresión y cabeceras de seguridad, y hace de proxy WebSocket en `/ws`. |
| [`healthcheck.py`](./healthcheck.py) | Chequeo de salud: hace un handshake WebSocket real contra el servidor cada 10 s. |
| [`.dockerignore`](./.dockerignore) | Excluye del contexto la caché de Godot, compilaciones, APK y el `.env`. |

Son copias exactas de los archivos versionados en el repositorio técnico **Drfiter/galactum** (`mvp-v0.12/compose.yaml` y `mvp-v0.12/docker/`). La única diferencia es que este `docker-compose.yml` toma el código directamente desde ese repositorio (`context: https://github.com/Drfiter/galactum.git#main:mvp-v0.12`), así que puede ejecutarse desde esta carpeta sin clonar el juego.

## Cómo levantarlo

Requisito: Docker Desktop (Windows/macOS) o Docker Engine con Compose (Linux).

```powershell
cd Documentacion/Docker
copy .env.example .env      # en Linux/macOS: cp .env.example .env
# Editar .env y completar GALACTUM_JWT_SECRET con 32 caracteres o más:
#   python -c "import secrets; print(secrets.token_urlsafe(48))"
docker compose up -d --build
docker compose ps           # server debe aparecer "healthy"
```

Abrir http://localhost:8080 → **Servidor dedicado** → usuario y contraseña → **Crear cuenta** (la primera vez) o **Entrar**.

Detener sin perder datos: `docker compose down`. Borrar también los datos: `docker compose down -v`.

La primera construcción descarga Godot 4.6.2 (~70 MB) y sus plantillas de exportación (~1,2 GB, de las que solo se conservan las de web), por lo que tarda varios minutos.

## Verificación

- 10/11/2026: build, salud, cliente web, cuentas por nginx, rechazo sin cuenta y persistencia tras `down`/`up`. Registro: [REGISTRO_VERIFICACION_DOCKER_2026-11-10.md](../../Fase%203/Evidencias%20Proyecto/REGISTRO_VERIFICACION_DOCKER_2026-11-10.md) y salida en [docs/pruebas](../../docs/pruebas/docker_verificacion_2026-11-10.txt).
- 26/11/2026: `docker compose config` valida este archivo. Resultado de la construcción desde el repositorio remoto: ver [VERIFICACION_2026-11-26.md](./VERIFICACION_2026-11-26.md).
- Fase 2: [Evidencia de dockerización](../../Fase%202/Evidencias%20Proyecto%20%28version%20Agil%29/Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/Evidencia_Dockerizacion_Galactum.docx) con capturas.

## Seguridad

- El secreto de los JWT solo entra por variable de entorno; Compose se niega a arrancar si falta.
- Los puertos se publican únicamente en `127.0.0.1`. Para exponer el servidor fuera del PC falta un proxy con HTTPS/WSS (pendiente del proyecto).
- El contenedor del servidor no corre como root.
