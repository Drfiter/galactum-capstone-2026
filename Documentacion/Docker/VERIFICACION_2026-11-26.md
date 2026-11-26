# Verificación de la configuración Docker — 26/11/2026

Comprobaciones hechas en Linux con Docker Engine 29.9.2 y Docker Compose v5.6.1.

| Comprobación | Resultado |
|---|---|
| `docker compose config` sobre `docker-compose.yml` con `GALACTUM_JWT_SECRET` definido | Válido |
| `docker compose config` sin `GALACTUM_JWT_SECRET` | Rechazado, como se espera: `required variable GALACTUM_JWT_SECRET is missing a value` |
| Compose descarga el contexto remoto `https://github.com/Drfiter/galactum.git#main:mvp-v0.12` | Correcto (commit `14cc268` de `main`) |
| Construcción completa desde el contexto remoto | No completada: Docker Hub respondió `429 Too Many Requests` al pedir la imagen base `python:3.12-slim-bookworm` (límite de descargas anónimas del entorno de prueba, no del proyecto) |

Extracto de la salida:

```text
#2 [internal] load git source https://github.com/Drfiter/galactum.git#main:mvp-v0.12
#2 0.515 14cc2689347893f524ca695089a9bf0f346f39e4	refs/heads/main
#5 [internal] load metadata for docker.io/library/python:3.12-slim-bookworm
#5 ERROR: unexpected status from HEAD request to https://registry-1.docker.io/v2/library/python/manifests/3.12-slim-bookworm: 429 Too Many Requests
```

El `Dockerfile`, `nginx.conf`, `healthcheck.py`, `.env.example` y `.dockerignore` son idénticos a los del repositorio técnico, cuya construcción y funcionamiento completos se verificaron el 10/11/2026: build de ambas imágenes, servidor `healthy`, cliente web, cuentas por nginx `/ws`, rechazo de conexiones sin cuenta y persistencia tras `docker compose down` / `up` ([registro](../../Fase%203/Evidencias%20Proyecto/REGISTRO_VERIFICACION_DOCKER_2026-11-10.md)).

Pendiente: repetir `docker compose up -d --build` desde esta carpeta en un equipo con acceso normal a Docker Hub (por ejemplo, el PC de la presentación).
