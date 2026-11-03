> 🎮 Proyecto en grupo · Introducción a desarrollo de videojuegos · Reproducción exacta de BOSCONIAN (versión Sharp X68000)

## Enunciado

Aplicar todos los conocimientos aprendidos durante las primeras cuatro semanas del curso de Introducción a desarrollo de videojuegos. Todos estos conocimientos serán empleados en la creación de la reproducción exacta de un juego conocido.

## Objetivos

Los objetivos que este proyecto aplicará son:

- Aplicar la estructura básica del patrón gameloop en un proyecto de desarrollo de videojuego.
- Aplicar las bases de la estructura de la arquitectura ECS (Entidad-Componente-Sistema) en un proyecto de desarrollo de videojuego.
- Matemáticas en videojuegos.
- Entender e implementar un sistema básico de colisión.
- Reconocer y aplicar el patrón de diseño command, para el diseño de input de dispositivos y acciones.
- Identificar el concepto de "Game feel" y su aplicación en los videojuegos.
- Entender los conceptos básicos de texturas, sprites y animación 2D cuadro a cuadro, e implementar en un programa real.
- Aplicar el patrón "State" y utilizarlo en un programa real con el uso de IA de varias entidades en un juego.
- Entender los conceptos básicos de administración de recursos (assets) e implementar en un programa real, usando el patrón service locator.
- Conocer los métodos de despliegue de videojuegos para diferentes plataformas, y aplicar métodos específicos de despliegue en el lenguaje Python para escritorio y web.
- Reconocer el concepto de escena, y su manejo abstracto como patrón, y aplicar este conocimiento en un proyecto de juego real.

### ⭐ Objetivos bono

Existen objetivos enseñados en las siguientes semanas que se considerarán un bono si se implementan:

- Reconocer e identificar las diferencias entre motores de juegos y APIs o frameworks para juegos.
- Reconocer las diferentes formas de clasificación de herramientas en videojuegos y su aplicación en la creación de uno.
- Reconocer el concepto de IA de steering behaviours, su impacto en el concepto de emergencia, y aplicarlo en un juego.

## Producto o entregable

### BOSCONIAN (versión para Sharp X68000)

Bosconian es un juego de Arcade, creado en 1981. Un juego exitoso para su época, y considerado el padre de los juegos multilaterales.

De Bosconian han habido muchos portes y muchas versiones en otras plataformas a lo largo del tiempo. En particular, vamos a implementar una versión de Bosconian creada por NAMCO y DEMPA, para la máquina Sharp X68000 en 1988.

Esta máquina era increíblemente potente para la época, tanto así que se usaba no solo para jugar, sino para crear juegos. Esta máquina solo salió en Japón, pero su librería de juegos es muy grande.

> 🎯 El proyecto tiene un fuerte énfasis en la exactitud: no es un proyecto "similar", no es un proyecto "inspirado en". El producto final esperado debe ser lo más similar posible al juego original, replicando con las mismas dimensiones, sonidos y comportamientos.

## Resumen rápido

| Aspecto | Detalle |
| --- | --- |
| Juego a replicar | Bosconian (Sharp X68000, NAMCO/DEMPA, 1988) |
| Modalidad | Proyecto en grupo |
| Lenguaje de despliegue | Python (escritorio y web) |
| Criterio clave | Exactitud: dimensiones, sonidos y comportamientos |
| Patrones y arquitectura | Gameloop, ECS, Command, State, Service Locator, Scene |
| Conceptos base | Colisiones, matemáticas, game feel, sprites y animación 2D |

## Instrucciones para jugar

- Deben hacer click en «Boot with the Selected disks» para jugar.
- El juego usa gamepad. Pueden ajustarlo en las opciones.
  - Si no tienen gamepad, pueden cambiarlo para que use teclado en las opciones: [...] → Input → Keyboard Assignment → Enable Keyboard Assignment
- Controles con teclado: Flechas direccionales, Z y X.
- Controles con gamepad: joystick izquierdo, A/X y B/círculo.

## Requisitos funcionales del proyecto

Para ser claros, del proyecto no se espera una realización 100% del juego presentado, pero sí se espera el mejor esfuerzo para reproducir el videojuego lo más fiel posible.

### Requerimientos obligatorios

El proyecto va a pedir exactitud en los siguientes elementos, los cuales servirán para obtener un 100% de la nota:

