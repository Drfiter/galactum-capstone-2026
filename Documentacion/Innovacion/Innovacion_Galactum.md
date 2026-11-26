# Innovación — Galactum MVP v0.12

Galactum · Equipo 3 (Mundo y Combate) · Proyecto APT, Duoc UC 2026 · Lucas Orellana, Mateo Orellana y Juan Castro.

## Contexto

Los juegos de estrategia espacial multijugador para móviles suelen depender de servidores propietarios, bases de datos administradas y equipos grandes. En la Fase 1 nos comprometimos a construir el mundo en tiempo real y la interacción cliente-servidor de Galactum con un equipo de tres personas, un motor de código abierto (Godot) y sin servicios pagados. Las innovaciones de este documento son las decisiones que lo hicieron posible. Cada una se puede comprobar en el código o en las pruebas.

## 1. Un mismo servidor para jugar solo y en línea

**Qué es.** El servidor autoritativo (`GameServer`) es el mismo código en los dos modos de juego:

- **Embebido:** corre dentro del juego, sin red, para jugar solo.
- **Dedicado:** corre como proceso aparte por WebSocket, para varios jugadores. Puede ir en un PC o en Docker.

El cliente no sabe cuál de los dos tiene delante: en ambos casos envía las mismas intenciones y recibe los mismos mensajes.

**Por qué es innovador.** Lo habitual es tener una lógica "offline" en el cliente y otra en el servidor, que terminan comportándose distinto. Aquí hay una sola fuente de verdad. Las pruebas del servidor validan a la vez el juego offline y el online, y no hay que mantener dos implementaciones.

**Evidencia.** `server_smoke` usa el modo embebido. La verificación Docker y "JUGAR CON CUENTA" usan el mismo código con cuentas obligatorias (`require_auth`).

## 2. Combate determinista y versionado

**Qué es.** El resolver de combate es una función pura. Recibe los dos ejércitos, una semilla y una `combat_version` y devuelve siempre el mismo resultado, junto con el registro de cada ronda.

**Por qué es innovador.**

- **Repeticiones sin video:** el cliente reproduce la batalla a partir del registro, sin descargar una grabación.
- **Disputas:** cualquier combate se puede volver a calcular para resolver una disputa.
- **Cambios de balance seguros:** al cambiar la fórmula se sube la versión, y los informes antiguos siguen siendo válidos.

**Evidencia.** `run_tests`: "determinismo: mismo input + seed ⇒ mismo resultado" y la propiedad "el total de tropas nunca crece" sobre 300 combates aleatorios.

## 3. Balance basado en datos y validado por simulación

**Qué es.** Todo el balance vive en 18 catálogos JSON: tropas, salas, investigación, ítems, tripulantes, Armería, xenoformas y eventos. Un arnés simula 10.000 combates por enfrentamiento para comprobar que el triángulo Infantería > Drones > Pilotos > Infantería queda entre 60 % y 75 % de victorias en los cinco niveles.

**Por qué es innovador.** Un diseñador puede ajustar números sin programar, y una herramienta automática dice si el cambio rompió el balance antes de publicarlo. El balance se trata como un requisito que se prueba, no como una opinión.

**Evidencia.** Arnés de balance: 15/15 enfrentamientos en rango (61,9–70,2 %).

## 4. Libro contable de recursos con idempotencia

**Qué es.** Todo cambio de recursos pasa por `Eco.apply`:

1. Primero valida todos los saldos. Si falta uno, no cambia nada.
2. Registra cada movimiento con su motivo.
3. Acepta una clave de idempotencia para que la misma operación (por ejemplo, la entrega de una flota) nunca se pague dos veces.

**Por qué es innovador.** Lleva al juego prácticas de los sistemas financieros: atomicidad, auditoría e idempotencia. Así se evitan duplicaciones de recursos por reintentos de red y se puede explicar cada saldo.

**Evidencia.** `run_tests`: "apply rechaza saldos negativos", "rollback: ningún saldo cambia si la operación falla" e "idempotencia: la misma clave no abona dos veces". Modelo de datos: entidad MOVIMIENTO_ECONOMICO.

