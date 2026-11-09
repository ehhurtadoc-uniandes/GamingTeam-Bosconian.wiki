## Carpetas

| Ruta | Contenido |
| --- | --- |
| `esper/` | esper 2.5 incluido en el repo, para que funcione la build web con pygbag |
| `assets/cfg/` | Configuración en JSON |
| `src/engine/` | Game loop, escenas y servicios |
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
| `window.json` | `title`, `size` (`w`, `h`), `bg_color` (`r`, `g`, `b`) y `framerate`. La resolución es 256x208 |
| `enemies.json` | Tamaño, color y parámetros de steering de cada enemigo |

## Reglas

- Los componentes solo guardan datos; la lógica va en los sistemas.
- Los sistemas son funciones que reciben el mundo.
- Ningún valor del juego va fijo en el código: se lee de `assets/cfg/`.
- Antes de cada PR: `python -m unittest discover -s tests`.
