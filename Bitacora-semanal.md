Registro semanal de qué se hizo y quién lo hizo (issue [#13](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/13)). Sirve como base para el resumen semana a semana del post-mortem y para el video.

Cada integrante agrega sus avances en la semana correspondiente, con enlaces a issues y PRs.

---

## Semana 1 (2 al 8 de noviembre de 2026)

**Objetivo de la semana:** base del motor (estructura, game loop, escenas, Service Locator, configuración JSON, input, cámara, wraparound), movimiento del jugador, fondo de estrellas, build web y prototipo de enemigo con steering.

### Edwin Hurtado — Enemigos e IA

- Organización del proyecto: issues del backlog con requisitos enlazados a la wiki, tablero con iteraciones por semana y páginas de Enunciado, Rúbricas, Lista de chequeo y Referencias.
- README con descripción, integrantes e instrucciones de ejecución.
- [#11](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/11) Prototipo de enemigo con steering (seek + wander), `LC-ENE-02`:
  - Componente `CSteering`, sistema `system_steering`, prefab `create_enemy` y configuración en `enemies.json`.
  - Persecución por el camino más corto en un mundo con wraparound (`wrapped_delta`).
  - Pruebas unitarias en `tests/test_steering.py`.
- Avance de [#18](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/18) (Semana 2): enemigos I, P y E con patrón State, en la rama `feature/18-enemigos-ipe`.
- Preguntas abiertas para el equipo en `docs/preguntas-equipo-enemigos.md` (velocidad del jugador, tamaño del mundo, dificultad, orden de sistemas, borrado de entidades).

### Valeria Martínez — Jugador y combate

- [#9](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/9) Movimiento del jugador con aceleración y cambio de dirección, `LC-JUG-01` y `LC-JUG-02` (rama `feature/9-movimiento-direccion`):
  - Componente `CPlayerMovement` (dirección, velocidad actual, velocidad máxima y aceleración) y tag `CTagPlayer`.
  - Sistema `system_player_acceleration`: el jugador avanza solo y su velocidad sube de forma gradual hasta el máximo.
  - Sistema `system_player_direction`: cambio de dirección en 8 direcciones a partir de un vector de entrada. Al cambiar de dirección se conserva la velocidad.
  - Prefab `create_player` y configuración en `assets/cfg/player.json`.
  - Pruebas unitarias en `tests/test_player_movement.py`.
- Reutiliza `CTransform`, `CVelocity`, `CSurface` y `system_movement` del motor, sin duplicar lógica.
- Pendiente (Semana 2 en adelante): disparo doble, disparo especial, habilidad por nivel, colisiones y hitboxes, explosiones y vidas.



### Maria Catalina Villacris

- [#7](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/7) Wraparound del mundo: `world.json`, `wrap.py` compartido y `system_wraparound`.
- [#6](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/6) Cámara que sigue al jugador, con dibujo por capas y área visible configurable.
- [#10](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/10) Fondo de estrellas con colores, parpadeo y parallax (`stars.json`, `CStar`, `system_starfield`).
- Los tres entraron a `main` en la semana 2, con el [PR #73](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/73). Diseño en [[Mundo y niveles|Mundo-y-niveles]].

### Esteban Leal — Motor y escenas

- [#1](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/1) Estructura del proyecto ([PR #58](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/58)):
  - `requirements.txt`, `.gitignore`, carpeta `src/engine/` y esper 2.5 dentro del repo para la build web.
  - Componentes compartidos `CTransform`, `CVelocity` y `CSurface`, y sistema `system_movement`.
  - Con esto vuelven a correr las pruebas de steering.
- [#3](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/3) Service Locator ([PR #59](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/59)):
  - `ServiceLocator` con los servicios de imágenes, sonidos y fuentes, con caché.
  - Pruebas unitarias en `tests/test_services.py`.

### Decisiones y bloqueos

- **División por áreas.** Se adoptó la propuesta de Catalina: Motor y escenas (Esteban), Jugador y combate (Valeria), Mundo y niveles (Catalina) y Enemigos e IA (Edwin). Cada issue tiene un área y exige wiki y bitácora para cerrarse.
- **Estructura del módulo 4 como base.** El proyecto parte de la organización del curso: `src/ecs`, `src/create`, `src/engine` y configuración en `assets/cfg`.
- **esper dentro del repo.** pygbag no lo instala desde PyPI, así que la versión web lo necesita en la carpeta `esper/`.
- **Enemigos sobre un motor provisional.** Esteban no estuvo disponible los primeros días; Edwin avanzó el steering (#11) en una rama propia con un motor de prueba que nunca se subió, y lo conectó al motor real cuando llegó el [PR #58](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/58).
- **Publicación desde el primer día.** El workflow de itch.io ([#8](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/8), [[Despliegue web|Despliegue-web]]) quedó listo en la semana 1, aunque se fusionó en la 2.
- **Bloqueo:** el game loop (#2), el input (#5), la cámara (#6), el wraparound (#7) y las estrellas (#10) no alcanzaron a entrar a `main` en la semana 1. Entraron entre el 11 y el 14 de noviembre.

---

## Semana 2 (9 al 15 de noviembre de 2026)

### Edwin Hurtado — Enemigos e IA

- [#18](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/18) Enemigos I, P y E conectados a la escena de juego, con modo de depuración (teclas 1, 2 y 3) ([PR #64](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/64)).
- [#19](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/19) Bases con seis torretas y núcleo desde el JSON del nivel ([PR #69](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/69)).
- [#20](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/20) Torretas que se abren y disparan al jugador cercano ([PR #70](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/70)).
- [#28](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/28) Spawner de enemigos por nivel, `LC-ENE-01`: `CEnemySpawner`, `system_enemy_spawner`, bloque `"spawner"` en el JSON del nivel y `assets/cfg/spawner.json`. Deja listos `active` y `rate_multiplier` para las alertas (#29). Pruebas en `tests/test_enemy_spawner.py`.
- Apoyo a otras áreas:
  - Publicación en itch.io con GitHub Actions y arreglo de la versión web ([PR #62](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/62), [PR #68](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/68)).
  - Revisión y correcciones en los PRs de textos y puntaje de Esteban ([PR #71](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/71), [PR #72](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/72)).
  - Input llevado a `main` ([PR #67](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/67)) y correcciones del movimiento llevadas a `main` ([PR #74](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/74)), que habían quedado en ramas ya fusionadas.

### Valeria Martínez — Jugador y combate

- [#14](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/14) Disparo doble del jugador (adelante y atrás) con Z, LC-JUG-03 y LC-JUG-05 [PR #80](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/80): CPlayerWeapon, CTagPlayerBullet, system_player_fire, system_player_weapon_cooldown, prefab create_player_bullet y bloque "weapon" en player.json. Las balas se borran al salir del área de juego. Pruebas en tests/test_player_fire.py.
- [#15](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/15) Colisiones AABB con componente HitBox separado del sprite, LC-COL-01 y LC-COL-02 [PR #81](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/81): CHitBox, CollisionLayer, system_collision con wraparound, add_hitbox en los prefabs de jugador, enemigos, balas y bases, y bloques "hitbox" en los JSON. Tecla H en modo debug para dibujarlas. Pruebas en tests/test_collision.py.
- [#16](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/16) Explosiones simples, múltiples del jugador y con velocidad heredada, LC-COL-05 y LC-COL-06 [PR #89](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/89): CAnimation, CExplosionBurst, system_animation, system_explosion_burst, destroy_with_explosion y assets/cfg/explosions.json. Sistema único que usan las demás áreas. Tecla K en modo debug. Pruebas en tests/test_explosion.py.
- [#17](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/17) Muerte del jugador, vidas y reaparición, LC-VID-01 [PR #90](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/90): CPlayerDead, CPlayerInvulnerable, system_player_death, system_player_respawn, system_player_invulnerability y bloque "respawn" en player.json. Sin vidas pasa a una escena de derrota provisional (assets/cfg/defeat.json). Tecla L en modo debug. Pruebas en tests/test_player_death.py.
- [#22](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/22) Rebote de enemigos entre sí y contra bases, LC-COL-03 y LC-COL-04 [PR #91](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/91): system_enemy_bounce, contact_normal y reflect. El choque de enemigos y balas enemigas con el jugador, donde mueren ambos, quedó resuelto en #17. Pruebas en tests/test_enemy_bounce.py.
- Sprite del jugador con 8 orientaciones, sin issue propio [PR #92](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/92): assets/img/player.png recortado de la hoja de sprites del curso, CDirectionalSprite, system_player_sprite. Pruebas en tests/test_player_sprite.py.

Pendiente:
Disparo especial de tres balas y habilidad especial por nivel (LC-JUG-04 y LC-HAB).
Sprites de las balas y de las explosiones.
Afinar con el juego original los tiempos de reaparición, la invulnerabilidad y la velocidad de nave y balas.

### Esteban Leal — Motor y escenas

- [#4](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/4) Carga de configuración JSON, `LC-EG-06` ([PR #63](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/63)):
  - `configs_service` en el Service Locator, con caché.
  - `assets/cfg/window.json` con título, resolución 256x208, color de fondo y framerate.
- [#2](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/2) Game loop y escenas, `OBJ-01` y `OBJ-11` ([PR #65](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/65)):
  - `main.py` async para pygbag y `GameEngine` con delta fijo y cambio de escena diferido.
  - Escena base `Scene` y `PlayScene`, que crea al jugador; sistema `system_rendering`.
  - Pruebas unitarias en `tests/test_game_engine.py`.
- [#5](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/5) Input con patrón Command, `OBJ-05` y `LC-JUG-02` ([PR #66](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/66), llevado a `main` con [PR #67](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/67)):
  - `CInputCommand`, `system_input`, `create_input` y `assets/cfg/input.json`.
  - Las escenas reciben las acciones en `do_action`; las flechas ya cambian la dirección del jugador.
  - Pruebas unitarias en `tests/test_input.py`.
- [#12](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/12) Textos de interfaz con la fuente pixel, `RF-14` ([PR #71](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/71)):
  - `CText`, `system_text`, `create_text` y `assets/cfg/interface.json`; los textos se vuelven a dibujar solo cuando cambian.
  - Tag `CTagUI`: la interfaz se dibuja encima del mundo y la cámara no la mueve.
  - Pruebas unitarias en `tests/test_text.py`.
- [#25](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/25) Puntaje 1UP y HI-SCORE, `LC-PUN-01/02/03` ([PR #72](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/72), depende de #71):
  - Puntaje y HI-SCORE guardados entre escenas y niveles; con el ajuste de la semana 5 ([PR #75](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/75)) pasaron a `GameStateService` y la API quedó como `ServiceLocator.game_state_service.add_score(points)`.
  - HUD con `create_score_hud` y `system_score_hud`.
  - `assets/cfg/score.json` con el HI-SCORE inicial (20.000) y el diseño del HUD.
  - Pruebas unitarias en `tests/test_score.py`.
- Revisión y aprobación del [PR #75](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/75) (ajustes de la semana 5 en game loop, servicios y ECS) y actualización de *Estructura y convenciones*.
- [#31](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/31) Vidas en el HUD y vidas extra, `LC-VID-02/03` ([PR #77](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/77)):
  - Vidas de reserva en `GameStateService`: `lose_life()` para #17 y vidas extra a los 50.000, 100.000 y cada 100.000 puntos.
  - HUD con hasta 4 íconos y el total en número si hay más (`system_lives_hud`).
  - Pruebas unitarias en `tests/test_lives.py`.
- Revisión, resolución del conflicto con #77 y merge del [PR #76](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/76) de Edwin (spawner de enemigos).
- [#35](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/35) Pausa del juego, `LC-ESC-04.3` ([PR #78](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/78)):
  - Estado `PlayState` (`PLAYING`/`PAUSED`) en `PlayScene`; en pausa solo parpadean las estrellas.
  - `CTagHidden`, `CTagHideOnPause` y `system_pause_visibility`: se esconden el mundo y el minimapa, quedan las estrellas y el HUD.
  - Texto "JUEGO PAUSADO" en `assets/cfg/pause.json`. Pruebas en `tests/test_pause.py`.
  - Pendiente: acceso al menú de opciones (`LC-ESC-04.3.5`), que llega con la escena de título (#33).
- [#33](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/33) Escena de título, instrucciones y créditos, `LC-ESC-02` y `RF-01` ([PR #79](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/79), después de #78):
  - El juego arranca en el título: jugar, elegir la ronda, instrucciones y créditos.
  - `MenuScene`, `TitleScene` y `TextScene`; menú reutilizable con `CMenu`, `CMenuItem` y `system_menu_highlight`.
  - Estrellas que caen en los menús (`LC-EST-04`) y ronda elegida en `GameStateService.level_index`.
  - Pruebas en `tests/test_menu.py`.

### Maria Catalina Villacris — Mundo y niveles

- [#6](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/6), [#7](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/7) y [#10](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/10): cámara, wraparound y estrellas en `main` con el [PR #73](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/73) (14 de noviembre).
- Revisión y merge del disparo doble de Valeria ([PR #80](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/80)).
- Avance de obstáculos y minimapa, que entraron el 16 de noviembre (ver Semana 3).

### Decisiones y bloqueos

- **Ajustes de la retroalimentación de la semana 5** ([PR #75](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/75), Edwin, revisado por Esteban): delta variable con tope en lugar de delta fijo, `GameStateService` y `ConstantsService` en el Service Locator, y `CEnemy` en lugar de `CTagEnemy`. Tocó código de todas las áreas.
- **PRs fusionados en ramas ya fusionadas.** Los PRs #61 y #66 no llegaron a `main`; se recuperaron con los PRs #67 y #75. Desde entonces se confirma que cada PR apunte a `main`.
- **Edwin también revisó y corrigió la pausa de Esteban** ([PR #78](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/78): al reanudar solo vuelve lo que la pausa escondió, y el juego se pausa al perder el foco) y revisó y fusionó la escena de título ([PR #79](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/79)).
- **Hito no cumplido.** La semana cerró sin "un nivel jugable de principio a fin": Jugador y combate no tuvo avances entre el 9 y el 15, y de las colisiones (#15) dependían la destrucción de bases (#21) y pasar de nivel (#26). El combate entró completo el 16 de noviembre.

## Semana 3 (16 al 22 de noviembre de 2026)

### Valeria Martínez — Jugador y combate
- [#30](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/30)  Disparo especial de tres balas al frente y una atrás, LC-HAB-01 y LC-JUG-04 [PR #93](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/93): CSpecialShot, fan_directions en system_player_fire, create_special_shot_message, clave "special" en el JSON del nivel y bloque "special_shot" en player.json. Al empezar el nivel sale el mensaje de la habilidad. Pruebas en tests/test_special_shot.py.
- [#41](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/41)  Bono: control con gamepad, LC-GPD-01 [PR #94](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/94): CGamepadBinding, GamepadService, create_gamepad_input, soporte de botones, stick y cruceta en system_input, y assets/cfg/gamepad.json. Usa los mismos comandos que el teclado, así que se puede cambiar entre teclado y mando sin problema. Pruebas en tests/test_gamepad.py.

### Maria Catalina Villacris — Mundo y niveles

- [#23](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/23) Obstáculos: rocas (10 puntos), minas animadas con explosión letal (20 puntos) y rocas indestructibles, `LC-OBS-01/02/03` ([PR #82](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/82)). Cantidades por nivel con semilla en el JSON del nivel y tipos en `obstacles.json`. Pendiente: que las rocas indestructibles se muevan y que los enemigos choquen con los obstáculos.
- [#24](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/24) Minimapa con las bases y el jugador, `LC-MIN-01/02` ([PR #82](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/82)): `CMinimap`, `system_minimap` y `minimap.json`.
- Formato del JSON de nivel en `docs/formato-niveles.md`, con `player_start` y `obstacles`.
- [PR #105](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/105): rocas indestructibles que se mueven y rebotan en las bases, enemigos que mueren contra los obstáculos ([#23](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/23), `LC-OBS-03/04`); estrellas que brillan de 0 a 255 ([#10](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/10), `LC-EST-02`); paso de ronda al destruir todas las bases ([#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26), `LC-ESC-04.4`); "ROUND N" en el HUD ([#32](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/32), `LC-RON-01`, parcial); y los 10 niveles en `level_01.json` a `level_10.json` ([#39](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/39), `LC-EG-03`). Pruebas en `tests/test_level_clear.py`, `tests/test_obstacles.py` y `tests/test_starfield.py`.
- [#39](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/39) Los 10 niveles, LC-EG-03 (PR #105): level_01.json a level_10.json, de 3 a 8 bases, con más obstáculos y enemigos más frecuentes en cada ronda, y el modo del núcleo de cada ronda.


### Edwin Hurtado — Enemigos e IA

- Revisión, ajustes y merge de los PRs de otras áreas el 16 de noviembre. En cada uno hay un commit de Edwin además de los del autor:
  - [PR #81](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/81) Colisiones (Valeria): docstrings y una prueba real del recorte del dibujo de hitbox.
  - [PR #82](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/82) Obstáculos y minimapa (Catalina): mezcla con `main`, obstáculos con `CHitBox` y minimapa que respeta el wraparound.
  - [PR #89](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/89) Explosiones (Valeria): revisión y merge.
  - [PR #90](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/90) Muerte y vidas (Valeria): el obstáculo se destruye al chocar y el jugador reaparece en el inicio.
  - [PR #91](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/91) Rebote (Valeria): el rebote se resuelve en varias pasadas para no dejar enemigos dentro de las bases.
  - [PR #92](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/92) Sprite del jugador (Valeria, [#95](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/95)): cuadros en caché y lienzo validado.
  - [PR #93](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/93) Disparo especial (Valeria): mezcla con `main` y pruebas con muerte y reaparición.
  - [PR #94](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/94) Gamepad (Valeria): el mando no deja direcciones trabadas y solo responde el mando activo.
- [#21](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/21) Destrucción de bases y su puntaje, `LC-BAS-01` y `LC-BAS-07` ([PR #97](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/97), aprobado por Esteban): `CBasePart`, `system_player_bullet_base`, `destroy_base` idempotente y sección `points` en `base.json`. Las torretas se reubicaron en un hexágono para dejar libre el eje hasta el núcleo. Una bala destruye una torreta (200 puntos; con la sexta cae la base y se suman 1500 más), y un disparo al núcleo por el eje de la base la destruye entera (1500). Funciona con bases partidas por el borde del mundo. Pruebas en `tests/test_base_destruction.py` (31). Diseño en [[Enemigos e IA|Enemigos-e-IA]].
- [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96) Las balas del jugador destruyen enemigos y suman su puntaje, `LC-TEN-01/02/03`: `system_player_bullet_enemy` cruza las capas `PLAYER_BULLET` y `ENEMY`, destruye al enemigo con explosión y suma 50, 60 o 70 puntos según el tipo. Los enemigos que matan las torretas o las minas siguen sin dar puntos. Corre antes del sistema de bases, así una bala sobre un enemigo y una torreta solo mata al enemigo. Pruebas en `tests/test_player_bullet_enemy.py` (13). Diseño en [[Jugador y combate|Jugador-y-combate]].
- [#27](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/27) Núcleo de las bases fijo o cíclico que lanza enemigos E, `LC-BAS-06`, `LC-BAS-06.1` y `LC-TEN-04` ([PR #104](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/104), aprobado por Esteban): `CBaseCore`, `system_base_core`, `CLeavingBase`, bloque `"core": {"mode": ...}` en el JSON del nivel y `durations`/`states` en `base.json` > `core`. En `static` el núcleo queda abierto y no lanza; en `cycling` se abre y se cierra, y en cada apertura sale un E centrado que apunta a la nave en el mismo paso. Rondas 1 a 3 `static` y 4 a 10 `cycling`; niveles de prueba `level_test.json` y `level_test_cycling.json`. Pruebas en `tests/test_base_core.py` (29). Diseño en [[Enemigos e IA|Enemigos-e-IA]].
- [#29](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/29) Alerta VERDE, AMARILLA y ROJA, `LC-ALE-01` a `LC-ALE-05` y `RF-15` ([PR #106](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/106), revisado por Esteban): `CAlert`, `CAlertBoost`, `CAlertText`, `system_alert`, `system_alert_speed`, `system_alert_hud` y `assets/cfg/alerts.json`. Regula el spawner, los núcleos y la velocidad de los enemigos, y se ve en el HUD. Pruebas en `tests/test_alert.py`. Diseño en [[Enemigos e IA|Enemigos-e-IA]]. Pendiente: la partida en ROJA jugada por una persona (`LC-ALE-04.5`).
- Revisión y merge de la escena de victoria ([PR #107](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/107), #36) y de los sonidos y la música ([PR #108](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/108), #38), de Esteban.
- Revisión y ajustes del [PR #103](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/103) Modo trampa (Esteban, #40): mezcla con `main`, un solo aviso de trampa a la vez, aviso "RONDA n" al saltar de ronda y la trampa N desactivada con el jugador muerto para que no evite la derrota.
- Revisión y ajustes del [PR #105](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/105) (Catalina): mezcla con `main`; sin vidas, la derrota gana aunque caiga la última base; las direcciones presionadas pasan a la ronda nueva; las estrellas rebotan sin sincronizarse; los obstáculos se alejan del borde de las bases y no solo de su centro; pruebas de los obstáculos dentro de la partida.
- [[Auditoría de código, wiki y Project|Auditoria-codigo-wiki-proyecto]] (16 de noviembre): páginas [[Mundo y niveles|Mundo-y-niveles]] y [[Despliegue web|Despliegue-web]], secciones de bases y torretas en [[Enemigos e IA|Enemigos-e-IA]] y del sprite en [[Jugador y combate|Jugador-y-combate]], lista de chequeo marcada contra el código y tablero del Project al día.

### Esteban Leal — Motor y escenas

- [#35](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/35) Menú de opciones en la pausa, `LC-ESC-04.3.5` ([PR #98](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/98)): CONTINUAR, INSTRUCCIONES, CREDITOS y SALIR AL TITULO con el mismo `CMenu` del título; instrucciones y créditos dentro de la partida (estado `PAUSED_INFO`), `CTagPauseOverlay`, y una tecla cambia la pausa una sola vez por evento. Pruebas en `tests/test_pause.py`.
- [#34](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/34) Inicio de nivel con "BLAST OFF!", `LC-ESC-04.2` ([PR #99](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/99), después de #98): estado `STARTING`, `blast_off.json` y primer sonido del proyecto (`assets/snd/blast_off.ogg`). `skip_blast_off()` para las pruebas y el modo trampa; se agregó en las pruebas de `PlayScene` de todas las áreas. Pruebas en `tests/test_blast_off.py`.
- [#37](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/37) Escena de derrota con opción de continuar, `LC-ESC-06` ([PR #102](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/102)): `DefeatScene` con "CONTINUAR?" y cuenta de 5 s, `continue_game()` (vidas completas, puntaje en 0, mismo nivel) y cuentas `continues_used` y `lives_lost` para la victoria. Pruebas en `tests/test_defeat.py`.
- Revisión y aprobación de los PRs [#100](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/100) (velocidades) y [#101](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/101) (balas contra enemigos) de Edwin; resolución de conflictos del PR #99 con `main`.
- [#40](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/40) Modo trampa, `LC-EG-04` ([PR #103](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/103)): `CheatsService`, comandos `CHEAT_*`, `cheats.json` y trampas de siguiente ronda (N), invencible (I), disparo especial (O) y +10.000 puntos (J). Documentado en el README junto con las teclas de depuración. Pruebas en `tests/test_cheats.py`.
- [#36](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/36) Escena de victoria, `LC-ESC-05` ([PR #107](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/107)): `VictoryScene` con "MISION CUMPLIDA", puntaje, vidas usadas y continuaciones; la última ronda y la trampa `N` llevan a ella. Pruebas en `tests/test_victory.py`.
- [#38](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/38) Sonidos y música, `RF-13` ([PR #108](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/108), después de #107): 12 efectos y 6 pistas originales generados con `tools/generate_audio.py`, `sounds.json`, `play_effect`/`play_music` en `SoundsService`, música por escena y por ronda, y sonidos de disparo, explosiones, base, vida extra, ronda superada, pausa y menús. Los cambios de alerta (#106 de Edwin) usan los sonidos de alerta de #38; se resolvió el conflicto de esos archivos en el PR #108. Revisión y aprobación del PR #106. Pruebas en `tests/test_audio.py`.
- Revisión y aprobación del [PR #104](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/104) de Edwin (núcleo animado).
- Revisión y aprobación del [PR #97](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/97) de Edwin (destrucción de bases).
- Se detectó que `test_el_nivel_de_prueba_hace_aparecer_enemigos_con_el_tiempo` (spawner) falla al azar en `main` (1 de 8 corridas); avisado en el PR #98.

### Decisiones y bloqueos

- **Falta cerrar el ciclo del nivel.** El combate está completo y las balas del jugador ya destruyen las bases ([#21](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/21)), pero todavía no destruyen enemigos, no se pasa de nivel y no hay victoria. Es la prioridad de la semana: [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96), [#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26), [#36](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/36) y [#37](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/37).
- **Un issue se cierra cuando su PR está en `main` y su wiki está escrita**, no al abrir el PR. Varios issues se cerraron antes de fusionar y otros quedaron abiertos con el código ya en `main`; la auditoría los dejó al día.
- **Las revisiones se reparten.** Edwin revisó ocho PRs en un día; los PRs de Edwin los revisan Esteban o Catalina.

## Semana 4 (23 al 29 de noviembre de 2026)

### Valeria Martínez — Jugador y combate

- [#48](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/48) Bono: escena de felicitación por puntaje máximo, `LC-ESC-07` ([PR #114](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/114)): `RecordScene`, `record.json`, `record_broken` y `route_end` en `GameStateService`. Si se supera el HI-SCORE, la derrota y la victoria pasan antes por la escena "NUEVO RECORD". Diseño en [[Estructura y convenciones|Estructura-y-convenciones]].
- [#53](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/53) Bono: modo atractor, `LC-ESC-03` ([PR #115](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/115)): `DemoScene`, `demo.json`, `CDemoGun`, `system_demo_fire`, `system_demo_hits` y `prefab_demo.py`. Tras 15 s sin actividad en el título entra una demo, luego las instrucciones, y se vuelve al título; cualquier tecla lo interrumpe. Diseño en [[Estructura y convenciones|Estructura-y-convenciones]].
- Sin pruebas nuevas para estos dos bonos (suite existente: 749 en verde). Se probaron a mano con una corrida sin pantalla.