> ⚠️ **Uso de la arquitectura ECS para el desarrollo del proyecto.** Si el proyecto no utiliza arquitectura ECS en su mayoría, no será aceptado, así cumpla los demás requisitos.

- [ ] Escena intro + 10 niveles (con interfaz ronda) + instrucciones + créditos
- [ ] Fondo de estrellas (color + parpadeo + movimiento)
- [ ] Escenas de juego, victoria y derrota
- [ ] Sistema de cámara + parallax estrellas
- [ ] Sistema minimapa
  - Rastrea bases, jugador y formaciones (bono)
- [ ] Sistema "wraparound" de todas las entidades del mundo
  - Ej.: si salen de un lado aparecen en el otro, en vertical y horizontal
- [ ] Comportamiento del jugador + vidas
  - Movimiento con aceleración
  - Disparo simple (dos balas)
  - Sistema de muerte (con varias explosiones) y vidas
- [ ] Habilidad especial definida por el nivel
  - Disparo especial (cuatro balas: tres al frente y una atrás)
- [ ] Spawn y comportamiento de bases
  - Seis torres + balas
  - Núcleo normal y animado + enemigo E, dependiendo del nivel
  - Posición horizontal o vertical, dependiendo del nivel
- [ ] Spawn y persecución de enemigos
  - Tipo I, P, E
  - Persecución, muerte y explosión simple
- [ ] Spawn de obstáculos
  - Rocas
  - Minas (animadas, explosiones letales)
  - Rocas indestructibles
- [ ] Sistema de colisión + hitbox
  - Enemigos, balas enemigas y amigas, bases y obstáculos
- [ ] Sonidos por eventos y cambio de música por nivel, menú, etc.
- [ ] Sistema de puntaje y puntaje máximo (incluye vidas)
- [ ] Sistema de alertas
  - VERDE
  - AMARILLA
  - ROJA (causada por tiempo de espera)