## 5. Cuentas seguras sin servicios externos

**Qué es.** El registro, el inicio de sesión y las sesiones están implementados dentro del propio servidor, solo con la criptografía de Godot:

- **Contraseñas:** PBKDF2-HMAC-SHA256 con salt.
- **Sesiones:** tokens JWT HS256 de 15 minutos y tokens de renovación de 30 días, rotados y guardados como hash.
- **Fuerza bruta:** bloqueo después de 5 intentos fallidos.

El modo **"JUGAR CON CUENTA"** muestra en pantalla cada paso:

1. El hash.
2. Las tres partes del JWT, con su contenido decodificado.
3. La validación de la firma.

Además, un botón altera el token para mostrar en vivo cómo lo rechaza el servidor.

**Por qué es innovador.** No depende de un proveedor de identidad pagado ni de una base de datos aparte, y cumple las buenas prácticas de almacenamiento de credenciales. La demostración visual convierte un mecanismo invisible en algo que se puede explicar y evaluar.

**Evidencia.** `features_checks` (Fase 9, 21 comprobaciones) y `ui/account_demo.gd`.

## 6. Replicación por área de interés con versiones

**Qué es.** Cada entidad del mapa tiene un número de versión (`rev`). Cada cliente recibe solo lo que está dentro de su radio de visión (máximo 90 casillas) y, después, solo las entidades cuya versión cambió.

**Por qué es innovador.** El tráfico no crece con el tamaño del mapa (3.372 entidades por sistema). La vista inicial de un jugador pesa unos 16 KB, lo que hace viable el juego en redes móviles.

**Evidencia.** `server_smoke`: `player_view bytes=16278`.

## 7. Un proyecto, cuatro plataformas, un comando para desplegar

**Qué es.** Desde un único proyecto de Godot se publica:

- un APK firmado para Android;
- un ejecutable para Windows;
- una versión web en WebAssembly;
- el servidor dedicado sin interfaz para Linux, dentro de Docker.

`docker compose up` levanta el servidor y la web con chequeo de salud, volumen de datos y secretos fuera del repositorio.

**Por qué es innovador.** Un equipo pequeño puede entregar y demostrar el juego en cualquier dispositivo, y el docente puede ejecutarlo con un solo comando.

**Evidencia.** `releases/` del repositorio técnico, [Docker](../Docker/README.md).

## 8. Uso responsable de un asistente de programación con IA

**Qué es.** En la Fase 3 el equipo usó un asistente de programación con IA para acelerar las correcciones y las nuevas funcionalidades. Se trabajó con una regla: ningún cambio se integra sin una prueba automática que lo respalde y sin que todas las suites pasen. Los commits con asistencia quedan identificados con una línea `Co-Authored-By`.

**Por qué es innovador.** Muestra una forma de incorporar IA al desarrollo sin perder control de calidad ni trazabilidad. La IA propone, las pruebas verifican y el historial de Git deja claro qué se hizo con asistencia.

**Evidencia.** Historial de commits del 09 al 12/11 y [Sprint Backlog](../../Fase%202/Evidencias%20Proyecto%20%28version%20Agil%29/Documento%2003%20-%20Sprint%20Backlog.md).

## Resumen

| # | Innovación | Tipo | Beneficio principal |
|---|---|---|---|
| 1 | Un servidor para jugar solo y en línea | Arquitectura | Una sola fuente de verdad; menos código |
| 2 | Combate determinista y versionado | Técnica | Repeticiones, auditoría y balance seguro |
| 3 | Balance por datos validado con simulación | Proceso | Cambios sin programar y medidos |
| 4 | Libro contable idempotente | Técnica | Sin duplicación de recursos; trazabilidad |
| 5 | Cuentas seguras sin servicios externos | Seguridad | Costo cero y buenas prácticas demostrables |
| 6 | Replicación por área de interés | Rendimiento | Tráfico bajo en redes móviles |
| 7 | Multiplataforma y despliegue en un comando | Entrega | Demostrable en cualquier equipo |
| 8 | IA con verificación por pruebas | Proceso | Velocidad sin perder calidad |
