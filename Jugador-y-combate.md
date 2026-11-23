# Jugador: disparo doble (LC-JUG-03, LC-JUG-05)

Con Z el jugador dispara dos balas: una al frente y otra hacia atrás. Las balas desaparecen al salir del área de juego.

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CPlayerWeapon` | `src/ecs/components/c_player_weapon.py` | La configuración de la bala, el cooldown entre disparos (`fire_cooldown`) y el tiempo que falta para poder disparar de nuevo (`time_left`). |
| `CTagPlayerBullet` | `src/ecs/components/tags/c_tag_player_bullet.py` | Tag sin datos que marca las balas del jugador. |

Las balas también llevan `CTransform`, `CVelocity`, `CSurface` y `CTagOffscreenDespawn`, que ya existían.

## Sistemas

| Sistema | Archivo | Qué hace |
| --- | --- | --- |
| `system_player_fire` | `src/ecs/systems/s_player_fire.py` | Si el cooldown terminó, crea dos balas desde el centro del jugador: una en la dirección actual y otra en la contraria. Luego reinicia el cooldown. |
| `system_player_weapon_cooldown` | `src/ecs/systems/s_player_fire.py` | Descuenta el cooldown cada frame sin bajar de cero. |

El prefab `create_player_bullet` (`src/create/prefab_player_bullet.py`) arma la entidad de la bala.

## Configuración (`assets/cfg/player.json`)

Sección nueva `weapon`:

- `fire_cooldown`: segundos entre disparos.
- `bullet`: `size`, `color` y `speed` (px/s) de la bala.

`ConstantsService.fire_command` guarda el nombre del comando de entrada (`PLAYER_FIRE`).

## Por qué se diseñó así

- **El arma es un componente del jugador.** El cooldown es un dato del jugador, no de una variable suelta en la escena. Así los sistemas siguen siendo funciones sobre componentes (ECS).
- **El disparo lo llama la escena desde `do_action`**, igual que el cambio de dirección. El sistema no lee teclas: recibe el comando ya traducido por `system_input` (patrón Command).
- **Las balas se borran con `CTagOffscreenDespawn`, sin lifetime.** Cada sistema hace una sola cosa. Lifetime es para entidades que duran un tiempo, como las explosiones. "Salir de pantalla" es salir del área de juego que ve la cámara, no de la ventana.
- **`CTagPlayerBullet` es un tag puro.** Sirve para que el sistema de colisiones distinga las balas del jugador de las de las torretas.
- **El cooldown evita el spam de disparos.** Su valor está en el JSON para ajustarlo sin tocar código.
- **Valores provisionales:** `fire_cooldown` (0.25 s) y la velocidad de la bala (80 px/s, por encima de los 60 px/s de la nave para que no alcance sus propias balas; antes era 150). La bala es un cuadrado hasta que estén los sprites.
# Colisiones AABB y HitBox (LC-COL-01, LC-COL-02)

Sistema de colisiones rectangulares (AABB) con una hitbox separada del sprite, para jugador, enemigos, balas, bases y obstáculos. Este sistema solo **detecta** las colisiones; qué pasa después (muerte, explosión, rebote, puntaje) lo decide cada sistema que lo use.

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CHitBox` | `src/ecs/components/c_hitbox.py` | Tamaño del rectángulo, offset respecto a la esquina del sprite y capa de colisión. |
| `CollisionLayer` (enum) | `src/ecs/components/c_hitbox.py` | Capas: `PLAYER`, `ENEMY`, `PLAYER_BULLET`, `ENEMY_BULLET`, `BASE`, `BASE_TURRET`, `BASE_CORE`, `OBSTACLE`. |

## Sistemas y funciones

| Nombre | Archivo | Qué hace |
| --- | --- | --- |
| `system_collision` | `src/ecs/systems/s_collision.py` | Recibe una lista de pares de capas y devuelve las parejas de entidades cuyas hitbox se solapan. Ignora entidades borradas y no repite pares cuando las dos capas son la misma. |
| `hitboxes_overlap` | `src/ecs/systems/s_collision.py` | Prueba AABB entre dos cajas. Con `world_size` usa el camino más corto, así dos cajas en lados opuestos del mundo sí chocan (wraparound). Dos cajas que solo se tocan no cuentan como choque. |
| `system_enemy_bullet_collision` | `src/ecs/systems/s_enemy_bullet_collision.py` | Ya existía; ahora usa `system_collision` con el par `ENEMY_BULLET`-`ENEMY`. |
| `system_debug_hitboxes` | `src/ecs/systems/s_debug_hitboxes.py` | Dibuja las hitbox en el área de juego (modo debug, tecla `H`). |
| `add_hitbox` | `src/create/prefab_hitbox.py` | Función de los prefabs que crea el `CHitBox` a partir del JSON. Si la pieza va rotada, rota también la hitbox. |

