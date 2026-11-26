# Evidencias de sistema (Aplicación / Base de datos) — Fase 2

Galactum · Equipo 3 · MVP v0.12.

## Aplicación

| Archivo | Contenido |
|---|---|
| [Evidencias_Sistema_Aplicacion_y_BaseDeDatos_Galactum.docx](./Evidencias_Sistema_Aplicacion_y_BaseDeDatos_Galactum.docx) | **Parte A:** la aplicación funcionando (inicio bilingüe, entrada a la partida, mapa, minería de cobre y caza de xenoforma) con capturas del 03/11/2026. **Parte B:** almacenamiento real (catálogos y estado en JSON). |
| [Evidencia_Dockerizacion_Galactum.docx](./Evidencia_Dockerizacion_Galactum.docx) | Despliegue con Docker: servicios, imágenes, puertos, volumen y prueba de detención/inicio, con ocho capturas. |
| [OPERACION_DOCKER.md](./OPERACION_DOCKER.md) | Cómo levantar, detener y respaldar el sistema con Docker. |
| [REGISTRO_VERIFICACION_DOCKER.md](./REGISTRO_VERIFICACION_DOCKER.md) | Registro de la verificación Docker de la Fase 2. |

## Base de datos

Galactum guarda su estado en un documento JSON en vez de en una base relacional. El diagrama y la justificación están en el [Modelo de datos](../../../Documentacion/Modelo%20de%20Datos/README.md):

![Modelo de datos](../../../Documentacion/Modelo%20de%20Datos/Modelo_de_Datos_Galactum.png)

## Relacionado

- Archivos Docker (`Dockerfile`, `docker-compose.yml`, `.env.example`): [Documentacion/Docker](../../../Documentacion/Docker/README.md).
- Verificación Docker posterior (10/11/2026): [Fase 3](../../../Fase%203/Evidencias%20Proyecto/REGISTRO_VERIFICACION_DOCKER_2026-11-10.md).
- Video de la aplicación (1:33): [Fase 3](../../../Fase%203/Evidencias%20Proyecto/Galactum_demo_MVP_v0.12_2026-11-10.mp4).
