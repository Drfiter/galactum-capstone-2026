# Documento 06 — Plan de Pruebas

Galactum: plan, casos y resultados de las pruebas del proyecto.

Galactum · Equipo 3 (Mundo y Combate) · Proyecto APT, Duoc UC 2026 · Lucas Orellana, Mateo Orellana y Juan Castro.

**Última ejecución: 06/12/2026.** Godot 4.6.2, repositorio técnico Drfiter/galactum, carpeta `mvp-v0.12/`, commit `d20e297` (versión 0.12.8). Salidas completas en [resultados_2026-12-06](../../Documentacion/Pruebas/resultados_2026-12-06/). Ejecución anterior (26/11/2026, v0.12.4) en [resultados_2026-11-26](../../Documentacion/Pruebas/resultados_2026-11-26/).

## 1. Objetivo

Comprobar que el servidor autoritativo y el cliente de Galactum cumplen las funcionalidades del MVP y los requisitos no funcionales ([RNF](../../Documentacion/Requisitos%20No%20Funcionales/Requisitos_No_Funcionales_Galactum.md)), y evitar que un cambio rompa lo que ya funcionaba.

## 2. Alcance

| Incluido | Fuera de alcance (MVP) |
|---|---|
| Resolver de combate, economía, colas, minería, caza, PvP, galaxia, alianzas, Asedio, progresión, LiveOps, Expediciones, endgame, naves y cuentas JWT | Pruebas de carga con cientos de clientes concurrentes |
| Regresión de los errores del feedback del 26/10/2026 y de los corregidos después | Medición de FPS y batería en teléfonos reales |
| Balance del triángulo de tropas (N1–N5) | Pagos reales |
| Despliegue con Docker (build, salud, persistencia) | HTTPS/WSS fuera del PC |

## 3. Estrategia

- **Pruebas unitarias del núcleo puro.** El resolver de combate y la economía no dependen de la red ni de la interfaz, así que se prueban directamente. El resolver se desarrolló con TDD.
- **Pruebas basadas en propiedades.** Se ejecutan cientos de combates aleatorios y se exige que se cumpla una regla. Por ejemplo, el total de tropas nunca crece después de un combate.
- **Prueba de humo del servidor completo.** Recorre el bucle del juego avanzando el reloj: recolectar, minar, cazar, espiar, atacar, entrenar, mejorar, investigar, guardar y restaurar.
- **Pruebas de regresión.** Cada error corregido agrega una prueba que falla sin el arreglo y pasa con él.
- **Pruebas de funcionalidades.** Hay comprobaciones para cada una de las 9 fases agregadas tras el feedback y para las mejoras posteriores.
- **Arnés de balance.** Simula 10.000 combates por enfrentamiento y exige entre 60 % y 75 % de victorias para la tropa favorecida.
- **Verificación de despliegue.** Docker Compose: construcción, chequeo de salud, acceso web, cuentas a través de nginx y persistencia.
- **Pruebas manuales de interfaz.** Recorrido guiado en PC (1280×720) y en relación de aspecto de teléfono (1560×720), con capturas.

Todas las suites automáticas corren **sin interfaz gráfica** (`--headless`), en segundos, y se lanzan en Windows con `Ejecutar_Pruebas.bat`.

## 4. Criterios de aceptación

- 0 comprobaciones fallidas en las suites automáticas.
- El arnés de balance termina con `RESULTADO: BALANCE OK` (15/15 enfrentamientos entre 60 % y 75 %).
- El servidor en Docker queda `healthy` y conserva cuentas y partidas tras `docker compose down` / `up`.
- Una funcionalidad solo se considera terminada si tiene sus pruebas y pasan (Definition of Done).

## 5. Suites y resultados (06/12/2026)

| Suite | Comando (desde `mvp-v0.12/`) | Qué cubre | Resultado | Salida |
|---|---|---|---|---|
| Canónicas | `godot --headless --path . res://tests/run_tests.tscn` | Resolver de combate, economía (saldos, rollback, idempotencia), heridos, producción y formato de números | **24 OK, 0 fallidas** | [run_tests.txt](../../Documentacion/Pruebas/resultados_2026-12-06/run_tests.txt) |
| Bucle completo | `godot --headless --path . res://tests/server_smoke.tscn` | Servidor completo de punta a punta, guardar y restaurar | **FAILURES=0** | [server_smoke.txt](../../Documentacion/Pruebas/resultados_2026-12-06/server_smoke.txt) |
| Regresión | `godot --headless --path . res://tests/feedback_checks.tscn` | Los 7 errores del feedback del 26/10, audio y música, naves de la flota y chat de alianza | **43 OK, 0 fallidas** | [feedback_checks.txt](../../Documentacion/Pruebas/resultados_2026-12-06/feedback_checks.txt) |
| Funcionalidades | `godot --headless --path . res://tests/features_checks.tscn` | Las 9 fases, regresiones y mejora general | **214 OK, 0 fallidas** | [features_checks.txt](../../Documentacion/Pruebas/resultados_2026-12-06/features_checks.txt) |
| Balance | `godot --headless --path . res://tools/balance_harness.tscn -- --n=10000` | Triángulo de tropas N1–N5 | **15/15 en rango (61,9–70,2 %)**. Ejecutado el 10/11; los catálogos de tropas y el resolver no cambiaron desde entonces | [balance_harness_10000_2026-11-10.txt](../../Documentacion/Pruebas/resultados_2026-12-06/balance_harness_10000_2026-11-10.txt) |
| Docker | `docker compose up -d --build` + cliente WebSocket de prueba | Build, salud, web, cuentas por `/ws`, rechazo sin cuenta, persistencia | **Verificado el 10/11**; configuración validada el 26/11 | [Docker](../../Documentacion/Docker/VERIFICACION_2026-11-26.md) |

