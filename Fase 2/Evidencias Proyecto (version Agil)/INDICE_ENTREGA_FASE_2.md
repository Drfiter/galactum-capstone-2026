# Índice de entrega documental — Fase 2

Galactum · Equipo 3 · Duoc UC · MVP v0.12.

## Entregables grupales

En `../Evidencias Grupales/` se encuentran:

- `2.4_GuiaEstudiante_Fase_2_DesarrolloProyecto_APT_Galactum.docx`: desarrollo del proyecto.
- `2.6_GuiaEstudiante_Fase_2_Informe_Final_Proyecto_APT_Galactum.docx`: informe final.
- `2_4_Student_Guide_Phase_2_Project_Development_APT_Galactum.docx`: versión en inglés de la guía 2.4.
- `2_6_Student_Guide_Phase_2_Final_Report_APT_Galactum.docx`: versión en inglés de la guía 2.6.

## Evidencias técnicas de esta carpeta

Organizadas en dos subcarpetas: [Evidencias de Documentación](Evidencias%20de%20Documentacion/) y [Evidencias de Sistema (Aplicación / Base de Datos)](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/).


- [Documentación de Galactum](Evidencias%20de%20Documentacion/Evidencias_Documentacion_Galactum.docx).
- [Sistema, aplicación y persistencia](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/Evidencias_Sistema_Aplicacion_y_BaseDeDatos_Galactum.docx).
- [Evidencia de dockerización](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/Evidencia_Dockerizacion_Galactum.docx): ocho capturas reales y prueba de detención/inicio.
- [Operación local con Docker](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/OPERACION_DOCKER.md).
- [Registro de verificación](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/REGISTRO_VERIFICACION_DOCKER.md).

Las capturas están incorporadas en los Word. Esta entrega contiene documentación académica; el código del juego se mantiene en su repositorio técnico. La presentación de la Fase 2 está en [Evidencias Grupales](../Evidencias%20Grupales/Presentacion%20Proyecto.pptx) (agregada el 26/11/2026).

## Revisión antes de evaluación

El contenido y la estructura XML de los Word fueron comprobados. Sigue pendiente revisar visualmente la paginación en Word, así como confirmar con el equipo los campos académicos que requieran validación. Las traducciones cubren exclusivamente las guías 2.4 y 2.6.

## Arquitectura — complemento del 4 de noviembre

- [Vista Lógica](Arquitectura/Vista_Logica_Galactum.md), [SVG](Arquitectura/Diagramas/Vista_Logica_Galactum.svg), [PNG](Arquitectura/Diagramas/Vista_Logica_Galactum.png) y [editable diagrams.net](Arquitectura/Diagramas/Vista_Logica_Galactum.drawio).
- [Diagrama de Componentes](Arquitectura/Diagrama_Componentes_Galactum.md), [SVG](Arquitectura/Diagramas/Diagrama_Componentes_Galactum.svg), [PNG](Arquitectura/Diagramas/Diagrama_Componentes_Galactum.png) y [editable diagrams.net](Arquitectura/Diagramas/Diagrama_Componentes_Galactum.drawio).
- [Word de arquitectura consolidado](Arquitectura/Arquitectura_Galactum_Vista_Logica_y_Componentes.docx).
- [Diagnóstico y fuentes](Arquitectura/DIAGNOSTICO_Y_FUENTES.md), [Docker](Arquitectura/CORRESPONDENCIA_DOCKER.md) y [guía de exposición](Arquitectura/REVISION_Y_EXPOSICION.md).
- [Aporte individual de Juan Castro](../Evidencias%20Individuales/Juan_Castro_Arquitectura_Fase2.md).

El registro de revisión de arquitectura detalla sus comprobaciones; no extiende automáticamente esa validación visual a los Word anteriores. La configuración Docker original sigue pendiente de cotejo directo. No se ejecutaron pruebas nuevas del juego para este complemento.

## Actualización del 10 de noviembre

- [Documento 03 - Sprint Backlog](Documento%2003%20-%20Sprint%20Backlog.md), reconstruido desde el historial de commits del repositorio técnico.
- La configuración Docker citada arriba quedó versionada en el repositorio técnico (commit `aa375ad`) y se verificó nuevamente: [registro del 10/11](../../Fase%203/Evidencias%20Proyecto/REGISTRO_VERIFICACION_DOCKER_2026-11-10.md).
- Las evidencias posteriores a la Fase 2 (informes del feedback, video de demo y pruebas) están en [Fase 3](../../Fase%203/).

## Actualización del 26 de noviembre

Regularización según la revisión docente de evidencias:

- Las evidencias técnicas se ordenaron en las subcarpetas [Evidencias de Documentación](Evidencias%20de%20Documentacion/) y [Evidencias de Sistema (Aplicación / Base de Datos)](Evidencias%20de%20Sistema%20%28Aplicacion%20y%20Base%20de%20Datos%29/).
- Se agregó la [Presentación Proyecto de la Fase 2](../Evidencias%20Grupales/Presentacion%20Proyecto.pptx).
- La documentación técnica del proyecto quedó en la carpeta [Documentacion](../../Documentacion/README.md) de la raíz: retrospectivas, modelo de datos con diagrama, requisitos no funcionales, Docker (`Dockerfile`, `docker-compose.yml`, `.env.example`), pruebas e innovación.

## Actualización del 6 de diciembre

- [Documento 06 - Plan de Pruebas](Documento%2006%20-%20Plan%20de%20Pruebas.docx) ([Markdown](Documento%2006%20-%20Plan%20de%20Pruebas.md)): plan, estrategia, criterios de aceptación, casos de prueba, trazabilidad con los requisitos no funcionales y resultados ejecutados el 06/12/2026 sobre la versión 0.12.8 (281 comprobaciones + prueba de humo, 0 fallas).
