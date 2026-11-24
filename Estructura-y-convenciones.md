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
- `system_rendering(world, screen)`: dibuja las entidades con `CTransform` y `CSurface` en tres capas: fondo (`CTagBackground`), mundo y encima la interfaz (`CTagUI`). Con cámara, el mundo se dibuja relativo a ella y recortado a su `viewport` (ver [[Mundo y niveles|Mundo-y-niveles]]). Lo que tiene `CTagHidden` no se dibuja.

## Game loop y escenas

`GameEngine` (`src/engine/game_engine.py`) corre en cada frame `_calculate_time → _process_events → _update → _draw → _handle_switch_scene`.

- **Framerate fijo y delta variable**: cada frame espera a completar `1 / framerate` y llama una vez a `simulate(delta_time)` con el tiempo real del frame. En escritorio se usa `clock.tick_busy_loop`, más exacto; en web, `clock.tick`, porque la espera activa congela la pestaña.
- **Tope del delta**: el delta se acota a `max_delta_time` (1/30 s, en `ConstantsService`). Si la ventana se arrastra o la pestaña se suspende, el siguiente frame no salta de golpe y las balas no atraviesan a los enemigos. Por debajo de 30 FPS, el juego va en cámara lenta en vez de saltar.
- **Escenas**: se guardan en un dict `{nombre: Scene}` dentro de `GameEngine`. `switch_scene(nombre)` solo anota el cambio; se aplica al final del frame, para no destruir el mundo de una escena a mitad de un update.
- **Web**: `main.py` y `GameEngine.run` son `async` y hacen `await asyncio.sleep(0)` en cada frame; sin eso pygbag congela la pestaña.

Cada escena hereda de `Scene` (`src/engine/scenes/scene.py`), tiene su propio `esper.World` en `self.ecs_world` y sobrescribe los métodos que necesite:

| Método | Cuándo se llama |
| --- | --- |
| `do_create()` | Al entrar a la escena: crear entidades |
| `do_update(delta_time)` | En cada frame: llamar a los sistemas |
| `do_draw(screen)` | En cada frame. Por defecto llama a `system_text` y `system_rendering`; si se sobrescribe, llamar a `super().do_draw(screen)` |
| `do_action(action)` | Cuando se presiona o suelta la tecla de un comando |
| `do_process_events(event)` | Con cada evento de pygame que no sea de teclado |
| `do_clean()` | Al salir de la escena, antes de vaciar su mundo |

Como no usamos `world.process()`, la escena llama a `_clear_dead_entities()` después de cada update. Cualquier sistema puede borrar entidades con `world.delete_entity(e)`.

### Escenas registradas

| Nombre | Clase | Qué es |
| --- | --- | --- |
| `title` | `TitleScene` | Escena inicial: menú para jugar, elegir la ronda, instrucciones y créditos |
| `instructions` | `TextScene` con `instructions.json` | Controles y objetivo; vuelve al título |
| `credits` | `TextScene` con `credits.json` | Integrantes del equipo; vuelve al título |
| `play` | `PlayScene` | El juego; usa la ronda de `game_state_service.level_index` |
| `defeat` | `DefeatScene` con `defeat.json` | "FIN DEL JUEGO" con "CONTINUAR?" y cuenta regresiva de 5 s: SI sigue en el mismo nivel, NO o el tiempo vuelven al título (`LC-ESC-06`) |
| `victory` | `VictoryScene` con `victory.json` | "MISION CUMPLIDA" tras la última ronda con puntaje, vidas usadas y continuaciones; Z o Esc vuelven al título (`LC-ESC-05`) |

## Menús

Las escenas fuera del juego heredan de `MenuScene` (`src/scenes/menu_scene.py`). Esta crea las estrellas, que en los menús caen de arriba hacia abajo (`system_starfield_fall`, `LC-EST-04`), y los textos `title`, `subtitle` y `hint` de su JSON. Cada escena agrega lo suyo en `do_create_menu`.