- [ ] Distribución a través del portal [itch.io](http://itch.io)
  - Se recomienda que sea distribución web o distribución en Windows.
  - Es poco común distribuir ejecutables de Mac OSX y no se recomienda hacerlo.

### Notas

- Se permite el uso de código ya creado en las tareas previas.
- Se ofrecerán recursos de licencia libre de imágenes, sonido y fuentes de texto para crear el juego.
- Se permitirá crear sus propios assets de sonidos, imágenes, fuentes, etc., siempre y cuando respeten derechos de copyright y conserven el tamaño original del juego.
- La resolución del juego es 256x208 TOTAL, o 256x256 px con bordes negros arriba y abajo de 24 px.

### Requerimientos opcionales de bonificación (10% sobre la nota)

Los siguientes requerimientos son de bonificación y pueden ser usados para obtener una nota sobre el 100%:

- [ ] Intro animado antes del título
- [ ] Modo "atractor"
- [ ] "Cutscene" antes de comenzar el juego
- [ ] Juego con control/gamepad/mando de juegos
- [ ] Nivel "jefe" con enemigo jefe (diseñado por ustedes)
  - Implica diseñar un enemigo "jefe" y un nivel especial para él (con música idealmente)
- [ ] Segunda habilidad especial (diseñada por ustedes)
  - La habilidad debe ser no letal
- [ ] Enemigos y ataques en formación
  - Esto incluye la alerta de formación y mostrar en minimapa
- [ ] Enemigo ESPÍA + puntaje + alerta ROJA
  - Esto implica alerta ROJA causada por no eliminar al espía
- [ ] Escena de felicitación de puntaje máximo
- [ ] Modo Editor

A lo largo del proyecto también existen otros entregables, como documentos y código fuente.

## Recursos para el proyecto

Para evitar problemas de copyright, se utilizarán imágenes y sonidos libres, que conservan las características originales del juego para representar los mismos retos.

Pueden descargar los recursos del proyecto en el sitio web del curso, en **PROYECTO FINAL - RECURSOS DEL PROYECTO**. En el enlace se encuentran los siguientes elementos:

- **Imágenes:** imágenes animadas y no animadas de todos los elementos del juego.
  - Son bienvenidos de modificar las imágenes, reordenarlas, cortarlas, etc., de acuerdo a lo que necesiten.
  - También pueden crear sus propias imágenes. Sin embargo, por favor sigan la estructura de tamaño de las que se ofrecen para que sea lo más fiel al juego original.
- **Sonidos:** algunos sonidos para el juego.
  - No es un inventario completo de sonidos; se recomienda que creen los suyos propios o busquen en internet.
  - Herramienta recomendada para generar sonidos sencillos y descargarlos sin líos: [sfxr.me](https://sfxr.me/)
  - No olviden convertir los sonidos a OGG para que funcionen en web si piensan exportar a web. Una herramienta como Audacity debería permitirlo sin problemas.
- **Fuente:** una fuente de pixel que coincide con el estilo del juego.
- **Configs:** ejemplo de configuraciones muy básicas.
  - La configuración de `window.json` les da la resolución del juego original (\<TODO: resolución>).
  - No hay archivos de configuración más allá de estos extremadamente básicos. Se espera que ustedes creen su propia configuración. Pueden usar los formatos usados en los ejercicios individuales, pero es de esperar que tengan que crear los suyos para varias cosas del juego.

> 📌 **NOTA:** Si desean utilizar recursos propios, son bienvenidos de usar recursos ya existentes o crear nuevos, siempre y cuando respeten el copyright de los recursos que utilicen y respeten la resolución original del juego.
>
> - Resolución: **256x208** total
> - O **256x256 px** con bordes negros arriba y abajo de **24 px**

## Proceso

El proyecto consistirá en una serie de entregables formativos a lo largo de las cuatro primeras semanas. Comenzando con un documento de propuesta de proyecto, seguido por un avance y, al final, con un entregable final y un post-mortem tanto grupal como individual.

Se ofrecerá asistencia continua en las sesiones asíncronas del curso y en el canal oficial de Slack del curso.

## Trabajo en equipo

El desarrollo del proyecto debe ser en grupos. Los grupos son de al menos tres personas, máximo cuatro. No se permitirán proyectos individuales bajo ninguna circunstancia. Proyectos en parejas serán evaluados caso por caso.

La asignación de equipos será responsabilidad de los estudiantes en la cuarta semana y antes de la primera entrega de avance, que deberá ser grupal.

> 💻 Es importante hacer énfasis en que este es un curso de programación de videojuegos. Aunque es posible que puedan hacer algún arte, sonido o algo adicional para este proyecto, se espera que todos los integrantes del grupo programen. Se espera que cada miembro del equipo contribuya en programación y código, y que esto se refleje dentro del proyecto. No hacerlo acarreará una penalización de la nota.

La documentación y proyectos a entregar en cada hito se harán de manera grupal. La excepción será la última entrega, que también tendrá un post-mortem individual además del post-mortem grupal.

## Conformación de grupos

Para registrar sus grupos para el curso "Introducción al desarrollo de videojuegos", deben acceder al archivo en el siguiente enlace: \<TODO: ENLACE PENDIENTE>

**Instrucciones de registro**

- **Plazo de registro:** el plazo máximo para registrarse en grupos es el domingo 26 a media noche.
- **Composición de los grupos:** cada grupo debe estar conformado por un mínimo de 3 y un máximo de 4 personas.
- **Asignación aleatoria:**
  - Si todos los grupos ya están conformados con 4 integrantes antes de la fecha límite, se comenzarán a asignar nuevos grupos de manera aleatoria.
  - En caso de que haya grupos con solo 3 integrantes, se asignará un cuarto integrante, a menos que los estudiantes soliciten y justifiquen una razón válida para mantener el grupo solo con 3 personas.
- **Creación de proyecto:** crear un proyecto GIT PRIVADO, al que tengan acceso los profesores y los monitores, aparte de ustedes como grupo.

Asegúrense de completar su registro antes de la fecha límite para garantizar su participación en el curso. Si tienen alguna pregunta, no duden en ponerse en contacto.

## Entregas formativas de las primeras tres semanas (no calificables)

Las primeras tres entregas formativas del proyecto no son obligatorias ni calificables. Se considerarán una invitación para los profesores y tutores que deseen una revisión del estado del proyecto. Consideren las entregas como una mentoría del proyecto.

> 🚫 **ESTAS ENTREGAS NO SON CALIFICABLES Y NO DAN NOTA, NI BONO. SI NO DESEAN HACERLAS, NO HAY NINGÚN PROBLEMA.**

**Formato de entregas formativas (no calificable)**

- **Nombre y descripción del grupo**
  - Integrantes, correos, sitio GitHub PRIVADO y documentos que tengan en el momento.
- **Propuesta técnica de proyecto**
  - Desde un punto de vista técnico y arquitectónico, ¿cómo piensan afrontar este trabajo?
- **Documento de avance**
  - Una descripción inicial de la arquitectura propuesta para el proyecto. Debe seguir la estructura básica de ECS para ser válido.
  - Descripción de los cambios ocurridos en la arquitectura hasta ahora.
  - Descripción de cada integrante de qué ha hecho y en qué ha trabajado.
  - Planes para determinar el alcance de la entrega final.
  - Código fuente elaborado hasta el momento.

## Entrega sumativa final (calificable)

La última semana será una entrega sumativa calificable de todo el proyecto. Los elementos a entregar serán:

### 1. Proyecto finalizado

- Ejecutable compilado, ya sea para web o para descarga en un portal web (GameJolt o [itch.io](http://itch.io)).
- El juego se encuentra publicado, en el estado en que se encuentre, en un portal web de juegos: [itch.io](http://itch.io), GameJolt, Newgrounds o cualquier portal parecido.
- Se publica una descripción del juego y un pantallazo del mismo.
- Bonificaciones aplicadas si el juego contiene elementos de bonificación.

### 2. Código fuente del proyecto final

- Enlace en GitHub con un tag final asociado a una descripción.
- El código fuente refleja el funcionamiento de lo publicado.
- Tiene un trabajo notorio y progresivo a lo largo de las semanas, según los registros en GitHub.

### 3. Documento de descripción de arquitectura y post-mortem grupal

- Describe un resumen del proceso de desarrollo del proyecto, junto con una evolución del proceso de creación del juego por semana.
- Contiene un análisis arquitectónico del juego (organización de clases, componentes y sistemas, y por qué se tomaron esas decisiones), con diagramas si es posible.
- Análisis y opinión grupal de los patrones usados, en particular ECS, en la creación de juegos vs. otras aplicaciones.
- ¿Qué salió bien? ¿Qué salió mal? ¿Qué se puede cambiar en el futuro?

### 4. Documento post-mortem individual (ENTREGA INDIVIDUAL)

- Elaboración personal e individual de un documento post-mortem.
- Descripción individual de lo que trabajó en su rol en el proyecto de manera específica.
- Qué salió bien, mal y qué cambiarían para un nuevo proyecto a título personal.
- Resumen de lo aprendido y análisis de lo aprendido en relación con la creación de videojuegos.

### 5. Presentación en vivo o preparada del proyecto final

Un video explicando el resultado del proyecto. En esencia, un post-mortem en forma de presentación, que incluye:

- Presentación del juego, equipo y roles.
- Explicación de la arquitectura ECS:
  - ¿Qué componentes y sistemas crearon y por qué?
  - ¿Qué archivos de configuración usaron?
  - ¿Qué paradigmas, además de ECS, utilizaron?
- Explicación del trabajo de cada persona.
- Pueden incluir un tráiler si lo desean, pero no es obligatorio.

## Criterios de retroalimentación y evaluación

La evaluación del proyecto se dividirá entre cada ítem entregado.

**Entregables del proyecto final (50%)**

| Entregable | Peso |
| --- | --- |
| Juego publicado en sitio web | 20% |
| Enlace al código fuente del proyecto | 10% |
| Documento de post-mortem en grupo | 10% |
| Documento post-mortem individual | 10% |
| Video en vivo o preparado de presentación del proyecto | 10% |

## Recomendaciones para un proyecto exitoso

Para poder terminar este proyecto de manera satisfactoria, se recomienda ampliamente hacer lo siguiente:

- Observar los videos y video tutoriales ofrecidos en cada semana. Hablan de temas fundamentales para aplicar en el proyecto, especialmente para las bonificaciones.
- Utilizar los programas creados en los ejercicios individuales y las demostraciones. Es altamente recomendado y alentado para poder terminar el proyecto de manera satisfactoria.
- Implementar algún sistema de trampas o de acceso rápido a todas las características del juego para que se pueda apreciar bien lo implementado. Ofrecer esto en el README o las instrucciones del proyecto al ser subido.
- Consultar sus problemas con los tutores, monitores o profesores, que estarán en mentoría con ustedes para una resolución satisfactoria del proyecto.
