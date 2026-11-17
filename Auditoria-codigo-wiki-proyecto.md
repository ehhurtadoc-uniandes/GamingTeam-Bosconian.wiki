# Auditoría: código, wiki y Project (16 de noviembre de 2026)

Comparación de lo que hay en `main` (commit `a2209c2`, después del [PR #94](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/pull/94)) contra la wiki, los issues y el [tablero del Project](https://github.com/users/ehhurtadoc-uniandes/projects/3). La hizo Edwin el 16 de noviembre, al empezar la semana 3. Las 457 pruebas pasan en ese commit.

## Resumen

- **El código va por delante de la wiki y del tablero.** Había ocho issues con el código en `main` que seguían abiertos, seis cerrados que el tablero mostraba "In progress" y tres áreas del código sin documentar.
- **El juego todavía no se puede ganar ni perder del todo.** Se vuela, se dispara, se muere y se reaparece, pero las balas del jugador no destruyen enemigos ni bases, no se pasa de nivel y no hay victoria.
- **Un hueco no estaba en ningún issue:** las balas del jugador atraviesan a los enemigos. Quedó como [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96).
- **De los 141 ítems, obligatorios y de bono, de la [[lista de chequeo|Lista-de-chequeo]], 59 están hechos y 12 a medias.**

## Hallazgos en el código

Lo que el código hace distinto de lo que piden el enunciado y la lista de chequeo.

| # | Hallazgo | Requisito | Dónde queda |
| --- | --- | --- | --- |
| 1 | **Las balas del jugador atraviesan a los enemigos.** Ningún sistema cruza las capas `PLAYER_BULLET` y `ENEMY`, así que los enemigos I, P y E no se pueden destruir ni dan sus 50, 60 y 70 puntos. El único puntaje del juego hoy son las rocas y las minas. | `LC-TEN-01/02/03` | Issue nuevo [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96), P0 |
| 2 | **Las bases son indestructibles.** Las balas del jugador también las atraviesan. Sin esto no se puede pasar de nivel. | `LC-BAS-01`, `LC-BAS-07` | [#21](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/21), ya desbloqueado |
| 3 | **Solo hay un nivel**, `level_test.json`, y no hay forma de pasar al siguiente. El selector de ronda del título solo ofrece la ronda 1. | `LC-EG-03`, `LC-ESC-04.4` | [#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26) y [#39](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/39) |
| 4 | **La derrota es provisional.** Al perder las vidas sale "FIN DEL JUEGO" y se vuelve al título; falta la opción de continuar con sus 5 segundos. No hay escena de victoria. | `LC-ESC-05`, `LC-ESC-06` | [#36](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/36) y [#37](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/37) |
| 5 | **Las rocas indestructibles están quietas.** Deberían moverse en una dirección al azar y rebotar en las bases. | `LC-OBS-03.1`, `LC-OBS-03.3` | [#23](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/23) sigue abierto |
| 6 | **Los enemigos atraviesan rocas y minas.** Solo los mata la explosión de una mina. | `LC-OBS-04` | [#23](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/23) sigue abierto |
| 7 | **Las estrellas parpadean prendido/apagado.** Se pide un brillo lento, con transparencia de 0 a 255. | `LC-EST-02` | [#10](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/10) sigue abierto |
| 8 | **Romper una roca no deja explosión**, ni tampoco una bala absorbida. | `LC-COL-05` | Para el pulido ([#42](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/42)) |
| 9 | **La pausa no da acceso al menú de opciones.** | `LC-ESC-04.3.5` | [#35](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/35) sigue abierto |
| 10 | **La tecla X no hace nada**, aunque las instrucciones dicen "X: HABILIDAD ESPECIAL". El disparo especial es automático en los niveles que lo dan. X está reservada para el bono de la segunda habilidad. | `LC-HAB2-03` | Corregir el texto de `instructions.json` o hacer el bono [#54](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/54) |
| 11 | **El juego no tiene nombre.** El título dice "PROYECTO FINAL". | — | Decisión del equipo; se cambia en `title.json` |
| 12 | **El modo de depuración está encendido en `main`** (`debug.json` con `enabled: true`), así que la versión de itch.io muestra etiquetas sobre los enemigos y acepta las teclas 1, 2, 3, H, K y L. No es el modo trampa que pide `LC-EG-04`. | `LC-EG-04` | Apagarlo antes de la entrega; el modo trampa es [#40](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/40) |
| 13 | **No hay sonido.** `SoundsService` existe, pero no existe la carpeta de sonidos ni hay llamadas a `play`. | `RF-13` | [#38](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/38) |
| 14 | **Solo la nave, las rocas y las minas tienen sprite.** Enemigos, bases, balas y explosiones son rectángulos de color. | — | Cada área, al cerrar sus issues |

Lo que **sí** quedó verificado está marcado en la [[lista de chequeo|Lista-de-chequeo]].

## Hallazgos en la wiki

| Hallazgo | Qué se hizo |
| --- | --- |
| No existía una página de Mundo y niveles: cámara, wraparound, estrellas, obstáculos y minimapa estaban sin documentar | Página nueva [[Mundo y niveles|Mundo-y-niveles]], escrita desde el código. Catalina debe revisar los "por qué" |
| Las bases (#19) y las torretas (#20) no estaban en [[Enemigos e IA|Enemigos-e-IA]] | Secciones nuevas |
| La publicación en itch.io (#8) no estaba documentada | Página nueva [[Despliegue web|Despliegue-web]] |
| El sprite de la nave (PR #92) no estaba en [[Jugador y combate|Jugador-y-combate]] | Sección nueva |
| [[Estructura y convenciones|Estructura-y-convenciones]] no listaba la escena `defeat` ni once de los archivos de `assets/cfg`, y describía el dibujo sin la cámara | Tablas y descripción al día |
| La portada no enlazaba Estructura y convenciones | Enlaces a todas las páginas de diseño |
| La [[lista de chequeo|Lista-de-chequeo]] no tenía ningún ítem marcado | 59 ítems marcados y 12 señalados como parciales, con lo que falta |
| En la [[bitácora|Bitacora-semanal]] faltaban las decisiones de las semanas 1 y 2, el avance de Catalina y los aportes de Edwin a los PRs de otras áreas | Agregados, con enlaces a issues y PRs |
| `docs/formato-niveles.md` dice que `spawner` es obligatorio, pero el código acepta niveles sin spawner | Sin cambio: está en el repo. Lo corrige quien toque ese archivo |
| El `README.md` dice "Enlace: *pendiente*" para itch.io | Sin cambio: está en el repo |
| En la página del [[Enunciado]] los `RF` no están marcados | Sin cambio: se marcan al final, contra la rúbrica |

## Hallazgos en los issues y el Project

| Hallazgo | Qué se hizo |
| --- | --- |
| #6, #7, #8, #19, #20 y #24 tenían el código en `main` y seguían abiertos | Con la wiki escrita cumplen su Definition of Done: cerrados y en *Done* |
| #10 y #23 tienen el código en `main`, pero les falta parte de lo que piden (hallazgos 5, 6 y 7) | Siguen abiertos, en *In progress*, con un comentario que dice qué falta |
| #15, #16, #17, #22, #30 y #41 estaban cerrados pero en *In progress* | Pasados a *Done* |
| #16, #17, #22, #30 y #41 se cerraron al abrir su PR, horas antes de fusionarlo | Ya están fusionados. Acuerdo en la bitácora: se cierra al fusionar |
| El "Closes #24" del PR #82 no cerró el issue; #23 no estaba enlazado al PR | #24 cerrado a mano; #23 comentado |
| #35 (pausa) estaba en *Backlog* con casi todo en `main` | *In progress* |
| #95 (sprite de la nave) no estaba en el tablero | Agregado en la Semana 3, cerrado y en *Done* |
| El hallazgo 1 no tenía issue | [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96), P0, Semana 3, *Ready* |
| Issues desbloqueados seguían en *Backlog* | #21, #27, #29, #32, #34, #37, #38 y #40 pasados a *Ready* |
| Solo los issues de Edwin tienen responsable asignado | Sin cambio: cada quien se asigna los suyos |
| #6, #7, #8, #10, #14, #16, #19, #20, #23 y #24 no tienen su PR enlazado en el tablero | Sin cambio: el enlace solo se crea si el PR dice `Closes #N`. Los PRs están citados en la bitácora |
| 19 de los 30 PRs fusionados tienen una aprobación; los once sin revisión son casi todos de las dos primeras semanas | Sin cambio. Desde el PR #75 todos entran aprobados |

## Cómo queda el tablero

| Semana | Hechos | En progreso | Listos | En backlog |
| --- | --- | --- | --- | --- |
| 1 | 11 de 13 | #10, #13 | — | — |
| 2 | 10 de 13 | #23 | #21 | #26 |
| 3 | 6 de 17 | #35 | #27, #29, #32, #34, #37, #38, #40, #96 | #36, #39 |
| 4 | 0 de 10 | — | — | Todos |

## Qué sigue

1. **Cerrar el ciclo del nivel**, en este orden: [#96](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/96) (balas contra enemigos), [#21](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/21) (destruir bases), [#26](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/26) (pasar de nivel), y [#36](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/36) y [#37](https://github.com/ehhurtadoc-uniandes/GamingTeam-Bosconian/issues/37) (victoria y derrota).
2. **Catalina:** revisar [[Mundo y niveles|Mundo-y-niveles]] y terminar #10 y #23.
3. **Todos:** al fusionar un PR, cerrar el issue, marcar sus ítems en la [[lista de chequeo|Lista-de-chequeo]] y escribir la bitácora.
4. **Antes de la entrega:** apagar `debug.json`, poner el enlace de itch.io en el README y decidir el nombre del juego.