- **Menú de opciones**: `create_menu(world, menu_info, values)` crea una entidad `CMenu` (opción elegida y colores) y un texto con `CMenuItem` por opción. `system_menu_highlight` pinta la elegida con `selected_color`.
- **Acciones**: cada opción del JSON trae `action` (por ejemplo `PLAY` o `CREDITS`). La escena lee `selected_action(world)` y decide qué hacer. Así el texto se cambia en el JSON sin tocar el código.
- **Valores en el texto**: una opción puede tener campos como `"< RONDA {level} >"`. `update_menu_values(world, {"level": 2})` los vuelve a llenar.
- **Comandos**: `MENU_UP`/`MENU_DOWN` mueven la selección (da la vuelta), `MENU_LEFT`/`MENU_RIGHT` cambian un valor, `MENU_ACCEPT` (Z, Enter, Espacio) acepta y `MENU_BACK` (Esc, X) vuelve.
- **Pantallas de texto**: `TextScene` muestra las líneas de `lines` en su JSON. Para otra pantalla igual basta con un JSON nuevo y registrar `TextScene(self, ruta)` en `GameEngine`.
- **Tildes**: la fuente pixel no tiene mayúsculas con tilde, así que los textos de interfaz van sin ellas.

El mismo `CMenu` se usa en el título, en el menú de la pausa y en la derrota (SI / NO).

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

## Textos de interfaz

Los textos (puntaje, vidas, mensajes, menús) se crean con `create_text` (`src/create/prefab_text.py`) y quedan como entidades con `CText`, `CSurface`, `CTransform` y `CTagUI`.

- **Cambiar un texto**: basta con modificar `c_text.text` o `c_text.color`. `system_text` lo vuelve a dibujar solo cuando cambió, para no renderizar la fuente en cada frame.
- **Alineación**: `anchor` es el punto de la pantalla donde se alinea el texto, según `TextAlignment.LEFT`, `CENTER` o `RIGHT`. Con `RIGHT`, el borde derecho queda fijo, así un puntaje no se corre al ganar dígitos.
- **Interfaz contra mundo**: `CTagUI` marca lo que está en coordenadas de pantalla. Se dibuja encima del mundo y la cámara no lo mueve.
- **Fuente**: Press Start 2P, sin antialiasing para que se vea nítida. La fuente, el tamaño y el color por defecto están en `interface.json`.

```python
interface = ServiceLocator.configs_service.get("assets/cfg/interface.json")
font = ServiceLocator.fonts_service.get(interface["font"], interface["font_size"])
score = create_text(self.ecs_world, "0", font, pygame.Color(255, 255, 255),
                    pygame.Vector2(252, 4), TextAlignment.RIGHT)
self.ecs_world.component_for_entity(score, CText).text = "1500"
```

## Puntaje

El puntaje y el HI-SCORE viven en `ServiceLocator.game_state_service` (`src/engine/services/game_state_service.py`), no en una entidad: cada escena vacía su mundo ECS al salir, y el puntaje debe sobrevivir al cambio de nivel y de escena. `GameEngine` lo carga al iniciar con los valores de `score.json`. `new_game()` reinicia el puntaje y conserva el HI-SCORE.

- **Sumar puntos**: `ServiceLocator.game_state_service.add_score(points)` es la única API. Se puede llamar desde cualquier sistema, sin recibir nada por parámetro. Si el puntaje supera el HI-SCORE, este se actualiza al mismo tiempo.
- **Valor de cada entidad**: va en el JSON de esa entidad, como `points` en `enemies.json`, y no en una tabla central. Así cada área ajusta sus valores sin tocar archivos ajenos.
- **HUD**: `PlayScene` crea los textos 1UP y HI-SCORE con `create_score_hud`, y `system_score_hud` les copia los valores del servicio. Nadie más necesita tocar el HUD.

```python
# En el sistema que detecta que el jugador destruyó algo:
ServiceLocator.game_state_service.add_score(c_enemy.points)
```

## Vidas

Las vidas también viven en `ServiceLocator.game_state_service`, con los valores de la sección `lives` de `score.json`.