## Configuración

Las secciones `hitbox` son opcionales:
"hitbox": { "size": { "w": 12, "h": 12 }, "offset": { "x": 0, "y": 0 } }


## Por qué se diseñó así

- **La hitbox es un componente aparte.** Así el tamaño de colisión no depende del dibujo: se puede achicar para que un roce en el borde del sprite no cuente como choque, y cambiar sin tocar el sprite.
- **Las capas son un enum y los pares se pasan como parámetro.** Cada sistema pide solo los cruces que le importan, por ejemplo `PLAYER_BULLET` con `ENEMY`. No hay una tabla central de reglas ni código para cada pareja posible.
- **`system_collision` solo detecta.** Así el mismo sistema sirve para las muertes, las explosiones, los rebotes y el puntaje, que corresponden a otros issues.
- **La capa decide con quién choca algo.** Las piezas de la base se dividen en cuerpo, torreta y núcleo porque cada una reacciona distinto: el cuerpo rebota enemigos, las torretas y el núcleo reciben daño.
- **Con wraparound en el cálculo.** Se reutiliza `wrapped_delta`, el mismo cálculo del steering y de las torretas, para que el mundo toroidal no rompa los choques en los bordes.
- **La tecla `H` dibuja las hitbox** para poder revisar que coincidan con lo que se espera.
- **Valores provisionales.** Los tamaños de hitbox cambiarán cuando estén los sprites.
- **Pendiente.** La capa `OBSTACLE` ya existe, pero aún no hay prefab de obstáculos.

# Explosiones (LC-COL-05, LC-COL-06)

Sistema único de explosiones animadas para todo el juego. Las demás áreas (enemigos, bases, obstáculos, minas) lo usan, no crean el suyo. Toda explosión hereda la velocidad de lo que explotó (LC-COL-06) y la del jugador son varias (LC-COL-05).

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CAnimation` | `src/ecs/components/c_animation.py` | Lista de cuadros, duración de cada cuadro y tiempo transcurrido. |
| `CExplosionBurst` | `src/ecs/components/c_explosion_burst.py` | Las explosiones pendientes de una ráfaga (retraso y posición) y el tiempo transcurrido. |

Una explosión también lleva `CTransform`, `CVelocity`, `CSurface` y `CLifetime`, que ya existían.

## Sistemas

| Sistema | Archivo | Qué hace |
| --- | --- | --- |
| `system_animation` | `src/ecs/systems/s_animation.py` | Avanza los cuadros de toda entidad con `CAnimation` y actualiza su `CSurface`. Se queda en el último cuadro. |
| `system_explosion_burst` | `src/ecs/systems/s_explosion_burst.py` | Crea las explosiones de una ráfaga cuando les llega su turno y borra la ráfaga al terminar. |

## Funciones para las demás áreas (`src/create/prefab_explosion.py`)

| Función | Qué hace |
| --- | --- |
| `destroy_with_explosion(world, entity)` | Crea la explosión de la entidad y la borra. Es la que deben usar las demás áreas. |
| `create_explosion_for(world, entity)` | Solo crea la explosión, sin borrar la entidad. Si es el jugador crea la ráfaga; si no, una explosión simple. |
| `create_explosion(...)` | Una explosión con centro y velocidad dados. |
| `create_explosion_burst(...)` | Una ráfaga de varias explosiones. |

## Configuración (`assets/cfg/explosions.json`)

- `explosion`: `size` del cuadro, `frame_duration` y `frames` (tamaño y color de cada cuadro, mientras no hay sprites). Con una clave `image` se usa una hoja de sprites horizontal cortada en cuadros de `size`.
- `player_burst`: `count` de explosiones, `radius` donde aparecen y `time_spread` (segundos entre la primera y la última).
- `input.json`: comando `DEBUG_EXPLODE` (tecla `K`). `debug.json`: texto de ayuda.

## Por qué se diseñó así

- **Un solo sistema para todas las áreas.** Quien destruye algo llama a `destroy_with_explosion` y no repite la lógica de animación, velocidad ni ráfagas.
- **La explosión hereda la velocidad.** Lleva `CVelocity`, así que el `system_movement` existente la mueve y el wraparound también le aplica.
- **La animación es un componente y un sistema generales.** `CAnimation` sirve también para las minas animadas y el núcleo de las bases, no solo para explosiones.
- **La duración la controla `CLifetime`.** Así lifetime solo borra por tiempo, como pidió la revisión de la semana 5, y la animación no tiene lógica de borrado.
- **La ráfaga del jugador es una entidad con `CExplosionBurst`.** Se mueve con la velocidad del jugador, así cada explosión nace a lo largo de su trayectoria. Se borra sola al terminar.
- **El jugador se distingue por `CTagPlayer`**, no por una bandera extra: solo él genera la ráfaga.
- **La pausa las congela** porque los sistemas no corren en pausa y las explosiones llevan `CSurface`.
- **Valores provisionales.** Los cuadros son cuadrados de color hasta que estén los sprites de explosión.

# Muerte, vidas y reaparición del jugador (LC-VID-01)

Al morir se pierde una vida y el jugador reaparece. Sin vidas de reserva, la partida termina y se pasa a la escena de derrota.

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CPlayerDead` | `src/ecs/components/c_player_dead.py` | Segundos que faltan para reaparecer (`remaining`) y si esta muerte es el fin de la partida (`game_over`). |
| `CPlayerInvulnerable` | `src/ecs/components/c_player_invulnerable.py` | Duración de la invulnerabilidad y tiempo transcurrido. |

