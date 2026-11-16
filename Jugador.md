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
- **Valores provisionales:** `fire_cooldown` (0.25 s) y la velocidad de la bala (150 px/s). La bala es un cuadrado hasta que estén los sprites.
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

```json
"hitbox": { "size": { "w": 12, "h": 12 }, "offset": { "x": 0, "y": 0 } }

##
## Por qué se diseñó así

- **La hitbox es un componente aparte.** Así el tamaño de colisión no depende del dibujo: se puede achicar para que un roce en el borde del sprite no cuente como choque, y cambiar sin tocar el sprite.
- **Las capas son un enum y los pares se pasan como parámetro.** Cada sistema pide solo los cruces que le importan, por ejemplo `PLAYER_BULLET` con `ENEMY`. No hay una tabla central de reglas ni código para cada pareja posible.
- **`system_collision` solo detecta.** Así el mismo sistema sirve para las muertes, las explosiones, los rebotes y el puntaje, que corresponden a otros issues.
- **La capa decide con quién choca algo.** Las piezas de la base se dividen en cuerpo, torreta y núcleo porque cada una reacciona distinto: el cuerpo rebota enemigos, las torretas y el núcleo reciben daño.
- **Con wraparound en el cálculo.** Se reutiliza `wrapped_delta`, el mismo cálculo del steering y de las torretas, para que el mundo toroidal no rompa los choques en los bordes.
- **La tecla `H` dibuja las hitbox** para poder revisar que coincidan con lo que se espera.
- **Valores provisionales.** Los tamaños de hitbox cambiarán cuando estén los sprites.
- **Pendiente.** La capa `OBSTACLE` ya existe, pero aún no hay prefab de obstáculos.

