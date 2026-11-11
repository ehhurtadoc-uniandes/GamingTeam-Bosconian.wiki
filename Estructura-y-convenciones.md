## Carpetas

| Ruta | Contenido |
| --- | --- |
| `esper/` | esper 2.5 incluido en el repo, para que funcione la build web con pygbag |
| `assets/cfg/` | Configuración en JSON |
| `main.py` | Punto de entrada, en escritorio y en web |
| `src/engine/` | `GameEngine` (game loop), `ServiceLocator` y servicios |
| `src/engine/scenes/` | `Scene`, la escena base |
| `src/scenes/` | Escenas concretas del juego (`PlayScene`, ...) |
| `src/ecs/components/` | `c_nombre.py` con `class CNombre`, solo datos |
| `src/ecs/components/tags/` | `c_tag_x.py` con `class CTagX` |
| `src/ecs/systems/` | `s_x.py` con `def system_x(world, delta_time, ...)` |
| `src/create/` | `prefab_x.py` con `def create_x(world, info, ...)` |
| `tests/` | Pruebas con unittest |

## Componentes y sistemas compartidos

- `CTransform(pos)`: posición de la entidad en el mundo.
- `CVelocity(vel)`: velocidad en px/s, separada de la posición para que otros sistemas (como el steering) la modifiquen sin mover la entidad.
- `CSurface(size, color)`: superficie para dibujar la entidad; `.surf` es la imagen y `.area` su rectángulo.
- `system_movement(world, delta_time)`: único sistema que aplica la velocidad a la posición.
- `system_rendering(world, screen)`: dibuja las entidades con `CTransform` y `CSurface`. La cámara (#6) le agrega el offset.

## Game loop y escenas

`GameEngine` (`src/engine/game_engine.py`) corre en cada frame `_calculate_time → _process_events → _update → _draw → _handle_switch_scene`.

- **Delta fijo**: la simulación avanza siempre en pasos de `1 / framerate`, así el juego se comporta igual en cualquier máquina. El tiempo real se acumula y se corren tantos pasos como quepan. Si un frame tarda más de `max_frame_time`, se recorta para que el juego no corra cientos de pasos seguidos tras una pausa.
- **Escenas**: se guardan en un dict `{nombre: Scene}` dentro de `GameEngine`. `switch_scene(nombre)` solo anota el cambio; se aplica al final del frame, para no destruir el mundo de una escena a mitad de un update.
- **Web**: `main.py` y `GameEngine.run` son `async` y hacen `await asyncio.sleep(0)` en cada frame; sin eso pygbag congela la pestaña.

Cada escena hereda de `Scene` (`src/engine/scenes/scene.py`), tiene su propio `esper.World` en `self.ecs_world` y sobrescribe los métodos que necesite:

| Método | Cuándo se llama |
| --- | --- |
| `do_create()` | Al entrar a la escena: crear entidades |
| `do_update(delta_time)` | En cada paso fijo: llamar a los sistemas |
| `do_draw(screen)` | En cada frame. Por defecto llama a `system_rendering` |
| `do_action(action)` | Cuando se presiona o suelta la tecla de un comando |
| `do_process_events(event)` | Con cada evento de pygame que no sea de teclado |
| `do_clean()` | Al salir de la escena, antes de vaciar su mundo |

Como no usamos `world.process()`, la escena llama a `_clear_dead_entities()` después de cada update. Cualquier sistema puede borrar entidades con `world.delete_entity(e)`.

## Input (patrón Command)

`system_input` (`src/ecs/systems/s_input.py`) es el único sistema que conoce las teclas. Cada escena crea al iniciar un `CInputCommand(name, key)` por cada tecla de `input.json`; cuando la tecla se presiona o se suelta, la escena recibe `do_action(action)` con `action.phase` en `START` o `END`. Así cada área atiende acciones por nombre sin saber qué tecla las produce, y cambiar una tecla solo requiere editar el JSON.

```python
def do_action(self, action: CInputCommand) -> None:
    if action.name == "PLAYER_FIRE" and action.phase == CommandPhase.START:
        ...  # disparar
```

| Acción | Teclas |
| --- | --- |
| `PLAYER_UP`, `PLAYER_DOWN`, `PLAYER_LEFT`, `PLAYER_RIGHT` | Flechas |
| `PLAYER_FIRE` | `Z` |
| `PLAYER_SPECIAL` | `X` |
| `PAUSE` | `P`, `Esc` |

## Service Locator

`ServiceLocator` (`src/engine/service_locator.py`) da acceso a los recursos desde cualquier sistema o escena, sin pasarlos por parámetro. Cada recurso se carga del disco una sola vez y queda en caché, para no repetir esa carga durante el juego.

| Servicio | Uso |
| --- | --- |
| `ServiceLocator.images_service` | `get(path)`. Requiere que la ventana ya exista |
| `ServiceLocator.sounds_service` | `get(path)` y `play(path)`. En web los sonidos deben ser `.ogg` |
| `ServiceLocator.fonts_service` | `get(path, size)`. La caché es por ruta y tamaño |
| `ServiceLocator.configs_service` | `get(path)`. Devuelve el contenido del JSON |

## Configuración

Los valores del juego viven en `assets/cfg/`, para ajustarlos sin tocar el código. Cada archivo se lee con `ServiceLocator.configs_service`, que lo abre en UTF-8 para conservar las tildes en Windows y lo guarda en caché para no repetir la lectura.

Todos los que piden un archivo reciben el mismo `dict`, así que la configuración se lee y no se modifica. Si una entidad necesita cambiar un valor durante el juego, lo copia a su componente.

| Archivo | Contenido |
| --- | --- |
| `window.json` | `title`, `size` (`w`, `h`), `bg_color` (`r`, `g`, `b`), `framerate` y `max_frame_time`. La resolución es 256x208 |
| `input.json` | Cada acción con su lista de nombres de tecla de pygame |
| `player.json` | Tamaño, color y movimiento del jugador |
| `enemies.json` | Tamaño, color y parámetros de steering de cada enemigo |

## Reglas

- Los componentes solo guardan datos; la lógica va en los sistemas.
- Los sistemas son funciones que reciben el mundo.
- Ningún valor del juego va fijo en el código: se lee de `assets/cfg/`.
- Antes de cada PR: `python -m unittest discover -s tests`.
