# Retrospectivas de sprint — Galactum

Galactum · Equipo 3 (Mundo y Combate) · Proyecto APT, Duoc UC 2026 · Lucas Orellana, Mateo Orellana y Juan Castro.

## Formato

Al cierre de cada sprint de 2 semanas el equipo responde:

1. **¿Qué salió bien?** Lo que hay que mantener.
2. **¿Qué se puede mejorar?** Los problemas, sin buscar culpables.
3. **Acciones.** Compromisos concretos para el sprint siguiente, cada uno con su responsable.
4. **Seguimiento.** Si se cumplieron las acciones del sprint anterior.

> **Origen:** estas retrospectivas se consolidaron el 26/11/2026 a partir del historial de commits del repositorio técnico, del [Sprint Backlog](../../Fase%202/Evidencias%20Proyecto%20%28version%20Agil%29/Documento%2003%20-%20Sprint%20Backlog.md), del feedback docente del 26/10 y de la revisión de evidencias del 26/11. Los hechos de cada sprint son verificables en esas fuentes; las conclusiones y acciones deben ser revisadas y validadas por los tres integrantes.

---

## Sprint 1 — 31/08 al 13/09 · Base técnica (M0–M2)

**Entregado:** conexión cliente ↔ servidor por WebSocket con JSON (M0), núcleo del mundo con área de interés (M1) y viaje autoritativo de la Astronave (M2).

| Qué salió bien | Qué se puede mejorar |
|---|---|
| Se validó temprano una rebanada vertical completa (cliente ↔ servidor), lo que redujo el riesgo técnico más grande. | La mayoría de los commits se concentró en pocos días (03–04/09 y 13/09). |
| El contrato de mensajes quedó definido desde el inicio. | Las pruebas eran marcadores manuales (`M0_SMOKE_OK`), no suites automáticas. |
| Cada integrante tuvo un sistema propio (servidor de mundo, cliente, viaje). | Faltó documentar las decisiones a medida que se tomaban. |

**Acciones:**
- Acordar una Definition of Done que exija pruebas y documentación. Responsable: todo el equipo.
- Subir avances más pequeños y más seguidos. Responsable: cada integrante.

## Sprint 2 — 14/09 al 27/09 · Estabilización de M2

**Entregado:** corrección de la carga de `TravelMath` en el servidor.

| Qué salió bien | Qué se puede mejorar |
|---|---|
| El error de carga se detectó y corrigió al día siguiente del cierre de M2. | El sprint tuvo un solo commit: la estabilización consumió el tiempo y no se avanzó en el backlog. |
| | No se planificó tiempo para corregir errores, así que la corrección desplazó a las funcionalidades. |

**Seguimiento:** la Definition of Done está documentada en el [Documento 04](../../Fase%202/Evidencias%20Proyecto%20%28version%20Agil%29/Documento%2004%20-%20Definition%20of%20Done.md). Los avances siguieron siendo poco frecuentes.

**Acciones:**
- Reservar en cada sprint una parte de la capacidad para corregir errores.
- Dividir las tareas grandes (minería, combate) en partes que se puedan terminar en pocos días.

## Sprint 3 — 28/09 al 11/10 · Sin entregas

**Entregado:** sin commits en el repositorio técnico.

| Qué salió bien | Qué se puede mejorar |
|---|---|
| El equipo se preparó para M3: diseño de minería y combate. Se refleja en el sprint siguiente, cuando el diseño de asteroides se propuso e implementó el mismo día. | No quedó registro verificable del avance: el trabajo que no está en Git no se puede evaluar. |
| | No hubo una revisión intermedia que detectara a tiempo que el sprint terminaba sin entregas. |

**Seguimiento:** las acciones del sprint 2 no se cumplieron; las tareas siguieron siendo grandes.

**Acciones:**
- Hacer un punto de control semanal: qué hice, qué haré y qué me bloquea.
- Subir el trabajo en progreso a una rama, aunque no esté terminado.

## Sprint 4 — 12/10 al 25/10 · M3: minería, combate, xenoformas y nave

