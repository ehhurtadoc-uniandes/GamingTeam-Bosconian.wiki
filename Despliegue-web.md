# Despliegue web en itch.io

Cómo llega el juego a itch.io. Cubre el issue [#8](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/8) (`RF-16`, `OBJ-10`), hecho con los PRs [#62](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/62) y [#68](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/68).

## Qué pasa en cada push a `main`

El workflow `.github/workflows/itch.yml` ("Publicar en itch.io") corre solo en cada push a `main`, y a mano desde la pestaña *Actions* (`workflow_dispatch`).

1. Copia a `dist/bosconian/` solo lo que el juego necesita. Deja fuera `tests/`, `.github/`, `README.md` y cachés, para que el paquete web no cargue con ellos.
2. Construye la versión web con `pygbag 0.9.2` (`python -m pygbag --build dist/bosconian`).
3. Descarga `butler`, la herramienta de itch.io, y sube `build/web` al canal `html5` del proyecto. La versión publicada lleva los siete primeros caracteres del commit.

Si dos pushes llegan seguidos, el más nuevo cancela al anterior (`concurrency`), así nunca queda publicada una versión vieja.

## Configuración del repositorio

En *Settings → Secrets and variables → Actions*:

| Nombre | Tipo | Qué es |
| --- | --- | --- |
| `BUTLER_API_KEY` | Secreto | API key de itch.io (*Settings → API keys* en itch.io) |
| `ITCH_TARGET` | Variable | `usuario/proyecto` en itch.io. Hoy es `ehhurtadoc-uniandes/bosconian` |

Si falta alguno de los dos, el workflow falla en el paso "Validar configuración" y dice cuál.

La primera vez hubo que marcar en itch.io el archivo del canal `html5` como *This file will be played in the browser*. Ya está hecho.

## Qué exige la versión web al código

- **`main.py` y `GameEngine.run` son `async`** y hacen `await asyncio.sleep(0)` en cada frame. Sin eso el navegador se congela.
- **`import pygame` está en `main.py`**, porque pygbag decide qué empaquetar leyendo los imports de ese archivo.
- **esper va dentro del repo** (carpeta `esper/`): pygbag no lo instala desde PyPI.
- **Los sonidos deben ser `.ogg`**; el navegador no reproduce `.wav` ni `.mp3` con pygame.
- **Los JSON se abren en UTF-8** y con rutas relativas a la raíz, que es como quedan dentro del paquete.

## Cómo probar la versión web en local

```bash
pip install pygbag==0.9.2
python -m pygbag .
```

Abre `http://localhost:8000`. Sirve para revisar un cambio antes de fusionarlo, porque lo que entra a `main` se publica de inmediato.

## Por qué así

- **Publicar desde la primera semana.** `RF-16` pide distribuir por itch.io. Publicar cada cambio deja ver temprano lo que funciona en escritorio y falla en el navegador, como pasó con el arranque que arregló el PR #68.
- **Sin pasos manuales.** Nadie tiene que acordarse de construir ni de subir; la versión de itch.io es siempre la de `main`.
- **La clave no está en el repo.** Vive en un secreto de GitHub; el workflow solo la lee.

## Pendiente

- El `README.md` todavía dice "Enlace: *pendiente*" para itch.io.
- La publicación final con página, capturas y descripción es el issue [#43](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/43).
