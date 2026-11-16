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

- #7 Wraparound del mundo: world.json, wrap.py compartido y system_wraparound.
- #6 Cámara que sigue al jugador, con dibujo por capas y área visible configurable.
- Fondo de estrellas con colores, parpadeo y parallax (stars.json, CStar, system_starfield).

### Esteban Leal — Motor y escenas

- [#1](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/1) Estructura del proyecto ([PR #58](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/58)):
  - `requirements.txt`, `.gitignore`, carpeta `src/engine/` y esper 2.5 dentro del repo para la build web.
  - Componentes compartidos `CTransform`, `CVelocity` y `CSurface`, y sistema `system_movement`.
  - Con esto vuelven a correr las pruebas de steering.
- [#3](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/3) Service Locator ([PR #59](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/59)):
  - `ServiceLocator` con los servicios de imágenes, sonidos y fuentes, con caché.
  - Pruebas unitarias en `tests/test_services.py`.

### Decisiones y bloqueos

- _Pendiente por registrar._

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
- [#16](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/16) Explosiones simples, múltiples del jugador y con velocidad heredada, LC-COL-05 y LC-COL-06 [PR #83](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/83): CAnimation, CExplosionBurst, system_animation, system_explosion_burst, destroy_with_explosion y assets/cfg/explosions.json. Sistema único que usan las demás áreas. Tecla K en modo debug. Pruebas en tests/test_explosion.py.
- [#17](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/17) Muerte del jugador, vidas y reaparición, LC-VID-01 [PR #84](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/84): CPlayerDead, CPlayerInvulnerable, system_player_death, system_player_respawn, system_player_invulnerability y bloque "respawn" en player.json. Sin vidas pasa a una escena de derrota provisional (assets/cfg/defeat.json). Tecla L en modo debug. Pruebas en tests/test_player_death.py.
- [#22](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/22) Rebote de enemigos entre sí y contra bases, LC-COL-03 y LC-COL-04 [PR #86](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/86): system_enemy_bounce, contact_normal y reflect. El choque de enemigos y balas enemigas con el jugador, donde mueren ambos, quedó resuelto en #17. Pruebas en tests/test_enemy_bounce.py.
- Sprite del jugador con 8 orientaciones, sin issue propio [PR #85](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/85): assets/img/player.png recortado de la hoja de sprites del curso, CDirectionalSprite, system_player_sprite. Pruebas en tests/test_player_sprite.py.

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

## Semana 3 (16 al 22 de noviembre de 2026)

### Valeria Martínez — Jugador y combate
- [#30](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/30)  Disparo especial de tres balas al frente y una atrás, LC-HAB-01 y LC-JUG-04 [PR #87](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/87): CSpecialShot, fan_directions en system_player_fire, create_special_shot_message, clave "special" en el JSON del nivel y bloque "special_shot" en player.json. Al empezar el nivel sale el mensaje de la habilidad. Pruebas en tests/test_special_shot.py.
- [#41](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/41)  Bono: control con gamepad, LC-GPD-01 [PR #88](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/88): CGamepadBinding, GamepadService, create_gamepad_input, soporte de botones, stick y cruceta en system_input, y assets/cfg/gamepad.json. Usa los mismos comandos que el teclado, así que se puede cambiar entre teclado y mando sin problema. Pruebas en tests/test_gamepad.py.
