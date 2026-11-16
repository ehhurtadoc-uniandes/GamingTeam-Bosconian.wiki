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
