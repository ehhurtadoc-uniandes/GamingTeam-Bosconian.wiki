# Mundo y niveles

Cómo está hecho el mundo donde ocurre la partida: su tamaño y sus bordes, la cámara, el fondo de estrellas, los obstáculos, el minimapa y el archivo que describe cada nivel. Área de Maria Catalina Villacris.

Cubre los issues [#7](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/7) (wraparound), [#6](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/6) (cámara), [#10](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/10) (estrellas), [#23](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/23) (obstáculos) y [#24](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/24) (minimapa), , [#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26)(pasar de nivel), [#32](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/32) (indicador de ronda) y [#39](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/39) (los diez niveles).

> Esta página se escribió a partir del código de `main` durante la [[auditoría del 16 de noviembre|Auditoria-codigo-wiki-proyecto]]. El código es de Catalina ([PR #73](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/73) y [PR #82](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/82)); si algún "por qué" no coincide con su intención, ella lo corrige aquí.

## Wraparound (#7, `RF-06`)

El mundo es toroidal: lo que sale por un borde entra por el opuesto, en horizontal y en vertical. Su tamaño está en `assets/cfg/world.json` (hoy 1024 x 1536).

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| `wrapped_delta(origin, target, world_size)` | `src/utils/wrap.py` | Vector de un punto a otro por el camino más corto, que puede cruzar un borde |
| `wrap_position(pos, world_size)` | `src/utils/wrap.py` | Deja una posición dentro del mundo |
| `world_size_from_config(world_info)` | `src/utils/wrap.py` | Lee el tamaño de `world.json` |
| `system_wraparound(world, world_size)` | `src/ecs/systems/s_wraparound.py` | Aplica `wrap_position` a todo lo que tiene `CTransform` y `CVelocity` |

**Por qué así**

- **Un solo lugar para las distancias.** Todas las áreas miden con `wrapped_delta`: el steering de los enemigos, las torretas, las colisiones, la cámara y el minimapa. Así nada se rompe cerca del borde y nadie repite la cuenta.
- **Solo se envuelve lo que se mueve.** Las bases, las rocas y las minas no tienen `CVelocity` y se crean dentro del mundo, así que el sistema no las recorre. La roca indestructible sí se mueve y sí da la vuelta al mundo.
- **Va justo después de `system_movement`**, para que el resto del paso (cámara, colisiones) vea posiciones ya corregidas.

## Cámara (#6, `LC-CAM-01/02/03`, `RF-04`)

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| `CCamera(viewport, world_size, center)` | `src/ecs/components/c_camera.py` | `viewport` es el rectángulo de pantalla donde se dibuja el mundo; `center`, el punto del mundo que queda en su centro; `last_move`, cuánto se movió en el último paso |
| `create_camera` | `src/create/prefab_camera.py` | Crea la cámara con el `viewport` de `world.json` |
| `system_camera(world, target_center)` | `src/ecs/systems/s_camera.py` | Centra la cámara en el jugador y guarda `last_move` |
| `world_to_screen`, `is_visible`, `view_top_left`, `get_camera` | `src/ecs/systems/s_camera.py` | Conversión de mundo a pantalla y consultas que usan otras áreas (spawner, despawn de balas, etiquetas de depuración) |

El dibujo por capas está en `system_rendering` (`src/ecs/systems/s_rendering.py`):

1. **Fondo** (`CTagBackground`): las estrellas, en coordenadas de pantalla.
2. **Mundo** (sin tag): relativo a la cámara, recortado al `viewport` y sin dibujar lo que no se ve.
3. **Interfaz** (`CTagUI`): en coordenadas de pantalla, encima de todo.

**Por qué así**

- **La interfaz se distingue con un tag** (`LC-CAM-03`). Lo que lleva `CTagUI` no pasa por la cámara; lo demás sí. No hay dos listas ni dos sistemas de dibujo.
- **El `viewport` no es toda la ventana.** La ventana mide 256 x 208 y el mundo se ve en 192 x 208; la franja derecha queda para el puntaje y el minimapa, como en el juego original.
- **La cámara se mueve por el camino corto.** Cuando el jugador cruza un borde, `last_move` es de unos pocos píxeles y no de un mundo entero. Las estrellas dependen de eso.
- **Una escena sin cámara dibuja igual.** Los menús no crean `CCamera` y `system_rendering` los pinta en coordenadas de pantalla.

## Fondo de estrellas (#10, `LC-EST-01/02/03/04`, `RF-02`)

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| `CStar(parallax, alpha, rising)` | `src/ecs/components/c_star.py` | Capa de la estrella y su brillo: `alpha` de 0 a 255 y si va subiendo |
| `create_starfield` | `src/create/prefab_stars.py` | Reparte las estrellas al azar dentro del `viewport`, con color y capa al azar |
| `system_starfield` | `src/ecs/systems/s_starfield.py` | En el juego: mueve cada estrella una fracción de lo que se movió la cámara y la hace parpadear |
| `system_starfield_fall` | `src/ecs/systems/s_starfield.py` | En los menús: las estrellas bajan (`LC-EST-04`) |
| `system_star_blink` | `src/ecs/systems/s_starfield.py` | Solo el parpadeo; es lo único que corre en pausa (`LC-ESC-04.3.2`) |

Configuración en `assets/cfg/stars.json`:

| Clave | Qué es |
| --- | --- |
| `count`, `size` | Cuántas estrellas y su tamaño en píxeles |
| `layers` | Capas con su `parallax` (fracción del movimiento de la cámara) y su `weight` (qué tan probable es) |
| `colors` | Paleta de la que cada estrella toma su color al azar |
| `blink.speed` | Qué tan rápido cambia el brillo, en alfa por segundo (la misma para todas) |
| `menu_fall_speed` | Velocidad de caída en los menús, en px/s |

**Por qué así**

- **Las estrellas solo cubren lo que se ve.** Son 90 entidades que se reciclan: la que sale del `viewport` entra por el lado opuesto. No hace falta llenar un mundo de 1024 x 1536.
- **El parallax son capas con distinta fracción** (0,25 y 0,5). Se mueven más lento que el mundo, así que parecen lejanas (`LC-EST-03`).
- **El brillo va en la transparencia de la superficie.** Cada estrella sube de 0 a 255 y baja a la misma velocidad, pero empieza en un brillo y sentido al azar, así que brillan a diferentes tiempos (`LC-EST-02`). `system_rendering` no necesita saber de estrellas.
- **Al llegar a 0 o a 255 rebota con lo que sobró del paso.** Si se recortara al límite, cada rebote perdería un poco distinto según la duración del frame y las estrellas se irían sincronizando hasta brillar en unos pocos grupos.


## Obstáculos (#23, `LC-OBS-01/02/03/04`, `RF-11`)

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| `CObstacle(kind, destructible, points)` | `src/ecs/components/c_obstacle.py` | Tipo (`ROCK`, `SOLID_ROCK`, `MINE`), si una bala lo destruye y cuántos puntos da |
| `CMineBlast(radius)` | `src/ecs/components/c_mine_blast.py` | Explosión de una mina: mientras dura, lo que esté dentro del radio muere |
| `create_obstacles`, `create_obstacle`, `create_mine_blast` | `src/create/prefab_obstacle.py` | Reparten los obstáculos del nivel y crean la explosión de la mina |
| `system_player_bullet_obstacle` | `src/ecs/systems/s_obstacles.py` | Bala del jugador contra obstáculo: la bala se borra y el obstáculo reacciona |
| `hit_obstacle` | `src/ecs/systems/s_obstacles.py` | Qué le pasa a cada tipo cuando lo golpean. También la usa la muerte del jugador |
| `system_mine_blast` | `src/ecs/systems/s_obstacles.py` | Mata a los enemigos dentro de la explosión y avisa si alcanzó al jugador |
| `system_enemy_obstacle` | `src/ecs/systems/s_obstacles.py` | Enemigo contra obstáculo: el enemigo explota y el obstáculo reacciona. Las balas de las torretas se detienen en los obstáculos |
| `system_obstacle_bounce` | `src/ecs/systems/s_obstacles.py` | La roca indestructible rebota en las bases con el mismo `contact_normal` y `reflect` del rebote de enemigos |

| Tipo | Puntos | Al recibir una bala | Al chocar con el jugador | Al chocar con un enemigo |
|---|---|---|---|---|
| Roca | 10 | Explota y desaparece | El jugador muere y la roca se rompe | El enemigo muere y la roca se rompe |
| Mina | 20 | Desaparece y deja una explosión letal | El jugador muere y la mina explota | El enemigo muere y la mina explota |
| Roca indestructible | — | Absorbe la bala | El jugador muere y la roca sigue | El enemigo muere y la roca sigue |

La roca indestructible se mueve en una dirección al azar a la rapidez `speed` de `obstacles.json` (`LC-OBS-03.1`) y rebota en las bases (`LC-OBS-03.3`).

Los tipos (imágenes, puntos, margen de la hitbox, animación y explosión) están en `assets/cfg/obstacles.json`. Las cantidades por nivel están en el JSON del nivel (ver más abajo).

**Por qué así**

- **La cantidad va en el nivel y la posición sale del azar con semilla.** Con la misma `seed` el nivel siempre queda igual, y diseñar diez niveles no obliga a escribir cientos de coordenadas.
- **Ningún obstáculo aparece encima de una base ni del inicio del jugador.** `create_obstacles` respeta `min_distance`, medida con wraparound, hasta el inicio del jugador y hasta el **borde** del cuerpo de cada base. Medida al centro no alcanzaba: con 64 px de ancho, una roca a 40 px del centro todavía podía quedar encima de la base.
- **La hitbox es el sprite menos un margen**, y no un tamaño fijo, porque las imágenes de un mismo tipo miden distinto.
- **Las colisiones usan `CHitBox` y la capa `OBSTACLE`** del sistema de colisiones de Jugador y combate, no rectángulos propios.
- **La muerte del jugador no vive aquí.** `system_mine_blast` solo devuelve si lo alcanzó; quien lo mata es `kill_player`, del área del jugador.


## Minimapa (#24, `LC-MIN-01/02`, `RF-05`)

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| `CMinimap` | `src/ecs/components/c_minimap.py` | Colores, tamaño del punto y parpadeo del jugador, leídos de `minimap.json` |
| `create_minimap` | `src/create/prefab_minimap.py` | Crea el minimapa como interfaz (`CTagUI`) que se esconde en pausa (`CTagHideOnPause`) |
| `to_minimap` | `src/ecs/systems/s_minimap.py` | Escala una posición del mundo al tamaño del minimapa, con wraparound |
| `system_minimap` | `src/ecs/systems/s_minimap.py` | Redibuja el fondo, un punto por base y el punto del jugador, que parpadea |

`assets/cfg/minimap.json` trae el rectángulo en pantalla (`rect`), los colores (`bg_color`, `base_color`, `player_color`), el tamaño del punto (`dot_size`) y el ritmo del parpadeo del jugador (`player_blink`).

**Por qué así**

- **Se reutiliza una sola superficie**; no se crea una nueva en cada frame.
- **Las bases salen de `CTagBase`.** Cuando una base se destruye (#21), deja de existir y desaparece del minimapa sin código extra.
- **El borde del mundo es el borde del minimapa** (`LC-MIN-02`): `to_minimap` envuelve la posición antes de escalarla.

**Pendiente:** los ataques en formación (`LC-MIN-01`) aparecerán cuando exista ese bono (#51).

## Rondas y paso de nivel (#26, #32, #39, `LC-ESC-04.4`, `LC-RON-01`, `LC-EG-03`)

| Pieza | Archivo | Qué hace |
|---|---|---|
| `level_cleared(world)` | `src/ecs/systems/s_level.py` | True si ya no queda ninguna base |
| `PlayState.CLEARED` | `src/scenes/play_scene.py` | Estado sin bases: terminan las explosiones durante `clear_delay` |
| `next_level()` | `src/scenes/play_scene.py` | Sube `level_index` y vuelve a crear la escena con la siguiente ronda; después de la última vuelve al título |
| `create_round_hud` | `src/create/prefab_round.py` | Texto "ROUND N" abajo en la columna del HUD |

### Por qué así
- **Pasar de ronda es recrear la escena.** `PlayScene` lee el nivel según `level_index`; al cambiarlo y cambiar a la misma escena, todo se crea de nuevo. El puntaje y las vidas viven en `GameStateService`, así que se conservan.
- **Se cuentan las bases que existen de verdad.** `level_cleared` usa `entity_exists`, porque una base destruida en este mismo paso sigue en la base de datos hasta el final del paso.
- **El número de la ronda es fijo durante el nivel.** Como la escena se recrea al pasar de ronda, basta un texto estático; no hace falta un sistema que lo actualice.
- **La derrota gana.** Si el jugador murió sin vidas, no se entra a `CLEARED` aunque caiga la última base (por ejemplo, con una bala que seguía en vuelo): se va a la escena de derrota, igual que con la trampa N.
- **Las direcciones presionadas pasan a la ronda nueva.** Al recrear la escena por un paso de ronda (o por la trampa N) se conservan las flechas o el stick sostenidos y sus comandos quedan presionados, para que soltarlos después funcione. Viniendo de otra escena empiezan sueltos.

Pendiente: ajustar las bases de cada ronda con capturas del original. Fuera de juego, la ronda que se muestra es la elegida en el título y no 1 (`LC-RON-01`).

## Formato del JSON de nivel

Cada nivel es un archivo en `assets/cfg/levels/` y `assets/cfg/levels.json` los lista en orden. El formato completo está en [`docs/formato-niveles.md`](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/blob/main/docs/formato-niveles.md).

| Clave | Quién la usa | Qué es |
| --- | --- | --- |
| `special` | Jugador y combate | `true` si el nivel da el disparo especial |
| `core` | [[Enemigos e IA\|Enemigos-e-IA]] | `mode`: `static` (núcleo siempre abierto, sin lanzar) o `cycling` (se abre, lanza un E y se cierra). Sin la clave, `static`. Rondas 1 a 3 `static`, 4 a 10 `cycling` (#27) |
| `player_start` | `PlayScene` | Dónde empieza el jugador; si falta, en el centro de la pantalla |
| `bases` | [[Enemigos e IA\|Enemigos-e-IA]] | Lista de bases con `pos` y `orientation` |
| `spawner` | [[Enemigos e IA\|Enemigos-e-IA]] | Ritmo, máximo y tipos de enemigos que aparecen. Sin la clave, el nivel no tiene spawner |
| `obstacles` | Esta área | `seed`, `min_distance` y cantidad de `rock`, `solid_rock` y `mine` |

Los diez niveles están en `level_01.json` a `level_10.json` (de 3 a 8 bases, con más obstáculos y enemigos más frecuentes en cada ronda). `level_test.json` queda solo como nivel de prueba. Las posiciones de las bases son aproximadas, salvo la ronda 2, tomada de un video del juego original.

`levels.json` además trae `clear_delay` (segundos antes de pasar de ronda) y `round_hud` (el texto "ROUND N").

## Pruebas

`tests/test_wraparound.py`, `tests/test_camera.py`, `tests/test_starfield.py`, `tests/test_obstacles.py`, `tests/test_level_clear.py` y `tests/test_minimap.py`.
