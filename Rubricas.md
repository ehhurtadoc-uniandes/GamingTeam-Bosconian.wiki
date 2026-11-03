Aquí se encuentran las rúbricas completas de todas las entregas del proyecto final, es decir, cómo serán evaluados en general.

## Evaluaciones en grupo

### Proyecto final - Juego publicado (20% de la nota final)

Aplicar todos los conocimientos aprendidos durante las primeras cuatro semanas del curso de Introducción a desarrollo de videojuegos. Todos estos conocimientos serán empleados en la creación de la reproducción exacta de un juego conocido. Para esto tengan en cuenta los siguientes aspectos:

- El juego se encuentra publicado, en el estado en que se encuentre, en un portal web de juegos: [itch.io](http://itch.io), GameJolt, Newgrounds o cualquier portal parecido.
- Se publica una descripción del juego y un pantallazo del mismo.
- Bonificaciones aplicadas si el juego contiene elementos de bonificación.

Esta rúbrica se evaluará con un total de **20 puntos**, distribuidos así:

| Dimensión | Puntos | Deficiente (0) | Regular (0.1 - 0.9) | Excelente (1.0) |
| --- | --- | --- | --- | --- |
| URL del proyecto finalizado con ejecutable compilado, ya sea para web o para descarga en un portal web ([itch.io](http://itch.io), GameJolt, Newgrounds, etc.) | 5 | El juego no se encuentra publicado y/o el estudiante no envió el URL | Aunque el URL muestra el juego publicado, el sitio no muestra una descripción y pantallazo del mismo | El juego se encuentra publicado en el URL mencionado, con descripción y pantallazo del mismo |
| Escena intro + 10 niveles (con interfaz ronda) + instrucciones + créditos | 1 | No existen las escenas, no se usan o causan errores graves de ejecución | Implementaciones incompletas o deficientes. Falta el número de la ronda en la interfaz | Implementaciones completas |
| Fondo de estrellas (color + parpadeo + movimiento) | 1 | No existen las estrellas | Implementación incompleta o deficiente. Las estrellas no se mueven bien de acuerdo a si están en menú o juego | Estrellas totalmente funcionales |
| Escenas de juego, victoria y derrota | 1 | No existen las escenas o no funcionan | Escenas incompletas o con errores no graves | Escenas completas y funcionales |
| Sistema de cámara para jugador + paralaje (parallax) de estrellas | 1 | No hay cámara de jugador o paralaje | La implementación está incompleta o posee errores | Sistema completamente funcional y correcto |
| Sistema minimapa | 1 | No hay sistema de minimapa | El sistema está incompleto o deficiente | Rastrea al jugador y las bases correctamente |
| Sistema "wraparound" de todas las entidades del mundo | 1 | No hay sistema de wraparound | El sistema no está bien implementado o tiene problemas | Sistema completo |
| Comportamiento del jugador + aceleración + muerte (explosiones) + vidas | 1 | No hay jugador | Falta movimiento, aceleración, muerte o explosiones | Implementación completa |
| Habilidad especial definida por el nivel (tres balas al frente y una atrás) | 1 | No hay habilidad especial | Problemas en el funcionamiento de la habilidad | Implementación completa |
| Spawn y comportamiento de bases (núcleo normal + animado) | 1 | No hay bases | Las bases están incompletas o tienen problemas | Bases totalmente funcionales |
| Spawn y comportamiento (persecución) de enemigos tipo I, P y E | 1 | No hay enemigos | Faltan enemigos o hay problemas de implementación | Enemigos completos |
| Spawn y comportamiento de obstáculos | 1 | No hay obstáculos | Faltan obstáculos o están mal implementados | Sistema completo |
| Sistema de colisión + hitbox | 1 | No hay colisión | Colisiones con errores o deficientes | Sistema funcional |
| Sistema de puntaje y puntaje máximo (incluye vidas) | 1 | No hay puntaje | Puntaje con problemas, sin high score o sin dar vidas | Sistema completo |
| Sistema de alertas VERDE, AMARILLA, ROJA (roja por tiempo) | 1 | Ningún sistema funcional | Sistema incompleto o con errores | Todas las alertas funcionando correctamente |
| Sonidos por eventos y cambio de música por nivel, menú, etc. | 1 | Ningún sonido o música | Pocos sonidos o incompletos, falta el cambio de música | Todos los sonidos y cambios de música |

### Proyecto final - Enlace al código fuente del proyecto (10% de la nota final)

Esta rúbrica se evaluará con un total de **10 puntos**, distribuidos así:

| Dimensión | Puntos | Excelente | Deficiente |
| --- | --- | --- | --- |
| URL al código fuente del proyecto en git | 1 | Sí | No |
| Aplica el patrón ECS (OBLIGATORIO) | 2 | Sí | No |
| Aplica el patrón GAMELOOP | 1 | Sí | No |
| Aplica el patrón COMMAND SIMPLIFICADO | 1 | Sí | No |
| Aplica el patrón STATE | 1 | Sí | No |
| Aplica el patrón SERVICE LOCATOR | 1 | Sí | No |
| Aplica el patrón ESCENA | 1 | Sí | No |
| Uso de ARCHIVOS DE CONFIGURACIÓN | 1 | Sí | No |
| El código fuente corresponde al juego publicado | 1 | Sí | No |

### Documento - Análisis de arquitectura y post-mortem grupal (10% de la nota final)

Construyan un documento en el que lleven a cabo el análisis de la arquitectura y el post-mortem del proyecto, e incluyan los siguientes elementos:

- **Resumen:** presentan el resumen del proceso de desarrollo del proyecto, junto con una evolución del proceso de creación del juego por semana.
- **Análisis arquitectónico:** presenta el análisis arquitectónico del juego (organización de clases, componentes y sistemas, y por qué se tomaron esas decisiones) con diagramas si es posible.
- **Patrones usados:** presentan un análisis acerca de los patrones usados, en particular ECS, en la creación de juegos y otras aplicaciones.
- **Reflexión:** dan respuesta clara y suficiente a los siguientes interrogantes: ¿Qué salió bien? ¿Qué salió mal? ¿Qué se puede cambiar en el futuro?

Esta rúbrica se evaluará con un total de **10 puntos**, distribuidos así:

| Dimensión | Puntos | Deficiente | Regular | Muy bien | Excelente |
| --- | --- | --- | --- | --- | --- |
| Resumen | 2.5 | No entrega | El resumen presenta inconsistencias, o existen procesos que se llevaron a cabo pero que no se enuncian o no se explican con claridad | Aunque se sintetizan las principales acciones que realizaron para llevar a cabo el proyecto, existen algunas imprecisiones que no afectan la comprensión del documento | El resumen sintetiza claramente el proceso que llevaron a cabo para el desarrollo del proyecto, en el que describen las acciones que realizaron semana a semana |
| Análisis arquitectónico | 2.5 | No entrega | El análisis arquitectónico del juego está incompleto, no contiene todos los elementos propuestos (organización de clases, componentes y sistemas, y por qué se tomaron esas decisiones) o algunos de ellos son incorrectos o poco claros | Presentan un análisis arquitectónico del juego en el que incluyen todos los elementos propuestos (organización de clases, componentes y sistemas, y por qué se tomaron esas decisiones) | Presentan un análisis arquitectónico del juego en el que incluyen todos los elementos propuestos e incluyen un diagrama que permite entender con mayor precisión dicho análisis |
| Patrones usados | 2.5 | No entrega | El análisis acerca de los patrones carece de argumentos sólidos o ejemplos que demuestren la importancia o necesidad de estos en la creación de juegos u otras aplicaciones | Aunque se plantea el análisis acerca de los patrones usados, falta mayor información acerca de ECS y su relevancia en la creación de juegos u otras aplicaciones | El análisis acerca de los patrones usados es claro, explica cómo se empleó ECS y su relevancia en la creación de juegos u otras aplicaciones |
| Reflexión | 2.5 | No entrega | Las respuestas no reflejan un ejercicio de evaluación claro acerca del proyecto, son poco argumentadas, imprecisas y no permiten distinguir acciones de mejora | No se da respuesta a la totalidad de las preguntas formuladas, o los argumentos son poco precisos o no permiten determinar acciones de mejora basadas en el proyecto realizado | Existe una reflexión argumentada, sustentada en datos, ejemplos y argumentos, que da respuesta a las preguntas formuladas y que permite visualizar acciones de mejora con base en el proyecto desarrollado |

### Presentación del proyecto (10% de la nota final)

Realizar la presentación del proyecto en formato video con explicaciones acerca de la arquitectura, los roles y desempeños de los integrantes. Tengan en cuenta los siguientes aspectos:

- **Video:** uso de lenguaje audiovisual adecuado. Presenta el juego y los integrantes del equipo.
- **Trabajo de cada integrante:** explican con precisión la labor que desempeñó cada integrante del equipo.
- **Arquitectura ECS:** explicación de la arquitectura ECS dando respuesta a los interrogantes: ¿Qué componentes y sistemas crearon y por qué? ¿Qué archivos de configuración usaron? ¿Qué paradigmas, además de ECS, utilizaron?

Esta rúbrica se evaluará con un total de **10 puntos**, distribuidos así:

| Dimensión | Puntos | Deficiente | Regular | Muy bien | Excelente |
| --- | --- | --- | --- | --- | --- |
| Video | 3.5 | No entrega | El video es confuso, los aspectos audiovisuales no se manejan adecuadamente | El video comunica claramente las ideas del equipo. Se presenta de manera precisa el juego desarrollado, aunque no se enuncian los integrantes del equipo | El video comunica claramente las ideas del equipo. Se presenta de manera precisa el juego desarrollado y los integrantes del equipo |
| Arquitectura | 3.5 | No entrega | No se responde a la totalidad de las preguntas formuladas | Aunque se da respuesta a todas las preguntas planteadas, algunas presentan imprecisiones o no son suficientes en términos de claridad y profundidad | Se da respuesta a todas las preguntas formuladas. Cada explicación es precisa, pertinente y suficiente |
| Trabajo de cada integrante | 3 | No entrega | No es claro quién realizó qué en el proyecto | Existen imprecisiones, pero se logra comprender las tareas que realizó cada uno de los integrantes del equipo | Se describe con claridad las actividades desempeñadas por cada integrante del equipo |

## Evaluación individual (10% de la nota final)

Construya de manera individual un documento post-mortem del proyecto desarrollado, en el que incluya los siguientes elementos:

- **Descripción:** realiza una descripción individual de su rol y trabajo desempeñado en el proyecto de manera específica.
- **Ajustes:** enuncia qué salió bien, qué salió mal y qué cambiaría para un nuevo proyecto a título personal.
- **Evaluación:** plantea un resumen de lo aprendido y analiza sus aprendizajes en relación con la creación de videojuegos.

Esta rúbrica se evaluará con un total de **10 puntos**, distribuidos así:

| Dimensión | Puntos | Deficiente | Regular | Muy bien | Excelente |
| --- | --- | --- | --- | --- | --- |
| Descripción | 3.5 | No entrega | No son claras las actividades y roles que desempeñó en el desarrollo del proyecto | Aunque se plantea una descripción del trabajo y roles desempeñados, existen algunas imprecisiones en la explicación | Presenta una descripción clara del trabajo y roles que desempeñó en el desarrollo del proyecto. Son claras las tareas e influencia en el producto final |
| Ajustes | 3.5 | No entrega | No describe todos los elementos solicitados en el enunciado (aspectos que salieron bien, mal y ajustes que realizaría para un nuevo proyecto a título personal) | Aunque describe todos los elementos solicitados, existen imprecisiones que no afectan la comprensión del documento | Describe de manera clara los aspectos que considera salieron bien, los que salieron mal y explica los ajustes que realizaría para un nuevo proyecto a título personal |
| Evaluación | 3 | No entrega | El resumen no permite comprender los aprendizajes adquiridos durante el curso | Aunque sintetiza los principales aprendizajes del curso, falta explicar con mayor precisión aquellos aspectos conceptuales o procedimentales que debe apropiar en relación con la creación de videojuegos | Sintetiza sus principales aprendizajes, los relaciona con algunos elementos del curso y de su exploración personal. Determina qué aspectos conceptuales y procedimentales debe apropiar en relación con la creación de videojuegos |

## Bonificaciones del proyecto final (10% adicional de la nota final)

Las siguientes rúbricas se considerarán como bonificación adicional. Esta bonificación se agregará a las partes que tengan notas deficientes (ya sea en los trabajos individuales o en otras evaluaciones de grupo). La combinación de estos elementos adicionales podrá dar una nota superior al 100%.

Estas rúbricas son todas opcionales y solo darán bonificación adicional. Las rúbricas que definirán nota adicional son:

- [ ] Intro animado antes del título
- [ ] Modo "atractor"
- [ ] "Cutscene" antes de comenzar el juego
- [ ] Juego con control/gamepad/mando de juegos
- [ ] Nivel "jefe" con enemigo jefe (diseñado por ustedes)
  - Implica diseñar un enemigo "jefe" y un nivel especial para él (con música idealmente)
- [ ] Segunda habilidad especial (diseñada por ustedes)
  - La habilidad debe ser no letal
- [ ] Enemigos y ataques en formación
  - Esto incluye la alerta de FORMACIÓN y mostrar en minimapa
- [ ] Enemigo ESPÍA + puntaje + alerta ROJA
  - Esto implica alerta ROJA causada por no eliminar al espía
- [ ] Escena de felicitación de puntaje máximo
- [ ] Modo Editor
