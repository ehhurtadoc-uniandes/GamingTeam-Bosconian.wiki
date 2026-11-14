# Enemigos e IA

Cómo se mueven y deciden los enemigos I, P y E. Cubre el prototipo de steering ([#11](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/11), `LC-ENE-02`, `OBJB-03`) y los tipos de enemigo con patrón State ([#18](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/18), `LC-TEN-01` a `LC-TEN-03`, `OBJ-08`).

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
- **Tasa de giro.** Con rapidez constante, un simple reescalado de la velocidad perdía la parte de la fuerza paralela a ella y el enemigo giraba a ~1 rad/s sin importar `max_force`. Por eso se gira explícitamente a `max_force / max_speed` rad/s. El radio de giro es `max_speed² / max_force`: con 70 px/s y `max_force` 120 son unos 41 px; con 200 serían unos 25 px.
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

El spawner ya tiene lo que necesitan las alertas: en VERDE se pone `active = False`; en AMARILLA, `active = True` con `rate_multiplier = 1`; en ROJA, `rate_multiplier = 2`.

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
| I | 70 px/s | Persigue 6 s y luego huye; se va a los 5 s o al alejarse 100 px |
| P | 70 px/s | Persigue 2 s y luego vaga |
| E | 100 px/s | Apunta una vez y va recto; se va a los 6 s o al alejarse 100 px |

## Pruebas

- `tests/test_steering.py`: funciones puras, límites de `max_speed` y `max_force`, giro progresivo, wraparound, wander con semilla y giro con rapidez constante.
- `tests/test_enemy_spawner.py`: elección de tipo por peso, posición fuera de la vista (también cerca de los bordes del mundo), retraso inicial, intervalo, tope de vivos, `active`, `rate_multiplier`, `wander_scale`, errores de configuración y que el nivel de prueba haga aparecer enemigos.
- `tests/test_enemy_state.py`: transiciones de cada tipo, pesos al cambiar de estado, borrado por distancia y por tiempo (también cruzando el borde), huida, `wander_scale` sin modificar la configuración cargada, y que las velocidades superen la del jugador.

```
python -m unittest discover -s tests
```

## Preguntas abiertas

Las decisiones provisionales que hay que validar con el equipo (velocidad del jugador, tamaño del mundo, dificultad, spawner, orden de sistemas, etc.) están en `docs/preguntas-equipo-enemigos.md`.
