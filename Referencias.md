Proyectos en GitHub similares al nuestro, útiles como referencia de arquitectura, despliegue o lógica del juego.

> ⚠️ **Antes de reutilizar código:** revisen la licencia de cada repositorio. Si no tiene licencia, no se puede reutilizar legalmente. El enunciado permite reutilizar código propio de las tareas previas (`RN-01`), no código de otros grupos. Úsenlos para inspirarse, no para copiar.

## Proyectos del curso MISW4407 (Pygame + Esper)

Mismo stack y estructura que espera el curso. Son la mejor referencia de arquitectura ECS.

| Repositorio | Notas |
| --- | --- |
| [s-cortes/misw4407-galaxian](https://github.com/s-cortes/misw4407-galaxian) | Proyecto final 2024 (Galaxian). Estructura: `main.py`, `esper/`, `assets/`, `src/{create, ecs, engine}`, Pipfile y pylint. Tiene `LICENSE`. |
| [SnowArtz/Galaxia-MISW4407](https://github.com/SnowArtz/Galaxia-MISW4407) | Proyecto final 2024 (Galaxian). Estructura similar, con una carpeta `src/game` aparte. |
| [MateoBohorquezUniandes/MISW4407-2024-12-Galaxianos](https://github.com/MateoBohorquezUniandes/MISW4407-2024-12-Galaxianos) | Proyecto 2024 (Galaxian). Solo tiene README. |
| [daniel-corzo/intro-desarrollo-videojuegos](https://github.com/daniel-corzo/intro-desarrollo-videojuegos) | Trabajo individual del curso (2026). |
| [shiomar1108/MISW4407-Introduccion-al-Desarrollo-de-Videjuegos-Individual](https://github.com/shiomar1108/MISW4407-Introduccion-al-Desarrollo-de-Videjuegos-Individual) | Trabajo individual del curso (2024). |

Los dos proyectos de Galaxian incluyen Esper dentro del repositorio (`esper/`) en lugar de instalarlo con pip, lo que facilita la build web con pygbag.

## Pygame + Esper (fuera del curso)

| Repositorio | Notas |
| --- | --- |
| [lsspkk/greenwelt](https://github.com/lsspkk/greenwelt) | Juego pequeño con Pygame + Esper + pygbag. Tiene versión web, `build.py` y pruebas. Referencia útil para el despliegue web (`RF-16`). |

## Bosconian en otros lenguajes

Útiles para entender la lógica del juego, no la arquitectura.

| Repositorio | Lenguaje | Notas |
| --- | --- | --- |
| [ghostofrasputin/Bosconian](https://github.com/ghostofrasputin/Bosconian) | Processing | El más útil del grupo: clases separadas para formaciones con *boids*, mapa toroidal (wraparound), estación espacial, minas, HUD y colisiones. Relacionado con `LC-FOR`, `LC-ENE-02` y `RF-06`. |
| [NolanNicholson/bosco-3d](https://github.com/NolanNicholson/bosco-3d) | JavaScript | Versión en 3D. |
| [davis-trem/bosconian](https://github.com/davis-trem/bosconian) | GDScript (Godot) | |
| [GordoGezy/BosconianRemaster](https://github.com/GordoGezy/BosconianRemaster) | C# | Proyecto académico corto. |
| [LuciaMew/Bosconian](https://github.com/LuciaMew/Bosconian) | C++ | Trabajo universitario (Fundamentos de los Videojuegos). |

También existen versiones para FPGA (MiSTer, MEGA65) y Atari en ensamblador, que no aplican para este proyecto.

## Evitar

- **[so-kun/Bosconian](https://github.com/so-kun/Bosconian):** es un emulador con una carpeta `roms/`. Probablemente contiene material con copyright y no ayuda con ECS.
- **Búsquedas por "esper":** devuelven varios repositorios recientes de supuestos "cheats" (aimbots, wallhacks) que parecen malware. No los clonen ni ejecuten.

*Búsqueda realizada el 2026-11-03.*