**Entregado:**
- Asteroides y minería con cancelación por combate (Juan).
- Rebanada vertical de combate (Mateo).
- Representación de la nave y base de las xenoformas (Lucas).
- Documentación de M2 y M3, y APK del MVP el 25/10.

| Qué salió bien | Qué se puede mejorar |
|---|---|
| Juan, integrado en la Fase 2, entregó su primera funcionalidad completa. | Casi todo se subió el mismo día (14/10), lo que hizo riesgosa la integración. |
| Los tres integrantes trabajaron en paralelo sobre sistemas distintos sin conflictos graves. | El APK se generó al final del sprint, sin tiempo para probarlo con calma. |
| Se documentó el estado de M2 y M3 en el repositorio. | |

**Seguimiento:** se retomó el avance después del sprint sin entregas. El punto de control semanal no quedó registrado.

**Acciones:**
- Integrar en la rama principal apenas una parte funcione, no al final.
- Preparar un guion de demostración y probarlo antes de cada entrega.

## Sprint 5 — 26/10 al 08/11 · MVP v0.12 y feedback docente

**Entregado:**
- MVP v0.12 completo (03/11): lógica, catálogos, interfaz Android/PC, pruebas y lanzadores.
- Formato de números por idioma, HUD opaco y corrección de importación.

**Feedback del 26/10:** 7 errores visibles en la demo y 9 funcionalidades pendientes.

| Qué salió bien | Qué se puede mejorar |
|---|---|
| El MVP quedó jugable de punta a punta en PC y Android, con servidor embebido o dedicado. | Los errores los encontró el docente en la demo y no nuestras pruebas: faltaban pruebas de interfaz. |
| Se incorporaron suites automáticas del servidor y del resolver de combate. | El alcance comprometido en la Fase 1 superaba lo entregado (9 funcionalidades pendientes). |

**Seguimiento:** se integró de forma continua el 03/11. El guion de demo existía, pero no cubría los casos que fallaron.

**Acciones:**
- Por cada error reportado, una prueba de regresión que falle antes del arreglo y pase después.
- Planificar las 9 funcionalidades pendientes como fases independientes, cada una con sus pruebas.

## Sprint 6 — 09/11 al 22/11 · Feedback, funcionalidades y Docker

**Entregado:**
- Los 7 errores corregidos con pruebas (24 comprobaciones) y las 9 funcionalidades (207 comprobaciones en total).
- Docker Compose (servidor + web), verificado.
- Cuentas con JWT y modo "JUGAR CON CUENTA".
- APK y ejecutable de Windows v0.12.4.
- Informes PDF, video de demo y notas del parche.

| Qué salió bien | Qué se puede mejorar |
|---|---|
| Se cumplieron las dos acciones del sprint 5: cada error tiene su prueba y cada fase sus comprobaciones. | La carga se concentró en pocos días y en pocos integrantes, como muestra el historial de commits. |
| Las pruebas automáticas detectaron errores nuevos antes de publicarlos (por ejemplo, el Festival de la Flota). | La organización del repositorio de evidencias quedó atrasada respecto del código: la revisión docente del 26/11 encontró documentos faltantes o con nombres distintos a los esperados. |
| El docente puede ejecutar el juego con un solo comando (Docker) o instalar el APK. | El uso de un asistente de IA aceleró el trabajo, pero exige revisar cada cambio y mantener las pruebas al día. |

**Seguimiento:** acciones del sprint 5 cumplidas.

**Acciones:**
- Mantener una lista de verificación de evidencias por fase, con los nombres exactos que pide la asignatura, y revisarla al cierre de cada sprint.
- Repartir la preparación de la presentación final entre los tres integrantes.
- Subir la documentación junto con el código, no al final.

---

## Tendencias

| Tema | Sprints 1–4 | Sprints 5–6 |
|---|---|---|
| Pruebas | Marcadores manuales | Suites automáticas: 255 comprobaciones, 0 fallas |
| Ritmo de entrega | Irregular (un sprint sin commits) | Continuo, pero concentrado en pocos días |
| Integración | Al final del sprint | Por funcionalidad, con pruebas |
| Documentación | Atrasada | Al día en lo técnico; las evidencias académicas requirieron una regularización |