- **Reserva**: `lives` son las vidas de reserva y arrancan en 3. Con 0, el jugador sigue jugando su última nave (`LC-VID-01`, "cero vidas se considera una vida"): son 4 naves en total.
- **Morir**: `lose_life()` descuenta una vida y devuelve `False` si no quedaba reserva, es decir, si la partida terminó.
- **Vidas extra**: `add_score` da una vida al cruzar 50.000, 100.000 y luego cada 100.000 puntos (`LC-VID-02`). Si un mismo puntaje cruza varios umbrales, da una vida por cada uno.
- **HUD**: `system_lives_hud` dibuja hasta 4 íconos y, si hay más vidas, el total en número al lado (`LC-VID-03`).

```python
# Al morir el jugador (lo hace kill_player en s_player_death.py):
if ServiceLocator.game_state_service.lose_life():
    ...  # reaparece tras el retraso
else:
    ...  # tras el retraso, PlayScene cambia a "defeat" (DefeatScene, #37)
```

## Derrota y continuar

Cuando el jugador muere sin vidas de reserva, `PlayScene` cambia a `defeat` (`DefeatScene`, `LC-ESC-06`).

- **Pantalla**: "FIN DEL JUEGO", la cuenta "CONTINUAR? 5" que baja cada segundo y el menú SI / NO, con SI elegido al entrar.
- **Continuar (SI)**: `game_state_service.continue_game()` recupera todas las vidas y deja el puntaje en 0 (`LC-ESC-06.2`). El nivel no cambia y vuelve a empezar con BLAST OFF; el HI-SCORE se conserva.
- **No continuar**: NO, Esc o X, o que la cuenta llegue a 0, llevan al título (`LC-ESC-06.1`).
- **Entrada al entrar**: durante `input_delay` (0.5 s) no se acepta nada, aunque sí se puede mover la selección y la cuenta corre igual. Z también es disparo y SI viene elegido: sin esta espera, quien seguía disparando al morir continuaba sin ver la pregunta.
- **Una sola salida**: el cambio de escena se aplica al final del frame y los eventos van antes del update, así que la escena se resuelve una vez. Un SI aceptado en el frame en que vence la cuenta no lo pisa el título, y dos aceptar en un mismo frame no cuentan dos continuaciones.
- **Cuentas para la victoria**: `continues_used` (continuaciones) y `lives_lost` (naves perdidas, también la última) suman durante toda la partida. Solo `new_game()`, que llama el título, las reinicia. La victoria (#36) las muestra (`LC-ESC-05.2`).

## Victoria

Después de la última ronda, `PlayScene.next_level()` cambia a `victory` (`VictoryScene`, `LC-ESC-05`) y deja `level_index` en 0, así la próxima partida empieza en la ronda 1.

- **Pantalla**: "MISION CUMPLIDA", el puntaje, las vidas usadas (`lives_lost`) y las continuaciones (`continues_used`) de `game_state_service` (`LC-ESC-05.2`). Las líneas salen de `victory.json` con `{score}`, `{lives_lost}` y `{continues_used}`.
- **Salida**: Z o Esc vuelven al título (`LC-ESC-05.1`).
- **Entrada al entrar**: durante `accept_delay` (1 s) se ignoran las teclas. Quien venía disparando con Z al destruir la última base no se la salta sin verla.
- **Modo trampa**: `N` en la última ronda lleva a la victoria, para revisarla sin jugar las 10 rondas.

## Felicitación por puntaje máximo (bono, LC-ESC-07)

Si durante la partida se supera el HI-SCORE, antes de la derrota o de la victoria se muestra la escena `record` (`RecordScene`, [#48](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/48)). Si no se supera, el flujo no cambia.

- **Cómo se detecta**: `GameStateService.add_score` marca `record_broken` cuando el puntaje pasa del HI-SCORE. `new_game()` lo limpia.
- **Cómo se desvía**: la derrota y la victoria de `PlayScene` ya no cambian directo de escena. Llaman a `game_state.route_end(destino, "record")`: si hay récord, guarda el destino en `after_record`, limpia la marca y devuelve `record`. Si no hay récord, devuelve el destino.
- **Pantalla**: "NUEVO RECORD" parpadeando, "FELICITACIONES, SUPERASTE EL HI-SCORE", el puntaje y el nuevo HI-SCORE (`{score}` y `{hi_score}` en `record.json`). Z o Esc continúan hacia `after_record`.
- **Entrada al entrar**: durante `accept_delay` (1.5 s) se ignoran las teclas, como en la victoria.
- **Un solo aviso**: la marca se limpia al mostrar la escena. Si se continúa tras una derrota, no se repite, y un récord nuevo exige superar el HI-SCORE ya actualizado.
- **Archivos**: `src/scenes/record_scene.py`, `assets/cfg/record.json`, `route_end` y `record_broken` en `game_state_service.py`.
- **Por qué así**: el HI-SCORE ya se actualiza en vivo (`LC-PUN-03`), por eso no se puede comparar al final, y la marca se guarda en el servicio de estado porque cada escena vacía su mundo ECS. Con `route_end` la derrota y la victoria no necesitan saber nada del récord, y la escena es un `MenuScene` configurado por JSON.

## Modo atractor (bono, LC-ESC-03)

Tras un tiempo sin actividad en el título entra una demo, luego las instrucciones, y se vuelve al título ([#53](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/53)).

- **Ciclo**: título → demo (12 s) → instrucciones (10 s) → título. El tiempo de espera del título es `attract_after` (15 s) en `title.json`, y el de instrucciones es `attract_time` en `instructions.json` (`LC-ESC-03.1` y `LC-ESC-03.2`).
- **Interrupción**: cualquier tecla, botón o cruceta del mando, o clic en la demo o en las instrucciones vuelve al título (`LC-ESC-03.3`). Ahí el contador de inactividad empieza de cero. `is_user_input` (en `menu_scene.py`) define qué eventos cuentan.
- **Demo** (`DemoScene`, `demo.json`): una nave dispara hacia arriba y enemigos I, P y E cruzan la pantalla. Cada disparo que alcanza a un enemigo lo destruye con una explosión, usando los sprites y la explosión del juego. Es una animación en ECS, no una partida grabada ni una IA que juega.
- **Componentes**: `CDemoGun` (intervalo y bala de la nave), `CTagDemoBullet` y `CTagDemoTarget`.
- **Sistemas**: `system_demo_fire` (dispara cada intervalo) y `system_demo_hits` (cruza balas y objetivos, crea la explosión y borra ambos). Además se reutilizan `system_movement`, `system_animation` y `system_lifetime`.
- **Prefabs** (`prefab_demo.py`): `create_demo_player`, `create_demo_target` y `create_demo_bullet`. Los sprites se giran hacia donde se mueven con las funciones de `prefab_player_bullet.py`.
- **Instrucciones**: `TextScene` es la misma de siempre. `game_state.attract` indica que se llegó por el atractor: solo entonces se cierra sola y se interrumpe con cualquier tecla. Abiertas desde el menú, se comportan como antes.
- **Por qué así**: una demo animada con ECS no necesita grabar ni reproducir la entrada, y todo (contenido, tiempos) se cambia desde JSON. Las escenas se reutilizan, y el estado `attract` en el servicio es lo único que las distingue.

## Inicio de nivel (BLAST OFF)

La escena de juego arranca en el estado `PlayState.STARTING` (`LC-ESC-04.2`). Durante `duration` segundos se ve "BLAST OFF!", suena su sonido y nada se mueve: no aparecen enemigos, las torretas no disparan y el jugador queda quieto. Las estrellas brillan y el HUD y el minimapa se ven desde el principio. Al terminar, el estado pasa a `PLAYING`.

- **Configuración**: `assets/cfg/blast_off.json` (duración, texto y sonido).
- **Input**: no se dispara ni se pausa. Las flechas se registran para que la nave salga en la dirección que se mantiene presionada.
- **`skip_blast_off()`**: termina el inicio de inmediato. **Las pruebas que usan `PlayScene` lo llaman después de `start()`**; también sirve para el modo trampa (#40).

## Sonidos

Los efectos van en `assets/snd/` y la música en `assets/music/`, en formato `.ogg` (el que funciona en web). Todos son originales: los genera `tools/generate_audio.py`, que sintetiza ondas de 8 bits y las convierte con ffmpeg. Para cambiar un sonido se edita ese script y se vuelve a correr.

**`sounds.json`** da un nombre a cada efecto y a cada pista. El código usa nombres, nunca rutas:

```python
ServiceLocator.sounds_service.play_effect("PLAYER_FIRE")
ServiceLocator.sounds_service.play_music("TITLE")
```

| Evento | Efecto | Dónde se llama |
| --- | --- | --- |
| Disparo del jugador | `PLAYER_FIRE` | `system_player_fire` |
| Explosión de enemigo, torreta, roca... | `EXPLOSION` | `create_explosion_for` (sistema único de explosiones, #16) |
| Explosión de la nave | `PLAYER_EXPLOSION` | `create_explosion_for` |
| Base destruida | `BASE_DESTROYED` | `destroy_base` |
| Vida extra | `EXTRA_LIFE` | `GameStateService.add_score` (una vez aunque se crucen varios umbrales) |
| Ronda superada | `LEVEL_CLEAR` | `PlayScene`, al pasar a `CLEARED` |
| Pausar y reanudar | `PAUSE` | `PlayScene.toggle_pause` |
| Menús | `MENU_MOVE`, `MENU_ACCEPT` | `move_menu_selection` (`s_menu.py`) y el `accept` de cada escena |
| Cambio de alerta | `assets/snd/alert_green.ogg`, `alert_yellow.ogg`, `alert_red.ogg` | `system_alert` (#29), con las rutas de `alerts.json` (`LC-ALE-05`). También tienen nombre en `sounds.json` (`ALERT_*`) |

**Música**: una pista a la vez, en bucle, con `pygame.mixer.music` (streaming, no ocupa memoria como un efecto).

- Cada menú trae su pista en su JSON (`"music"`) y `MenuScene` la pone al crearse. Título, instrucciones y créditos comparten `TITLE`; victoria y derrota tienen la suya.
- Cada ronda usa `level_music(ronda)`: se turnan las pistas de `level_music`, así la música cambia de una ronda a la siguiente.
- `play_music` con la pista que ya suena no la reinicia (pasar del título a instrucciones no corta la música).
- En pausa la música se detiene (`pause_music`) y sigue donde iba al reanudar.

**Sin audio**: si no hay dispositivo (navegador antes del primer clic, pruebas), nada suena y nada falla; `current_music` se sigue actualizando. Si nadie llamó a `load` (pruebas sin `GameEngine`), el servicio lee `sounds.json` la primera vez. Un nombre que no existe sí falla (`KeyError`), y `tests/test_audio.py` revisa que cada `play_effect` del código esté en `sounds.json`.

**Agregar un sonido**: generarlo en `tools/generate_audio.py`, ponerle nombre en `sounds.json` y llamar `play_effect("NOMBRE")` donde ocurre el evento.

## Pausa

La escena de juego tiene un estado `PlayState` (patrón State): `STARTING` (BLAST OFF), `PLAYING`, `PAUSED` (menú de pausa) o `PAUSED_INFO` (instrucciones o créditos dentro de la pausa). **P**, **Escape** o **Start** (acción `PAUSE`) pausan y reanudan (`LC-ESC-04.3`).

- **Qué se congela**: en pausa, `PlayScene.do_update` solo llama a `system_star_blink`. Nada se mueve, las torretas no disparan y el spawner no crea enemigos. Las estrellas brillan quietas.
- **Qué se esconde**: `system_pause_visibility` agrega `CTagHidden` a todo lo del mundo (jugador, enemigos, bases, balas), y `system_rendering` no dibuja lo que tiene ese tag. El fondo (`CTagBackground`) y la interfaz (`CTagUI`) se quedan, salvo la interfaz con `CTagHideOnPause`, como el minimapa.
- **Por qué con un tag**: las entidades no se borran, así que al reanudar todo sigue exactamente donde estaba, sin guardar ni reconstruir nada.
- **Menú de pausa** (`LC-ESC-04.3.5`): "JUEGO PAUSADO" y las opciones CONTINUAR, INSTRUCCIONES, CREDITOS y SALIR AL TITULO, definidas en `assets/cfg/pause.json`. Usa el mismo `CMenu` que el título (ver *Menús*). Instrucciones y créditos se muestran dentro de la partida con las líneas de `instructions.json` y `credits.json`, sin perderla; aceptar, volver o pausa regresan al menú.
- **`CTagPauseOverlay`**: marca los textos de la pausa. Al cambiar de pantalla o al reanudar se borra todo lo que lo tiene.
- **Input en pausa**: cuentan los comandos del menú, `PAUSE` y las flechas. Las flechas se registran para que, al reanudar, la nave salga en la dirección que se mantiene presionada; el disparo y la depuración se ignoran.
- **Una tecla, una cosa**: Escape es `PAUSE` y `MENU_BACK`, y Z es `PLAYER_FIRE` y `MENU_ACCEPT`. Cuando una tecla cambia la pausa, los demás comandos de esa tecla en el mismo evento se ignoran (`_consumed_key`), así un toque no reanuda y dispara a la vez.

Si algo debe seguir funcionando en pausa, se llama en la rama de pausa al inicio de `PlayScene.do_update`. Si un elemento de interfaz debe desaparecer en pausa, se le agrega `CTagHideOnPause`.

## Modo trampa

Atajos para ver rápido todo el juego (`LC-EG-04`). La tabla de teclas está en el README.

- **`CheatsService`** (`ServiceLocator.cheats_service`): guarda qué trampas están activas. Vive en el Service Locator para que una trampa siga activa al cambiar de nivel, reaparecer o continuar. `enabled` sale de `cheats.json`; si es `false`, ninguna trampa funciona.
- **Comandos**: cada trampa es un comando `CHEAT_*` de `input.json`. `ConstantsService.cheat_commands` dice qué trampa corresponde a cada comando.
- **Acciones**: `PlayScene._cheat_actions` relaciona cada trampa con el método que la aplica. Solo funcionan durante la partida (no en pausa ni en el BLAST OFF).
- **Aviso**: `_show_cheat_message` muestra unos segundos el texto de la trampa, sacado de `cheats.json`. Se ve un solo aviso a la vez: el nuevo borra el anterior (`_cheat_message`), para que dos trampas seguidas no dejen textos encimados.
- **Siguiente ronda (N)**: el cambio de escena borra el mundo, así que el aviso "RONDA n" se guarda en `_pending_cheat_message` y lo muestra `do_create` en la ronda nueva. Con el jugador muerto (`CPlayerDead`) la trampa no hace nada: sin vidas de reserva, saltar de ronda evitaría la derrota.
- **Invencible (I)**: `is_vulnerable` devuelve `False`, así que la nave atraviesa enemigos, balas y obstáculos sin destruirlos.

Para agregar una trampa de otra área:

1. Un comando en `input.json`, por ejemplo `"CHEAT_ALERT": ["u"]`.
2. Una línea en `ConstantsService.cheat_commands`: `"CHEAT_ALERT": "ALERT"`.
3. Un método en `PlayScene._cheat_actions`: `"ALERT": self._cheat_alert`.
4. Si muestra aviso, su texto en `messages` de `cheats.json`.
5. Su tecla en la tabla del README.

Si la trampa debe seguir activa entre niveles, usar `cheats_service.toggle(nombre)` y consultarla con `is_active(nombre)`.

## Service Locator

`ServiceLocator` (`src/engine/service_locator.py`) da acceso a los recursos desde cualquier sistema o escena, sin pasarlos por parámetro. Cada recurso se carga del disco una sola vez y queda en caché, para no repetir esa carga durante el juego.

| Servicio | Uso |
| --- | --- |
| `ServiceLocator.images_service` | `get(path)`. Requiere que la ventana ya exista |
| `ServiceLocator.sounds_service` | `play_effect(nombre)`, `play_music(nombre)`, `pause_music`, `resume_music`, `level_music(ronda)`; también `play(path)`. En web los sonidos deben ser `.ogg` |
| `ServiceLocator.fonts_service` | `get(path, size)`. La caché es por ruta y tamaño |
| `ServiceLocator.configs_service` | `get(path)`. Devuelve el contenido del JSON |
| `ServiceLocator.texts_service` | `get(font, text, color)`. Textos ya renderizados que se repiten, como las etiquetas de depuración. Los textos de interfaz que cambian usan `CText` |
| `ServiceLocator.constants_service` | Rutas de los JSON (`window_config`, `score_config`, ...) y constantes que el código necesita, como `max_delta_time` |
| `ServiceLocator.cheats_service` | Modo trampa: `enabled`, `toggle(nombre)` e `is_active(nombre)` |
| `ServiceLocator.game_state_service` | Datos de la partida entre escenas: `score`, `hi_score`, `lives`, `level_index`, `continues_used`, `lives_lost`, `add_score(points)`, `lose_life()`, `new_game()` y `continue_game()` |

Las rutas de los JSON se piden siempre a `constants_service`, por ejemplo `ServiceLocator.configs_service.get(ServiceLocator.constants_service.player_config)`, y no se escriben sueltas en cada archivo.

## Configuración

Los valores del juego viven en `assets/cfg/`, para ajustarlos sin tocar el código. Cada archivo se lee con `ServiceLocator.configs_service`, que lo abre en UTF-8 para conservar las tildes en Windows y lo guarda en caché para no repetir la lectura.

Todos los que piden un archivo reciben el mismo `dict`, así que la configuración se lee y no se modifica. Si una entidad necesita cambiar un valor durante el juego, lo copia a su componente.

| Archivo | Contenido |
| --- | --- |
| `window.json` | `title`, `size` (`w`, `h`), `bg_color` (`r`, `g`, `b`) y `framerate`. La resolución es 256x208 |
| `input.json` | Cada acción con su lista de nombres de tecla de pygame |
| `interface.json` | Fuente, tamaño y color por defecto de los textos de interfaz |
| `score.json` | HI-SCORE inicial, vidas iniciales, umbrales de vida extra y diseño del HUD de puntaje y vidas |
| `gamepad.json` | Botones, ejes y cruceta del mando para cada acción, y zona muerta |
| `player.json` | Sprite, tamaño, hitbox, movimiento, arma, disparo especial y reaparición del jugador |
| `enemies.json` | Tamaño, color, hitbox, puntos, steering y estados de cada enemigo |
| `base.json` | Cuerpo, núcleo, torretas y balas de las bases (ver [[Enemigos e IA\|Enemigos-e-IA]]) |
| `spawner.json` | Margen fuera de la vista al que aparecen los enemigos |
| `levels.json` y `levels/*.json` | Lista de niveles y cada nivel (ver [[Mundo y niveles\|Mundo-y-niveles]]) |
| `world.json` | Tamaño del mundo y `viewport` de la cámara |
| `stars.json` | Fondo de estrellas: cantidad, capas, colores y parpadeo |
| `obstacles.json` | Rocas, rocas indestructibles y minas |
| `minimap.json` | Posición, colores y parpadeo del minimapa |
| `explosions.json` | Cuadros de la explosión y ráfaga del jugador |
| `debug.json` | Modo de depuración: si está activo, fuente y texto de ayuda |
| `pause.json` | Texto "JUEGO PAUSADO" de la pausa: posición, alineación y color |
| `blast_off.json` | Inicio de nivel: duración, texto "BLAST OFF!" y ruta del sonido |
| `cheats.json` | Modo trampa: `enabled`, puntos de la trampa de puntaje y texto, posición y duración de los avisos |
| `title.json` | Textos y menú de la escena de título: opciones con su `action`, colores y posición |
| `instructions.json`, `credits.json` | Título, líneas de texto y ayuda de cada pantalla de texto |
| `defeat.json` | Derrota: `continue_time` (5 s), `input_delay` (0.5 s sin aceptar al entrar), título, texto de la cuenta (`{seconds}`), opciones SI/NO con su `action` y ayuda |
| `victory.json` | Victoria: `accept_delay` (1 s sin aceptar al entrar), título, subtítulo, líneas de datos (`{score}`, `{lives_lost}`, `{continues_used}`) y ayuda |
| `sounds.json` | Efectos y pistas por nombre, `level_music` (pistas que se turnan por ronda), volúmenes y mixer (`buffer` de 512 para que el disparo no suene atrasado, 16 canales). Los menús indican su pista con `"music"` en su propio JSON |

## Reglas

- Los componentes solo guardan datos; la lógica va en los sistemas.
- Los sistemas son funciones que reciben el mundo.
- Ningún valor del juego va fijo en el código: se lee de `assets/cfg/`.
- Antes de cada PR: `python -m unittest discover -s tests`.
