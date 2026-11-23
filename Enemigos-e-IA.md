# Enemigos e IA

Cómo se mueven y deciden los enemigos I, P y E. Cubre el prototipo de steering ([#11](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/11), `LC-ENE-02`, `OBJB-03`) y los tipos de enemigo con patrón State ([#18](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/18), `LC-TEN-01` a `LC-TEN-03`, `OBJ-08`), el spawner (#28), las bases (#19), las torretas (#20), la destrucción de bases (#21) y el núcleo que lanza enemigos E (#27).

La idea central es separar **qué** hace un enemigo de **cómo** se mueve:

- `system_enemy_state` decide qué hace (perseguir, huir, vagar, ir recto) cambiando los pesos de `CSteering`.
- `system_steering` convierte esos pesos en un cambio de `CVelocity`.
- `system_movement` (compartido) aplica la velocidad a la posición.

Así, agregar un tipo de enemigo nuevo es casi siempre cuestión de configuración en `enemies.json`, no de código.

## Steering (#11)

Con *steering behaviours* la velocidad no se fija de golpe: cada frame se calcula una fuerza (aceleración) y la velocidad cambia de forma gradual. Por eso los enemigos giran en curva en lugar de apuntar instantáneamente al jugador.

### `CSteering`

`src/ecs/components/c_steering.py`. Solo datos.

| Campo | Qué es |
| --- | --- |
| `max_speed` | Velocidad máxima (px/s). Un poco mayor que la del jugador (`LC-ENE-02.2`) |
| `max_force` | Aceleración máxima (px/s²). Más bajo = giros más abiertos |
| `seek_weight` | Peso de la persecución |
| `flee_weight` | Peso de la huida (I al irse) |
| `wander_strength` | Peso del desvío aleatorio. Más alto = se desvía más (`LC-ENE-02.1`) |
| `wander_rate` | Qué tan rápido cambia el desvío (rad/s) |
| `constant_speed` | Si es `true`, el steering solo cambia el rumbo y la rapidez se queda en `max_speed` |
| `wander_angle`, `last_force` | Estado interno (no se configuran) |

### `system_steering(world, delta_time, target, world_size=None, rng=None)`

`src/ecs/systems/s_steering.py`. Para cada entidad con `CTransform`, `CVelocity` y `CSteering`:

1. Actualiza `wander_angle` con un paso aleatorio, limitado a ±90°.
2. Suma las fuerzas: `seek * seek_weight + flee * flee_weight + wander * wander_strength`.
3. Aplica la fuerza a `CVelocity`:
   - Sin `constant_speed`: limita la fuerza a `max_force`, la integra y limita la velocidad a `max_speed`.
   - Con `constant_speed`: solo gira la velocidad hacia `vel + fuerza`, como máximo `max_force / max_speed` rad/s, y mantiene la rapidez en `max_speed`.

No toca la posición. `target` es la posición del jugador y `rng` permite pasar un `random.Random` con semilla para que las pruebas sean reproducibles.

Las funciones de cálculo son puras (no usan esper ni la pantalla) para probarlas aisladas: `truncate`, `wrapped_delta`, `seek`, `flee`, `wander`, `steering_force`, `turn_towards`.

### Decisiones de diseño

- **Wraparound (`RF-06`).** `wrapped_delta` con `world_size` devuelve el camino más corto entre dos puntos en un mundo toroidal, así que el enemigo persigue cruzando el borde cuando es más corto. El sistema de wraparound (#7) debe usar el mismo `world_size`.
- **Rapidez constante.** Sin ella, al vagar el enemigo se frenaba hasta ~28 px/s y quedaba más lento que el jugador, lo que incumple `LC-ENE-02.2`. Con ella el enemigo nunca frena; si no alcanza al jugador, lo rodea.
- **Tasa de giro.** Con rapidez constante, un simple reescalado de la velocidad perdía la parte de la fuerza paralela a ella y el enemigo giraba a ~1 rad/s sin importar `max_force`. Por eso se gira explícitamente a `max_force / max_speed` rad/s. El radio de giro es `max_speed² / max_force`: con 65 px/s y `max_force` 120 son unos 35 px; con 200 serían unos 21 px.
- **Dificultad (`LC-ENE-02.1`).** `create_enemy` recibe `wander_scale`, que multiplica `wander_strength` de todos los estados. Falta definir quién lo calcula a partir de la ronda (#28, #39).

## Tipos de enemigo y estados (#18)

### `CEnemyState` y `EnemyState`

`src/ecs/components/c_enemy_state.py`.

| Estado | Quién | Qué hace |
| --- | --- | --- |
| `CHASE` | I, P | Persigue al jugador |
| `LEAVE` | I | Huye del jugador y desaparece al alejarse |
| `WANDER` | P | Se mueve al azar, sin perseguir |
| `AIM` | E | Apunta al jugador una sola vez (dura un frame) |
| `STRAIGHT` | E | Va recto y desaparece al alejarse |

`CEnemyState` guarda el estado actual, el tiempo en ese estado, la configuración de cada estado y los valores de steering base del tipo. Al entrar a un estado se restauran los valores base y se aplican los del estado; solo se pueden sobrescribir `seek_weight`, `flee_weight`, `wander_strength` y `max_force` (`STEERING_OVERRIDES`).

`CTagEnemy(enemy_type, points)` marca la nave y guarda los puntos que da al destruirla (50, 60 o 70), para que los lea el sistema de puntaje (#16).

### `system_enemy_state(world, delta_time, target, world_size=None)`

`src/ecs/systems/s_enemy_state.py`. Transiciones:

- **I:** `CHASE` → (`duration`) → `LEAVE` → (lejos o `duration`) → se elimina.
- **P:** `CHASE` → (`duration`) → `WANDER`, y se queda vagando.
- **E:** `AIM` → (inmediato) → `STRAIGHT` → (ya pasó al jugador y está lejos, o `duration`) → se elimina.

"Lejos" significa que se está alejando del jugador **y** su distancia supera `despawn_distance`. Como el mundo hace wraparound, un enemigo nunca sale de verdad, así que hace falta esta regla; `despawn_distance` debe ser menor que la mitad del mundo o nunca se cumple. Irse no es morir: no hay explosión ni puntos.

El borrado es diferido (`world.delete_entity(entity)`). `Scene.simulate` limpia las entidades muertas después de cada `do_update`, así que no hace falta nada más.

### Orden de los sistemas

En cada frame:

```
system_enemy_state → system_steering → system_movement → wraparound
```

`system_enemy_state` va antes porque ajusta los pesos que usa `system_steering`. Este orden está en `PlayScene.do_update` (`src/scenes/play_scene.py`), que pasa la posición del jugador como `target` y `world_size=None` hasta que exista el wraparound (#7).

### `create_enemy(world, enemies_info, pos, enemy_type, wander_scale=1.0)`

`src/create/prefab_enemy.py`. Crea la nave con `CTransform`, `CVelocity`, `CSurface`, `CSteering`, `CEnemyState` y `CTagEnemy`. Copia la configuración de los estados antes de escalar el desvío, para no modificar el `dict` cargado por `configs_service`. Mientras no haya sprites se dibuja como un cuadrado de color.

## Spawner de enemigos (#28)

Hace aparecer enemigos durante el nivel (`LC-ENE-01`). Salen al azar por cualquiera de los cuatro lados, justo fuera de lo que ve la cámara, para que entren a la pantalla en vez de aparecer de golpe. Cada nivel define su propio ritmo, así la dificultad sube de nivel en nivel.

### `CEnemySpawner`

Hay uno por nivel y sale del bloque `"spawner"` del JSON del nivel. Un nivel sin ese bloque no tiene spawner.

| Campo | Significado |
| --- | --- |
| `interval` | Segundos entre apariciones |
| `initial_delay` | Segundos antes de la primera (por defecto, `interval`) |
| `max_alive` | Tope de enemigos vivos; si se llega, se espera al siguiente intervalo |
| `weights` | Probabilidad relativa de cada tipo, p. ej. `{"I": 3, "P": 2, "E": 1}`. Peso 0 = no sale |
| `wander_scale` | Cuánto se desvían los enemigos del nivel (`LC-ENE-02.1`); 1 es lo de `enemies.json` |
| `active` | No sale del JSON. En `False` no aparecen enemigos (alerta VERDE, #29) |
| `rate_multiplier` | No sale del JSON. 2.0 duplica el ritmo (alerta ROJA, #29) |

Ejemplo, en `assets/cfg/levels/level_test.json`:

```json
"spawner": {
  "initial_delay": 3.0,
  "interval": 2.5,
  "max_alive": 6,
  "weights": { "I": 3, "P": 2, "E": 1 },
  "wander_scale": 1.0
}
```

`assets/cfg/spawner.json` guarda lo que es igual en todos los niveles: `offscreen_margin`, los píxeles fuera del borde de la vista donde aparece el enemigo.

### `system_enemy_spawner(world, delta_time, camera, enemies_info, margin, rng=None)`

- Descuenta `delta_time × rate_multiplier` y, al llegar a cero, crea un enemigo con `create_enemy` y vuelve a esperar `interval`.
- Si ya hay `max_alive` enemigos vivos, ese intervalo no crea nada. Cuentan todos los `CTagEnemy`, también los que lance el núcleo (#27).
- La posición se calcula respecto a la cámara y se ajusta con `wrap_position`, así funciona cerca de los bordes del mundo.
- Va en `PlayScene.do_update` antes de `system_enemy_state`, para que el enemigo nuevo decida su estado en el mismo paso.
- Las teclas 1, 2 y 3 del modo de depuración siguen creando enemigos a pedido, además de los del spawner.

### Para el sistema de alertas (#29)

El spawner ya tiene lo que necesitan las alertas: en VERDE se pone `active = False`; en AMARILLA, `active = True` con `rate_multiplier = 1`; en ROJA, `rate_multiplier = 2`. Quien lo hace es `system_alert`; ver [Alerta VERDE, AMARILLA y ROJA](#alerta-verde-amarilla-y-roja-29).

## Bases (#19)

Cubre [#19](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/19): `LC-BAS-02`, `LC-BAS-03`, `LC-BAS-04` y `RF-09.1`/`RF-09.3` ([PR #69](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/69)).

Una base son **ocho entidades**: el cuerpo, seis torretas y el núcleo. Cada pieza tiene su `CTransform`, su `CSurface` y su `CHitBox`, para que se pueda destruir por separado (ver [Destrucción de bases](#destrucción-de-bases-21)).

| Pieza | Archivo | Qué es |
| --- | --- | --- |
| `CBase(orientation, turrets, core)` | `src/ecs/components/c_base.py` | Va en el cuerpo y relaciona la base con sus seis torretas y su núcleo |
| `BaseOrientation` | `src/ecs/components/c_base.py` | `HORIZONTAL` o `VERTICAL` |
| `CTagBase`, `CTagBaseTurret`, `CTagBaseCore` | `src/ecs/components/tags/c_tag_base.py` | Identifican el cuerpo, cada torreta y el núcleo |
| `create_bases(world, base_info, level_info)` | `src/create/prefab_base.py` | Crea todas las bases de `level_info["bases"]`, con el modo de núcleo del nivel (#27) |
| `create_base(world, base_info, center, orientation, core_mode=STATIC, wander_scale=1.0)` | `src/create/prefab_base.py` | Crea una base con centro en `center` |
| `rotate_offset`, `parse_orientation` | `src/create/prefab_base.py` | Rotación de la disposición y validación del texto del JSON |

El **nivel** dice dónde va cada base y cómo está orientada:

```json
"bases": [
  { "pos": { "x": 56, "y": 48 }, "orientation": "horizontal" },
  { "pos": { "x": 204, "y": 150 }, "orientation": "vertical" }
]
```

`assets/cfg/base.json` dice cómo es una base: tamaño y color (o `image`) de `body`, `core` y `turret`, la `hitbox` de cada pieza, los seis `turret_offsets` respecto al centro y los puntos de cada pieza (`points`, desde #21).

### Decisiones de diseño

- **`base.json` describe la base horizontal; la vertical es la misma rotada 90°.** `rotate_offset` convierte `(x, y)` en `(-y, x)` y los sprites y las hitbox giran igual. Así no hay dos disposiciones que mantener.
- **La orientación queda guardada en `CBase`**, porque marca por dónde es vulnerable el núcleo (#21).
- **`CBase.turrets` es una lista de entidades.** Al destruir una torreta se quita de la lista, y la base cae cuando la lista queda vacía (#21).
- **Ninguna pieza tiene `CVelocity`**, así que los sistemas de movimiento y de steering no las tocan (`LC-BAS-02`).
- **Los errores de configuración se detectan al cargar el nivel**, con un mensaje que dice qué archivo y qué base: una orientación inválida, o un `turret_offsets` que no tenga seis entradas.
- **Mientras no haya sprites se dibujan rectángulos de color.** Con `image` en `base.json` se usa el sprite sin cambiar código.

## Torretas (#20)

Cubre [#20](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/20): `LC-BAS-05` y `LC-BAS-05.1` ([PR #70](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/70)).

| Pieza | Archivo | Qué es |
| --- | --- | --- |
| `CTurret` y `TurretState` | `src/ecs/components/c_turret.py` | Estado (`CLOSED` u `OPEN`), distancia de activación, intervalo propio, tiempo para el próximo disparo y el aspecto en cada estado |
| `system_turret(world, delta_time, player_center, bullet_info, world_size)` | `src/ecs/systems/s_turret.py` | Abre o cierra cada torreta según la distancia al jugador y dispara las abiertas |
| `create_turret_bullet` | `src/create/prefab_bullet.py` | Bala pequeña hacia el jugador, con `CLifetime` y capa `ENEMY_BULLET` |
| `system_enemy_bullet_collision` | `src/ecs/systems/s_enemy_bullet_collision.py` | Un enemigo que toca una bala de torreta muere, con explosión, y la bala se borra |

Configuración en `base.json`:

| Clave | Qué es |
| --- | --- |
| `turret.activation_distance` | Distancia a la que la torreta se abre (90 px) |
| `turret.fire_interval` | Rango `min`/`max` del que cada torreta sortea su intervalo (1,2 a 2,4 s) |
| `turret.open_color` u `open_image` | Aspecto de la torreta abierta |
| `bullet` | Tamaño, color, velocidad (25 px/s) y vida (7 s) de la bala. Lenta para que se pueda esquivar; la vida larga mantiene su alcance (unos 175 px) |

### Decisiones de diseño

- **Cada torreta sortea su intervalo y un desfase inicial**, para que las seis no disparen a la vez (`LC-BAS-05`, "a diferentes intervalos").
- **El reloj solo corre con la torreta abierta.** Al acercarse, el jugador no recibe una ráfaga acumulada.
- **La distancia se mide con wraparound** (`wrapped_delta`), igual que el steering: una torreta junto al borde ve al jugador del otro lado.
- **`system_turret` va antes de `system_movement`**, para que la bala nueva avance en el mismo frame.
- **Las balas atraviesan las bases** porque solo se cruzan las capas `ENEMY_BULLET` y `ENEMY`. Un enemigo muerto por una torreta no da puntos: no lo derribó el jugador.
- **El choque de estas balas con el jugador** lo resuelve `system_player_death`, del área de [[Jugador y combate|Jugador-y-combate]].

## Destrucción de bases (#21)

Cubre [#21](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/21): `LC-BAS-01`, `LC-BAS-07`, `LC-BAS-07.1` y `LC-BAS-07.2` ([PR #97](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/97)).

Las balas del jugador destruyen las bases de dos formas:

- **Torreta por torreta.** Una bala que toca una torreta la destruye con explosión, se borra y suma 200. La torreta sale de `CBase.turrets`. Con la sexta cae la base entera y se suman 1500 más: 2700 por base (`LC-BAS-07.1`).
- **Un disparo al núcleo.** Si la bala viaja sobre todo a lo largo del eje de la base, la base cae completa y suma 1500. Las torretas que quedaban explotan, pero no suman (`LC-BAS-07.2`). Con otro rumbo, la bala se gasta sin dañar nada.

| Pieza | Archivo | Qué es |
| --- | --- | --- |
| `CBasePart(base)` | `src/ecs/components/c_base_part.py` | Va en cada torreta y en el núcleo y apunta al cuerpo de su base |
| `system_player_bullet_base(world, points_info, world_size)` | `src/ecs/systems/s_base_destruction.py` | Cruza `PLAYER_BULLET` con `BASE_CORE` y `BASE_TURRET`, decide qué pieza cae y suma el puntaje |
| `heading_hits_core(velocity, orientation)` | `src/ecs/systems/s_base_destruction.py` | Dice si el rumbo de la bala vale contra el núcleo |
| `hit_turret(world, turret, points_info)` | `src/ecs/systems/s_base_destruction.py` | Destruye una torreta y, si era la última, la base |
| `destroy_base(world, base, points_info)` | `src/ecs/systems/s_base_destruction.py` | Borra el cuerpo, el núcleo y las torretas que queden, cada pieza con su explosión, y devuelve el premio de la base |

Configuración en `base.json`:

| Clave | Qué es |
| --- | --- |
| `points.turret` | Puntos por torreta (200) |
| `points.base` | Puntos por la base (1500) |
| `turret_offsets` | Seis torretas en hexágono con vértices arriba y abajo: `(0, -20)`, `(±17, -10)`, `(±17, 10)` y `(0, 20)` |

### Decisiones de diseño

- **Las torretas dejan libre el eje de la base.** Con la disposición anterior, las torretas en `(±26, 0)` tapaban el eje horizontal, y una bala chocaba con ellas antes de llegar al núcleo. El hexágono deja un corredor libre hasta el núcleo en las dos orientaciones. Una prueba lo verifica con los `turret_offsets` reales de `base.json`.
- **El núcleo depende del rumbo de la bala, no de la cara por la que entró.** En una base horizontal vale `|vel.x| > |vel.y|`, y en una vertical `|vel.y| > |vel.x|`. El sentido da igual. Una diagonal exacta o una velocidad cero no valen. Como el corredor está libre, una bala con ese rumbo solo llega al núcleo por el eje.
- **El núcleo es vulnerable en cualquier estado de su animación.** [#27](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/27) no cambió este contrato: cerrado, abriéndose, abierto o cerrándose, un disparo por el eje destruye la base. `CBaseCore.state` queda expuesto si más adelante se quiere que solo sea vulnerable abierto.
- **`CBasePart` lleva de la pieza a su base sin buscar en todas las `CBase`.**
- **Cada bala afecta a una sola pieza**, con una prioridad fija si en el mismo paso solapa varias:
  1. El núcleo, si el rumbo vale.
  2. La torreta cuyo centro está más cerca del centro de la bala. Si hay empate, la de menor id.
  3. El núcleo con un rumbo que no vale: la bala solo se gasta.

  La prioridad no depende del orden en que se crearon las entidades.
- **Nada suma dos veces.** Antes de cada reacción se comprueba con `entity_exists` que la bala y la pieza sigan vivas, como en `system_player_bullet_obstacle`. `destroy_base` es idempotente: si la base ya cayó en este paso, devuelve 0 y no crea más explosiones. Si una bala destruye la última torreta y otra acierta al núcleo en el mismo paso, el premio de la base se suma una vez. Si todas las piezas que tocaba una bala ya cayeron en este paso, esa bala no se gasta.
- **Funciona con bases partidas por el borde del mundo**, porque usa `system_collision` y `wrapped_delta` con `world_size`.
- **Solo las balas del jugador destruyen bases**, incluidas las del disparo especial (#30). Las balas de torreta, las minas y los choques del jugador no les hacen nada.
- **Orden en `PlayScene.do_update`.** El sistema va después de `system_player_bullet_obstacle`, para que una bala ya gastada en un obstáculo no dañe la base, y antes de `system_score_hud` y `system_minimap`. También va después de `system_player_bullet_enemy` ([#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96)): una bala ya gastada en un enemigo no daña la base.
- **`delete_entity` es diferido.** Una base destruida deja de disparar, de verse en el minimapa y de hacer rebotar enemigos a más tardar en el paso siguiente. El código que cuente bases vivas ([#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26)) tiene que filtrar con `entity_exists`.

Pruebas en `tests/test_base_destruction.py`.

## Núcleo de las bases (#27)

Cubre [#27](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/27): `LC-BAS-06`, `LC-BAS-06.1`, `LC-TEN-04` y `RF-09.2` ([PR #104](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/104)).

El núcleo deja de ser un rectángulo fijo. Cada nivel elige cómo se comporta el núcleo de **todas** sus bases:

- **`static`**: el núcleo se ve abierto desde que se crea y nunca lanza enemigos (`LC-BAS-06.1`).
- **`cycling`**: empieza cerrado y repite `closed` → `opening` → `open` → `closing`. Cada vez que pasa de `opening` a `open` lanza **un** enemigo E centrado en el núcleo (`LC-BAS-06`, `LC-TEN-04`). Mientras sigue abierto no salen más.

| Pieza | Archivo | Qué es |
| --- | --- | --- |
| `CBaseCore(base, mode, state, durations, surfaces, wander_scale)` | `src/ecs/components/c_base_core.py` | Va en el núcleo: base propietaria, modo, estado, segundos en el estado, duración y aspecto (ya rotado) de cada estado, y el `wander_scale` del E |
| `CoreMode`, `CoreState`, `NEXT_CORE_STATE` | `src/ecs/components/c_base_core.py` | `STATIC`/`CYCLING`, los cuatro estados y el orden del ciclo |
| `system_base_core(world, delta_time, enemies_info, can_launch=True, rate_multiplier=1.0)` | `src/ecs/systems/s_base_core.py` | Avanza el ciclo de cada núcleo `cycling`, cambia su aspecto y lanza un E en cada apertura. Devuelve los E creados |
| `set_core_surface(world, core, surface)` | `src/ecs/systems/s_base_core.py` | Cambia el aspecto sin mover el centro ni la hitbox, aunque cambie el tamaño |
| `CLeavingBase(base)` | `src/ecs/components/c_leaving_base.py` | Marca al E que acaba de salir del núcleo para que no rebote contra su propia base mientras la toca |
| `parse_core_mode`, `core_durations`, `core_looks` | `src/create/prefab_base.py` | Leen y validan el modo del nivel y la sección `core` de `base.json` |

### Configuración

En el **JSON del nivel**, el modo:

```json
"core": { "mode": "cycling" }
```

Sin el bloque `core`, o sin `mode`, el nivel usa `static`. Así los niveles anteriores a #27 no cambian.

En **`assets/cfg/base.json` > `core`**, el aspecto y los tiempos. Se conservan `size`, `color` (o `image`), `hitbox` y `offset`, y se agregan:

| Clave | Valor actual | Qué es |
| --- | --- | --- |
| `durations.closed` | 3,0 s | Tiempo cerrado |
| `durations.opening` | 0,6 s | Tiempo abriéndose |
| `durations.open` | 1,0 s | Tiempo abierto |
| `durations.closing` | 0,6 s | Tiempo cerrándose |
| `states.closed` | 6×6, morado oscuro | Aspecto cerrado |
| `states.opening` | 9×9, amarillo | Aspecto abriéndose |
| `states.open` | 12×12 (el de `core`), rosa | Aspecto abierto. Es el que muestra siempre el modo `static` |
| `states.closing` | 9×9, naranja | Aspecto cerrándose |

Cada estado lleva `image` o `color`; `size`, `hitbox` y lo que falte se toman de `core`. Sin `states`, los cuatro estados usan el aspecto de `core`. Las duraciones solo se usan en `cycling` y tienen que ser mayores que 0.

El esquema completo y el modo de cada ronda están en [`docs/formato-niveles.md`](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/blob/main/docs/formato-niveles.md).

### Modo de cada ronda

| Rondas | `core.mode` |
| --- | --- |
| 1 a 3 | `static` |
| 4 a 10 | `cycling` |

Así la dificultad sube con la ronda (`LC-BAS-06.1`). Para cambiar el reparto basta con editar `core.mode` en cada `level_XX.json`.

### Niveles de prueba

`assets/cfg/levels/level_test.json` (`static`) y `assets/cfg/levels/level_test_cycling.json` (`cycling`) tienen una base horizontal y otra vertical cada uno. No están en `levels.json`, así que el juego no los carga solo. Para jugarlos:

1. En `assets/cfg/levels.json`, poner las rutas de los dos niveles de prueba al principio de `levels`:

   ```json
   "levels": [
     "assets/cfg/levels/level_test.json",
     "assets/cfg/levels/level_test_cycling.json",
     "assets/cfg/levels/level_01.json",
     ...
   ]
   ```

2. Correr el juego y aceptar JUGAR con la RONDA 1 (`static`). La ronda que se carga es `PlayScene.level_index`, que sale del selector de ronda del título. Para el `cycling`, elegir la RONDA 2 en el título, o en la partida usar la trampa `N` para saltar de ronda.
3. No subir ese cambio de `levels.json`.

Sin tocar nada, también se ven los dos modos en el juego normal: RONDA 1 a 3 para `static` y RONDA 4 a 10 para `cycling`.

### Decisiones de diseño

- **El modo es del nivel y no de cada base**, como pide el issue: todas las bases de un nivel se comportan igual. `create_base` conserva `static` por defecto para que sus llamadas anteriores no cambien.
- **El ciclo usa `delta_time` y conserva el tiempo sobrante.** El sobrante pasa al estado siguiente dentro de un `while`, así un `delta_time` largo atraviesa varios estados y lanza un E por cada apertura que atraviese, sin perder ni duplicar lanzamientos.
- **El E nace centrado en el núcleo.** `create_enemy` recibe la esquina superior izquierda, así que se le resta la mitad del tamaño del E de `enemies.json`. Usa `create_enemy(..., EnemyType.E, wander_scale=...)` sin duplicar su máquina de estados, con el `spawner.wander_scale` del nivel (1,0 si falta).
- **Orden en `PlayScene.do_update`:** `system_alert` → `system_enemy_spawner` → `system_base_core` → `system_enemy_state`. El E recién lanzado procesa `AIM` en el mismo paso: con una dirección válida hacia el jugador (con wraparound) pasa a `STRAIGHT` y mantiene el rumbo; con dirección cero se queda en `AIM`.
- **El núcleo no depende del spawner.** Lanza aunque no haya spawner, esté inactivo o se haya llegado a `max_alive`, y con el jugador lejos. Los E del núcleo sí tienen `CEnemy` y cuentan para el `max_alive` del spawner, sin cambiar sus reglas.
- **Lo que sí lo afecta es la alerta** ([#29](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/29), que llegó después): en VERDE el ciclo sigue pero no lanza (ni guarda el lanzamiento para después) y en ROJA el ciclo avanza más rápido. Por eso `system_base_core` recibe `can_launch` y `rate_multiplier`.
- **Cambiar de aspecto no mueve el centro.** `set_core_surface` desplaza `CTransform.pos` y `CHitBox.offset` la mitad de lo que cambia el tamaño. Las superficies de cada estado se rotan al crear la base, igual que el resto de piezas, así funciona en bases horizontales y verticales.
- **Un núcleo sin base no hace nada.** Si la base no existe o su `CBase.core` ya no apunta al núcleo, el sistema lo salta. Al destruir la base, `destroy_base` (#21) borra el núcleo; no hizo falta cambiar `s_base_destruction.py`.
- **`CLeavingBase` evita un rebote falso.** El E nace dentro del cuerpo de su base y `system_enemy_bounce` (#22) lo sacaba en el primer paso empujándolo a un borde, a veces invirtiéndole el rumbo. Con la marca no rebota contra su propia base mientras la toca; al dejar de tocarla se le quita y rebota como cualquier enemigo.
- **Los errores se detectan al cargar el nivel**, con un mensaje que nombra el archivo y el campo: un `core.mode` desconocido, una duración que falte o no sea mayor que 0, o un estado sin `image`/`color` o sin tamaño.
- **Mientras no haya sprites, cada estado es un rectángulo de color.** Con `image` en `states` se usa el sprite sin cambiar código.

Pruebas en `tests/test_base_core.py` (29).

## Alerta VERDE, AMARILLA y ROJA (#29)

Cubre [#29](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/29): `LC-ALE-01` a `LC-ALE-05` y `RF-15` ([PR #106](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/106)). Cada nivel tiene una condición de alerta que regula a los enemigos y se ve en el HUD ("CONDITION", en la columna derecha).

| Estado | Cuándo | Qué hace |
| --- | --- | --- |
| VERDE | Al empezar el nivel, y durante `base_destroyed_green_duration` s después de destruir una base en AMARILLA | El spawner se apaga y los núcleos `cycling` siguen su ciclo sin lanzar E |
| AMARILLA | A los `green_duration` s de juego | El spawner y los núcleos funcionan como dice el nivel |
| ROJA | Cuando el tiempo total llega a `red_after`, desde cualquier estado | Enemigos al doble de velocidad y apariciones al doble de ritmo. Ya no baja |

Cada cambio suena una vez (`LC-ALE-05`). El tiempo no corre durante BLAST OFF, la pausa ni la espera al pasar de ronda. Al pasar de ronda, continuar tras la derrota o saltar de ronda con la trampa N, la alerta vuelve a VERDE desde cero.

### Componentes y sistemas

| Pieza | Archivo | Qué es |
| --- | --- | --- |
| `CAlert`, `AlertState`, `AlertSettings` | `src/ecs/components/c_alert.py` | Una por nivel: estado, tiempo en el estado, tiempo total, si el VERDE es temporal y las bases destruidas pendientes |
| `CAlertBoost(factor)` | `src/ecs/components/c_alert_boost.py` | Marca del enemigo que ya recibió el multiplicador de velocidad de ROJA |
| `CAlertText` | `src/ecs/components/c_alert_text.py` | Texto del HUD con el nombre y el color de cada estado |
| `system_alert(world, delta_time)` | `src/ecs/systems/s_alert.py` | Avanza la alerta, cambia de estado, pide el sonido y apaga o prende el spawner. Devuelve los estados a los que entró |
| `system_alert_speed(world)` | `src/ecs/systems/s_alert.py` | En ROJA multiplica una sola vez `max_speed` y la velocidad de cada enemigo, vivos y nuevos |
| `system_alert_hud(world)` | `src/ecs/systems/s_alert.py` | Copia el texto y el color del estado al `CText` del HUD |
| `record_base_destroyed`, `alert_allows_launch`, `alert_rate_multiplier`, `get_alert` | `src/ecs/systems/s_alert.py` | Lo que usan `destroy_base` (#21) y `system_base_core` (#27) |
| `create_alert`, `create_alert_hud`, `load_alert_settings` | `src/create/prefab_alert.py` | Crean la alerta en VERDE y el texto del HUD, y validan la configuración |

Orden en `PlayScene.do_update`: `system_alert` → `system_enemy_spawner` → `system_base_core` → `system_alert_speed` → `system_enemy_state`. Así un cambio de alerta ya rige las apariciones del mismo paso, y el E recién lanzado sale de `AIM` con la velocidad de ROJA.

### Configuración

`assets/cfg/alerts.json`:

| Clave | Valor | Qué es |
| --- | --- | --- |
| `green_duration` | 5 s | Cuánto dura el VERDE inicial |
| `base_destroyed_green_duration` | 5 s | Cuánto dura el VERDE después de destruir una base |
| `red_after` | 120 s | Tiempo total de juego en el que pasa a ROJA |
| `red_speed_multiplier` | 2 | Velocidad de los enemigos en ROJA |
| `red_rate_multiplier` | 2 | Ritmo del spawner y de los núcleos en ROJA |
| `sounds` | `assets/snd/alert_*.ogg` | Sonido de cada estado. Son los definitivos del #38 ([PR #108](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/108)) |
| `hud` | | Texto "CONDITION", posición del nombre y texto y color de cada estado |

Un nivel puede cambiar solo para sí los tiempos y los multiplicadores con un bloque `"alert"`, por ejemplo `"alert": { "red_after": 90 }`. Sonidos y HUD van solo en `alerts.json`. Hoy ninguna de las 10 rondas trae el bloque, así que todas usan los valores generales. El formato está en `docs/formato-niveles.md`.

### Decisiones de diseño

- **La alerta manda sobre el spawner y los núcleos, no al revés.** El spawner ya tenía `active` y `rate_multiplier` para esto (ver [Para el sistema de alertas](#para-el-sistema-de-alertas-29)). `system_base_core` recibe `can_launch` y `rate_multiplier` con valores por defecto, así que sin alerta su comportamiento no cambia.
- **Destruir una base se registra y se procesa en el paso siguiente.** `destroy_base` llama a `record_base_destroyed` y `system_alert` lo atiende al empezar su paso. Varias bases en el mismo paso cuentan como una sola, y limpiar la escena no cuenta como base destruida.
- **Un paso largo atraviesa varios umbrales en orden.** Con un `delta_time` grande la alerta puede pasar de VERDE a AMARILLA y a ROJA en un solo paso, y suena cada cambio. Si en ese mismo paso cae una base y se llega a ROJA, gana ROJA.
- **ROJA no baja.** En ROJA las bases destruidas ya no ponen VERDE (`LC-ALE-04.3`).
- **La velocidad se multiplica una sola vez por enemigo.** `CAlertBoost` evita duplicarla en cada paso y alcanza también a los enemigos que nacen después (spawner, núcleos o depuración).
- **El ritmo sigue con sus límites.** En ROJA el spawner avanza al doble, pero sigue respetando `max_alive` y un enemigo por paso. Los E de los núcleos no cuentan contra `max_alive` (#27), así que en las rondas `cycling` puede haber más enemigos que ese tope.
- **Los errores se detectan al cargar el nivel**, con el archivo y el campo: un campo que falte, un tiempo que no sea mayor que 0, un multiplicador menor que 1, un sonido que no exista o una clave del bloque `alert` que no se puede cambiar por nivel.

### Prueba de dificultad en ROJA (`LC-ALE-04.5`)

El PR #106 trae una partida simulada con los valores generales (jugador quieto e invencible, 150 s): en las rondas 1, 4 y 10 la alerta pasa a AMARILLA a los 5 s y a ROJA a los 120 s. En ROJA hubo en promedio 3,7, 7,2 y 12,8 enemigos vivos (máximo 4, 11 y 20).

**Pendiente:** una partida en ROJA jugada por una persona, que `LC-ALE-04.5` pide de forma expresa. Hay que anotar aquí la ronda, cuánto se aguantó y si se puede sobrevivir, y bajar `red_speed_multiplier` o `red_rate_multiplier` si resulta imposible. Para llegar rápido a ROJA sirven la trampa de invencibilidad (I) y un `"alert": { "red_after": 20 }` temporal en el nivel.

Pruebas en `tests/test_alert.py` (44).

## Configuración: `assets/cfg/enemies.json`

Una entrada por tipo (`I`, `P`, `E`):

| Clave | Contenido |
| --- | --- |
| `size`, `color` | Tamaño y color del cuadrado provisional |
| `points` | Puntos al destruirlo |
| `initial_state` | Estado inicial (`CHASE` o `AIM`) |
| `steering` | Valores base de `CSteering` |
| `states` | Por estado: pesos que sobrescribe, `duration` (s), `next` (estado siguiente) y `despawn_distance` (px) |

Valores actuales:

| Tipo | Velocidad | Comportamiento |
| --- | --- | --- |
| I | 65 px/s | Persigue 6 s y luego huye; se va a los 5 s o al alejarse 100 px |
| P | 65 px/s | Persigue 2 s y luego vaga |
| E | 80 px/s | Apunta una vez y va recto; se va a los 6 s o al alejarse 100 px |

Todos van apenas más rápido que el jugador (60 px/s), como pide `LC-ENE-02.2`. Hasta el 18 de noviembre iban a 70, 70 y 100; se bajaron para que el juego fuera más fácil de seguir.

## Pruebas

- `tests/test_steering.py`: funciones puras, límites de `max_speed` y `max_force`, giro progresivo, wraparound, wander con semilla y giro con rapidez constante.
- `tests/test_enemy_spawner.py`: elección de tipo por peso, posición fuera de la vista (también cerca de los bordes del mundo), retraso inicial, intervalo, tope de vivos, `active`, `rate_multiplier`, `wander_scale`, errores de configuración y que el nivel de prueba haga aparecer enemigos.
- `tests/test_base.py`: creación desde el JSON del nivel, seis torretas y núcleo, rotación de la base vertical, que no se mueven y errores de configuración.
- `tests/test_base_core.py`: modo ausente y `static`, ciclo y límites entre estados, pasos que atraviesan varias transiciones, un E por apertura (centro y tipo), `AIM` → `STRAIGHT` con dirección cero y wraparound, sin spawner, inactivo y con el cupo lleno, aspecto y centro en las dos orientaciones, núcleo sin base válida, errores de configuración, integración en `PlayScene` y el modo de las 10 rondas.
- `tests/test_turret.py`: apertura y cierre por distancia (también cruzando el borde), intervalos distintos, balas hacia el jugador y enemigos que mueren con ellas.
- `tests/test_alert.py`: transiciones de la alerta, pasos que atraviesan varios umbrales, bases destruidas en cada estado, efectos sobre el spawner, los núcleos y las velocidades, el HUD, la escena y los errores de configuración.
- `tests/test_enemy_state.py`: transiciones de cada tipo, pesos al cambiar de estado, borrado por distancia y por tiempo (también cruzando el borde), huida, `wander_scale` sin modificar la configuración cargada, y que las velocidades superen la del jugador.

```
python -m unittest discover -s tests
```

## Preguntas abiertas

Las decisiones provisionales que hay que validar con el equipo (velocidad del jugador, tamaño del mundo, dificultad, spawner, orden de sistemas, etc.) están en `docs/preguntas-equipo-enemigos.md`.