El jugador oculto usa `CTagHidden`, que ya existía y `system_rendering` respeta.

## Sistemas y funciones (`src/ecs/systems/s_player_death.py`)

| Nombre | Qué hace |
| --- | --- |
| `system_player_death` | Detecta con `system_collision` los choques del jugador con las capas que lo matan. Llama a `kill_player` y destruye con explosión a lo que lo mató, si es un enemigo o una bala enemiga. |
| `kill_player` | Crea las explosiones del jugador, descuenta una vida, añade `CPlayerDead` y `CTagHidden`, y pone en cero su velocidad. |
| `system_player_respawn` | Cuenta el retraso. Al terminar, el jugador reaparece en el mismo lugar con velocidad cero, y empieza su invulnerabilidad. Devuelve `True` si era el fin de la partida. |
| `system_player_invulnerability` | Hace parpadear al jugador y, al terminar el tiempo, lo vuelve vulnerable. |
| `is_vulnerable` | `True` si el jugador existe y no está muerto ni es invulnerable, y la trampa de invencibilidad (#40) no está activa. |

`system_player_acceleration` y `system_player_fire` ignoran al jugador que tiene `CPlayerDead`. `PlayScene` cambia a la escena `defeat` cuando `system_player_respawn` devuelve `True`.

## Configuración

`assets/cfg/player.json`, sección `respawn`:
- `delay`: segundos entre la muerte y la reaparición.
- `invulnerable_time`: segundos de invulnerabilidad tras reaparecer.
- `blink_interval`: cada cuántos segundos alterna visible y oculto mientras es invulnerable.

`ConstantsService`: `player_death_layers` (capas que matan al jugador: enemigo, bala enemiga y obstáculo) y `player_kills_layers` (las que mueren con él: enemigo y bala enemiga).

`assets/cfg/defeat.json`: textos de la escena de derrota provisional. `input.json`: comando `DEBUG_KILL` (tecla `L`).

## Por qué se diseñó así

- **El jugador no se borra al morir, se oculta.** La escena, la cámara y el resto de sistemas conservan una referencia al jugador. Si se borrara y recreara, habría que actualizar esas referencias y manejar el caso "no hay jugador" en todos lados.
- **La muerte es un componente (`CPlayerDead`).** Los sistemas que deben ignorar al jugador muerto solo consultan si lo tiene, en vez de usar una variable de estado externa.
- **La invulnerabilidad es otro componente.** Evita que el jugador muera varias veces seguidas al reaparecer junto a los enemigos que lo perseguían, y el parpadeo avisa al jugador.
- **`system_collision` solo detecta.** La muerte usa los pares de capas del jugador con enemigos, balas enemigas y obstáculos, sin otro sistema de colisiones.
- **Las capas están en `ConstantsService`.** Cambiar con qué cosas muere el jugador no obliga a tocar el sistema.
- **Se descuenta la vida en `kill_player`, no al reaparecer.** Así el HUD de vidas se actualiza en el momento de la muerte. Con 0 vidas de reserva, `lose_life` devuelve `False` y esa muerte es el fin de la partida (LC-VID-01: cero vidas se considera una vida).
- **`system_player_respawn` devuelve si es el fin y la escena decide cambiar.** Los sistemas no cambian de escena; eso lo hace `PlayScene`.
- **Se espera el retraso antes de la derrota** para que se vean las explosiones.
- **La escena de derrota es provisional.** Existe para que el flujo funcione; la completa corresponde a Motor y escenas.
- **El cuerpo de la base no mata al jugador** porque LC-COL-04 solo habla de enemigos y balas enemigas.

# Rebote de enemigos y choques con el jugador (LC-COL-03, LC-COL-04)

Los enemigos rebotan entre sí y contra las bases. Si un enemigo o una bala enemiga choca con el jugador, mueren ambos.

## Sistemas y funciones (`src/ecs/systems/s_enemy_bounce.py`)

| Nombre | Qué hace |
| --- | --- |
| `system_enemy_bounce` | Pide a `system_collision` los pares enemigo-enemigo y enemigo-base, y resuelve cada choque: separa a las entidades y refleja la velocidad. |
| `contact_normal` | Dada la posición y el tamaño de dos hitbox, devuelve la dirección del choque (eje de menor solape) y cuánto se solapan. Considera el wraparound. |
| `reflect` | Refleja una velocidad respecto de una dirección, solo si se acerca al obstáculo. Conserva la rapidez. |

No agrega componentes: usa `CHitBox`, `CTransform` y `CVelocity`. Los choques con el jugador (LC-COL-04) los resuelve `system_player_death` (ver la página de muerte del jugador).

## Configuración

Ninguna nueva. Usa las `hitbox` de enemigos y bases ya definidas en `enemies.json` y `base.json`, y las capas `ENEMY` y `BASE`.

## Por qué se diseñó así

- **Sin componentes nuevos.** El rebote usa solo lo que ya tienen los enemigos y las bases: posición, velocidad y hitbox. La capa de colisión decide quién rebota con quién.
- **Eje de menor solape.** Es la forma simple de elegir por qué lado chocan dos rectángulos, sin calcular ángulos ni normales complejas.
- **Se refleja solo si se acercan.** Si ya se alejan, no se vuelve a invertir su velocidad. Así dos enemigos pegados no oscilan entre un frame y otro.
- **La rapidez se conserva.** El rebote solo cambia el rumbo, igual que el steering de velocidad constante de los enemigos.
- **La base no se mueve.** El enemigo recibe todo el desplazamiento; entre enemigos se reparte a partes iguales.
- **Rebotar no destruye.** Solo choques con el jugador y con balas matan; por eso el rebote no explota.
- **Corre entre el movimiento y el wraparound** para resolver el choque con las posiciones ya actualizadas.
- **Varias pasadas por paso.** Separar una pareja puede meter a un enemigo en otro o en una base que no estaban en la lista de choques. Por eso el sistema vuelve a detectar y separar hasta que no queda solape, con un máximo de 4 pasadas (`MAX_PASSES`). Las bases se resuelven al final de cada pasada, así un enemigo nunca termina el paso dentro de una base. Con muchos enemigos amontonados puede quedar un solape mínimo entre ellos, que se corrige en los pasos siguientes.
- **El rebote es momentáneo.** El steering de los enemigos vuelve a girarlos hacia el jugador, a la tasa que define `max_force`.

# Balas del jugador contra enemigos (LC-TEN-01, LC-TEN-02, LC-TEN-03)

Una bala del jugador que toca a un enemigo I, P o E lo destruye con explosión, se borra y suma los puntos del tipo: 50, 60 o 70 ([#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96)).

## Sistemas (`src/ecs/systems/s_player_bullet_enemy.py`)

| Sistema | Qué hace |
| --- | --- |
| `system_player_bullet_enemy` | Pide a `system_collision` el par de capas `PLAYER_BULLET` y `ENEMY`. Por cada choque llama a `destroy_with_explosion` con el enemigo, borra la bala y suma `CEnemy.points` con `game_state_service.add_score`, que también actualiza el HI-SCORE. |

No agrega componentes: usa `CHitBox`, `CEnemy` y las funciones de explosiones.

## Configuración

Ninguna nueva. Los puntos de cada tipo ya estaban en `points` de `enemies.json`.

## Por qué se diseñó así

- **Solo se conectaron piezas que ya existían.** Las capas, `CEnemy.points`, `destroy_with_explosion` y `add_score` estaban en `main`; faltaba el sistema que cruzara la bala con el enemigo.
- **Un sistema propio y no dentro del de obstáculos o bases.** Cada sistema de colisión de la bala se ocupa de un tipo de blanco, como `system_player_bullet_obstacle` y `system_player_bullet_base`.
- **Una bala mata a un solo enemigo y un enemigo da puntos una vez.** `delete_entity` deja `entity_exists` en `False` en el acto, así que una bala o un enemigo ya gastados en el paso se saltan.
- **Solo este sistema da puntos por enemigos.** Las balas de torreta (`system_enemy_bullet_collision`) y las minas (`system_mine_blast`) los matan sin sumar, porque no los mató el jugador.
- **Orden en `PlayScene`.** Corre después de las balas de torreta, para que un enemigo que ya mató una torreta no dé puntos, y de los obstáculos, para que una bala ya gastada en uno no mate a un enemigo. Corre antes de `system_player_bullet_base`: una bala que toca a la vez un enemigo y una pieza de base se gasta en el enemigo, que es el que se mueve y está más cerca del jugador. Y antes de la muerte del jugador: si la bala mata al enemigo que lo tocaba, el jugador sobrevive.
- **Se comparan las hitbox con `world_size`**, así la bala alcanza a un enemigo al otro lado del borde del mundo.
- **La explosión conserva la velocidad del enemigo** (LC-COL-06), porque usa `destroy_with_explosion`.

# Disparo especial: tres balas al frente y una atrás (LC-HAB-01, LC-JUG-04)

Si el nivel da la habilidad especial, el jugador dispara con Z cuatro balas: tres al frente, abiertas en abanico, y una atrás. Sin la habilidad dispara dos (una al frente y una atrás). Al empezar el nivel aparece un mensaje que avisa de la habilidad.

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CSpecialShot` | `src/ecs/components/c_special_shot.py` | `forward_bullets` (balas al frente) y `spread_degrees` (ángulo entre balas vecinas). |

## Sistemas y funciones

| Nombre | Archivo | Qué hace |
| --- | --- | --- |
| `system_player_fire` | `src/ecs/systems/s_player_fire.py` | Si el jugador tiene `CSpecialShot`, dispara `forward_bullets` balas en abanico al frente; si no, una. Siempre una atrás. |
| `fan_directions` | `src/ecs/systems/s_player_fire.py` | Reparte `count` direcciones simétricas alrededor de la dirección del jugador, separadas `spread_degrees`. |
| `create_special_shot_message` | `src/create/prefab_special_message.py` | Crea el texto de interfaz del mensaje, con `CLifetime` y `CTagHideOnPause`. |

## Configuración

- `assets/cfg/levels/*.json`: clave `special` (`true` si el nivel da la habilidad; si falta, no la da). Documentada en `docs/formato-niveles.md`.
- `assets/cfg/player.json`, bloque `special_shot`: `forward_bullets`, `spread_degrees`, `message_duration` y `message` (texto, anclaje, alineación y color).

## Por qué se diseñó así

- **La habilidad es un componente.** `CSpecialShot` solo está en el jugador cuando el nivel la da, y `system_player_fire` pregunta si lo tiene. No hay banderas ni subclases del jugador.
- **La habilidad se define por nivel.** La clave `special` del nivel decide si el prefab agrega el componente (LC-HAB-01.2).
- **Las balas son las mismas.** El abanico solo cambia la dirección de cada bala; usan el prefab, la hitbox y el borrado al salir de pantalla de las balas normales.
- **La cantidad de balas y el ángulo están en el JSON.** Se ajustan sin tocar código.
- **El mensaje es una entidad de interfaz con `CLifetime`.** Se borra solo, como se recomendó en las correcciones para entidades temporales, y se esconde en pausa.
- **Valores provisionales.** El ángulo (12°) y la duración del mensaje (2.5 s).

# Control con gamepad (LC-GPD-01, bono)

El juego se puede jugar con teclado, con gamepad o con los dos a la vez. El gamepad usa el mismo sistema de comandos que el teclado (patrón Command), así que las escenas no saben de dónde viene cada acción.

## Controles

| Acción | Teclado | Gamepad |
| --- | --- | --- |
| Dirección | Flechas | Stick izquierdo o cruceta |
| Disparar / aceptar | Z | A / X (botón 0) |
| Segunda habilidad / volver | X | B / círculo (botón 1) |
| Pausa | P / Esc | Start (botón 7) |

## Componentes

| Componente | Archivo | Qué guarda |
| --- | --- | --- |
| `CGamepadBinding` | `src/ecs/components/c_gamepad_binding.py` | Tipo de fuente (`BUTTON`, `AXIS`, `HAT`), índice, signo del eje, dirección de la cruceta y zona muerta. |

Cada comando de gamepad es una entidad con `CInputCommand` (nombre de la acción) y `CGamepadBinding`.

## Sistemas, servicios y funciones

| Nombre | Archivo | Qué hace |
| --- | --- | --- |
| `system_input` | `src/ecs/systems/s_input.py` | Traduce teclas y eventos del gamepad en comandos. Los ejes y la cruceta generan START al activarse y END al soltarse. |
| `create_gamepad_input` | `src/create/prefab_input.py` | Crea los comandos de gamepad a partir de `gamepad.json`. |
| `GamepadService` | `src/engine/services/gamepad_service.py` | Abre los gamepads conectados y atiende conexión y desconexión. |

## Configuración

`assets/cfg/gamepad.json`:
- `dead_zone`: desde qué valor del stick (0 a 1) cuenta como presionado.
- `buttons`: acción → lista de botones.
- `axes`: acción → lista de `{axis, sign}` (eje y sentido).
- `hats`: acción → lista de `{hat, x | y}` (cruceta).

Los nombres de acción son los de `input.json`.

## Por qué se diseñó así

- **Mismos comandos que el teclado.** El gamepad no toca la lógica del juego: cualquier escena que reconoce `PLAYER_LEFT` o `MENU_ACCEPT` funciona con mando sin cambios. Cambiar entre teclado y gamepad es automático.
- **Cada fuente es una entidad.** Teclado y gamepad son comandos distintos para la misma acción, igual que una acción puede tener varias teclas.
- **Clave negativa única por comando de gamepad.** Las escenas guardan qué teclas están presionadas por `(acción, clave)`; así, flecha y stick a la vez se suman y soltar uno no cancela el otro.
- **Los ejes se convierten en START y END.** Un stick analógico se vuelve un botón con zona muerta, y solo se genera un evento al cambiar de estado, no uno por cada pequeño movimiento.
- **El servicio abre los mandos.** pygame no entrega eventos de un gamepad hasta que se abre; `GamepadService` lo hace al iniciar y al conectar, y lo olvida al desconectar.
- **Todo en JSON.** Los números de botón varían según el mando y el sistema; se ajustan sin tocar código.
- **Límite conocido.** Los índices siguen el esquema de Xbox (A=0, B=1, Start=7). No se probó con un mando físico ni en la versión web.

---

# Sprite de la nave con 8 orientaciones (RNF)

La nave usa el sprite de la hoja del curso y gira según su dirección. Issue [#95](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/95), [PR #92](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/92).

> Sección agregada en la [[auditoría del 16 de noviembre|Auditoria-codigo-wiki-proyecto]] a partir del código de `main`.

## Componentes

- `CDirectionalSprite` (`src/ecs/components/c_directional_sprite.py`): los 8 cuadros de la nave ya girados (`frames`) y cuál se está mostrando (`current`).

## Sistemas y funciones

- `system_player_sprite` (`src/ecs/systems/s_player_sprite.py`): mira la dirección de `CPlayerMovement` y, solo si cambió, pone en `CSurface` el cuadro que corresponde.
- `direction_index(direction_x, direction_y, frame_count)`: convierte la dirección en un índice de 0 a 7, en pasos de 45° y en sentido horario desde "arriba".
- `build_directional_frames` y `get_directional_frames` (`src/create/prefab_player.py`): generan los 8 cuadros girando la imagen y los guardan en el servicio de imágenes.

## Configuración (`assets/cfg/player.json`)

- `image`: ruta del sprite (`assets/img/player.png`, apuntando hacia arriba). Sin esta clave la nave vuelve a ser un cuadrado de `color`.
- `size`: lienzo de cada cuadro (24 x 24). Debe alcanzar para la imagen girada 45°.

## Por qué se diseñó así

- **Los cuadros se generan una vez**, al crear al jugador, y quedan en caché. Girar la imagen en cada frame sería más lento y la degradaría.
- **Todos los cuadros miden lo mismo.** La imagen girada se centra en un lienzo fijo, así el sprite no "salta" al girar y la hitbox sigue centrada.
- **Un error claro si la imagen no cabe.** Si la rotación no entra en `size`, se lanza `ValueError` al crear al jugador y no se recorta en silencio.
- **La hitbox no depende del sprite**: sigue siendo la de `player.json` (12 x 12).

Pruebas en `tests/test_player_sprite.py`.