**Total automático: 281 comprobaciones + prueba de humo, 0 fallas.**

Comprobaciones de la suite de funcionalidades por fase:

| Fase | Comprobaciones |
|---|---|
| 1 · Tripulantes en flotas | 16 |
| 2 · Comandante | 21 |
| 3 · Armería y equipamiento | 16 |
| 4 · Alianzas | 19 |
| 4 · Asedio y refuerzos | 16 |
| 5 · Progresión | 25 |
| 6 · LiveOps | 22 |
| 7 · Expediciones | 27 |
| 8 · Endgame | 26 |
| 9 · Cuentas (registro, login, JWT) | 21 |
| Regresión: preferencias del título | 1 |
| Mejora general | 4 |
| **Total** | **214** |

## 6. Casos de prueba destacados

| ID | Caso | Entrada | Resultado esperado | Suite | Estado |
|---|---|---|---|---|---|
| CP-01 | Combate determinista | Mismos ejércitos y misma semilla, dos veces | Resultado idéntico | run_tests | OK |
| CP-02 | Conservación de tropas | 300 combates aleatorios | Nunca hay más tropas después que antes | run_tests | OK |
| CP-03 | Triángulo de tropas | Infantería vs Drones, Drones vs Pilotos, Pilotos vs Infantería | La favorecida gana con +30 % | run_tests | OK |
| CP-04 | Saldo insuficiente | Gastar más de lo que se tiene | `Eco.apply` devuelve falso y ningún saldo cambia | run_tests | OK |
| CP-05 | Idempotencia | Abonar dos veces con la misma clave | Se abona una sola vez | run_tests | OK |
| CP-06 | Minería | Enviar flota a un asteroide libre | Ack, la flota mina y entrega recursos | server_smoke | OK |
| CP-07 | Guardar y restaurar | Guardar, reiniciar el servidor | El estado se restaura igual | server_smoke | OK |
| CP-08 | Registro de cuenta | Usuario nuevo con contraseña válida | Cuenta con salt y hash PBKDF2, token JWT válido | features_checks | OK |
| CP-09 | Token alterado | JWT con la firma modificada | La firma no valida; el servidor responde `AUTH_INVALID_TOKEN` | features_checks | OK |
| CP-10 | Fuerza bruta | 5 contraseñas incorrectas seguidas | Cuenta bloqueada 5 minutos | features_checks | OK |
| CP-11 | Renovación de sesión | Usar un token de renovación | Se emite uno nuevo y el anterior deja de servir | features_checks | OK |
| CP-12 | Refuerzos en camino | Enviar un segundo refuerzo a una nave aliada casi llena | No se supera la capacidad | features_checks | OK |
| CP-13 | Acciones de depuración | Enviar una intención `debug_` al servidor dedicado | Rechazada | features_checks | OK |
| CP-14 | Compra de nave sin recursos | Comprar una nave sin Materia Oscura | Rechazada, sin cambios | feedback_checks | OK |
| CP-15 | Persistencia en Docker | `docker compose down` y `up` | La cuenta sigue existiendo | Docker (10/11) | OK |

## 7. Trazabilidad con los requisitos no funcionales

| RNF | Casos o suites |
|---|---|
| RNF-02, RNF-03 (desempeño) | server_smoke del 06/12: `world gen ms=87`, `player_view bytes=16446` |
| RNF-05 a RNF-08 (seguridad) | CP-08 a CP-11, CP-13 |
| RNF-12 a RNF-14 (confiabilidad) | CP-01, CP-02, CP-04, CP-05, CP-07, CP-15 |
| RNF-22, RNF-23 (mantenibilidad) | Todas las suites; arnés de balance |
| RNF-24 (idiomas) | run_tests: formato de números en español e inglés |

## 8. Defectos cubiertos por pruebas de regresión

| Fecha | Defecto | Prueba | Estado |
|---|---|---|---|
| 09/11 | Los 7 errores del feedback del 26/10 (tarjeta de objetivo, coordenadas, textos internos, etiquetas de la nave, chat de alianza, audio, nombre de bot) | feedback_checks | Corregidos |
| 10/11 | El Festival de la Flota dejaba de sumar aportes fuera de los Eventos de Singularidad | features_checks (Fase 6) | Corregido |
| 10/11 | En Temporada de Caza la interfaz mostraba un coste de Energía distinto al que cobraba el servidor | features_checks | Corregido |
| 12/11 | Guardar el volumen en el título borraba el idioma elegido | Regresión: preferencias del título | Corregido |
| 12/11 | La ventana de flota estimaba mal la llegada con la formación Cuña | features_checks | Corregido |
| 13/11 | Los refuerzos en camino no contaban para la capacidad de la nave aliada | features_checks (Asedio y refuerzos) | Corregido |
| 29/11 | Mejora general: reclamos guardados tras recargar, escudo al atacar, permisos R4/R5 y acciones `debug_` en el servidor dedicado | features_checks (Mejora general) | Corregidos |

## 9. Pendientes

- Prueba de carga con muchos clientes WebSocket simultáneos.
- Medición de rendimiento en un teléfono Android real.
- Integración continua para que las suites se ejecuten en cada cambio subido a GitHub.

## 10. Notas sobre las salidas

Los avisos `ObjectDB instances leaked at exit` y `resources still in use at exit` del final de algunas salidas los emite Godot al cerrar el proceso de prueba. El mensaje `Parent node is busy setting up children` de la suite de funcionalidades aparece cuando la prueba del título crea la música sin una escena activa. Ninguno es una falla de las pruebas.

Historial de ejecuciones anteriores: [docs/TESTING.md](../../docs/TESTING.md).
