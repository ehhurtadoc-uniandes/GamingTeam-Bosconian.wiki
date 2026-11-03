> 🏷️ **Identificadores:** todos los ítems usan el prefijo `LC` + sección: `EG` estructura general · `ESC` flujo de escenas · `COL` colisiones · `EST` estrellas · `CAM` cámara · `PUN` puntaje · `MIN` minimapa · `ALE` condición de alerta · `VID` vidas · `RON` ronda · `JUG` jugador · `HAB` habilidad especial · `HAB2` segunda habilidad · `GPD` gamepad · `ENE` enemigos · `TEN` tipos de enemigos · `BAS` bases · `FOR` formaciones · `OBS` obstáculos. Los subniveles se numeran con punto (p. ej. `LC-ESC-04.2.1`).

Esta es una lista posible de elementos para "hacer check", para que ustedes tengan una guía del funcionamiento del juego. Se ve como una lista larga, pero se espera que sea bien específica y desglosada para que tengan una idea de qué es lo que les falta para tener un juego completo.

> ⭐ **Nota:** todos los elementos marcados con ⭐ (en negrita + itálica) son los **bonos**.

## Estructura general

- [ ] `LC-EG-01` El juego debe ser implementado únicamente utilizando Pygame + Esper
  - [ ] `LC-EG-01.1` Solamente se permiten API externos para cargar archivos JSON
  - [ ] `LC-EG-01.2` Traten de no abusar de las librerías de Python. Limítense a lo básico
- [ ] `LC-EG-02` Deben utilizar la arquitectura ECS utilizando Esper
- [ ] `LC-EG-03` Debe tener al menos 10 niveles individuales antes de lograr la victoria
- [ ] `LC-EG-04` Implementen un modo "trampa" para que sea fácil observar el juego
- [ ] `LC-EG-05` ⭐ ***Diseño de un nivel "jefe"***
  - [ ] `LC-EG-05.1` Esto implica el diseño de un personaje "jefe" y un mundo jefe
- [ ] `LC-EG-06` Todas las definiciones de nivel, jugador, enemigos, recursos, etc. deben estar definidas en algún archivo externo (JSON, XML, CSV, binario, etc.)

## Flujo de escenas

- [ ] `LC-ESC-01` ⭐ ***Intro animado***
  - [ ] `LC-ESC-01.1` Al iniciar el juego. Se debe poder saltar al presionar un botón
- [ ] `LC-ESC-02` Escena de título
  - [ ] `LC-ESC-02.1` Selección de niveles
  - [ ] `LC-ESC-02.2` Opción para seleccionar los créditos (o mostrarlos en el título)
  - [ ] `LC-ESC-02.3` Opción para ver las instrucciones (o esperar y salen)
- [ ] `LC-ESC-03` ⭐ ***Modo atractor + instrucciones***
  - [ ] `LC-ESC-03.1` El modo atractor se ejecuta solo después de un tiempo sin hacer nada
  - [ ] `LC-ESC-03.2` Debe contener el modo atractor seguido de las instrucciones
  - [ ] `LC-ESC-03.3` Se debe poder interrumpir el modo atractor en cualquier momento
- [ ] `LC-ESC-04` Escenas de niveles (al menos 10 niveles)
  - [ ] `LC-ESC-04.1` ⭐ ***"Cutscene" al comenzar el juego***
    - [ ] `LC-ESC-04.1.1` Animación sencilla, ver el juego para darse una idea
  - [ ] `LC-ESC-04.2` Al iniciar, texto y sonido de "BLAST OFF!" o similar. No se puede mover el jugador en este momento
  - [ ] `LC-ESC-04.3` Se debe poder pausar el juego
    - [ ] `LC-ESC-04.3.1` Al pausar el juego, los enemigos y el jugador desaparecen
    - [ ] `LC-ESC-04.3.2` Las estrellas permanecen brillando pero quietas
    - [ ] `LC-ESC-04.3.3` Las imágenes del minimapa desaparecen
    - [ ] `LC-ESC-04.3.4` Aparece un texto que diga "JUEGO PAUSADO" o algo parecido
    - [ ] `LC-ESC-04.3.5` Se puede acceder al mismo menú de opciones de la escena de título
  - [ ] `LC-ESC-04.4` Se pasa de nivel al eliminar todas las bases del mismo
- [ ] `LC-ESC-05` Escena de victoria al terminar todos los niveles (i.e. nivel 10 o nivel jefe → victoria)
  - [ ] `LC-ESC-05.1` Pasa a la escena de título al presionar un botón
  - [ ] `LC-ESC-05.2` Muestra cuántas vidas y continuaciones se usaron
- [ ] `LC-ESC-06` Escena de derrota al perder todas las vidas
  - [ ] `LC-ESC-06.1` Tiene una opción de "continuar" en el mismo nivel en que se encuentra, con un tiempo máximo de 5 segundos para aceptar. Si no se acepta, se devuelve a la escena de título
  - [ ] `LC-ESC-06.2` Continuar significa recuperar todas las vidas y perder todo el puntaje
- [ ] `LC-ESC-07` ⭐ ***Escena de felicitación de puntaje máximo***
  - [ ] `LC-ESC-07.1` En victoria o derrota, si se supera el puntaje máximo, sale esta escena de celebración
- [ ] `LC-ESC-08` ⭐ ***Modo editor***
  - [ ] `LC-ESC-08.1` Presionar un botón en gameplay para entrar y salir de "modo editor"
  - [ ] `LC-ESC-08.2` Se pueden cargar y guardar niveles
  - [ ] `LC-ESC-08.3` Se pueden colocar las bases enemigas del juego (rotadas o no) y definir el punto de partida del jugador
  - [ ] `LC-ESC-08.4` Se definen otras opciones que consideren relevantes (e.g. dificultad, música de fondo, si recibe la habilidad especial o no, etc.)

## General

### Colisiones

- [ ] `LC-COL-01` Se deben usar colisiones rectangulares tipo AABB
- [ ] `LC-COL-02` Se debe usar un componente tipo HitBox para tener colisiones aparte
- [ ] `LC-COL-03` Si los enemigos chocan entre ellos o contra una base, "rebotan"
- [ ] `LC-COL-04` Si los enemigos o balas enemigas chocan con el jugador, mueren ellos y el jugador también
- [ ] `LC-COL-05` Toda colisión provoca una explosión, con la excepción del jugador, que provoca varias
- [ ] `LC-COL-06` Las explosiones de los enemigos conservan la velocidad del enemigo

### Estrellas

- [ ] `LC-EST-01` Generadas al azar en todas las escenas, con colores al azar
- [ ] `LC-EST-02` Las estrellas brillan lentamente con transparencia de 0 a 255, a una velocidad fija pero a diferentes tiempos
- [ ] `LC-EST-03` Efecto paralaje (parallax): las estrellas se mueven a una velocidad diferente, más despacio que los elementos del frente
- [ ] `LC-EST-04` En los menús diferentes al juego, las estrellas van de arriba hacia abajo

### Cámara

- [ ] `LC-CAM-01` Debe existir una "cámara" que siga al jugador en el mundo
- [ ] `LC-CAM-02` Todos los elementos dependen del posicionamiento de la cámara
- [ ] `LC-CAM-03` La interfaz NO depende de la cámara. Deben encontrar un modo de distinguir entre los dos elementos

## Interfaz

### Puntaje

- [ ] `LC-PUN-01` Texto de HI-SCORE. Comienza por defecto en 20.000 puntos
- [ ] `LC-PUN-02` 1UP marca el puntaje del jugador
- [ ] `LC-PUN-03` Si supera el HI-SCORE, se actualiza al mismo tiempo

### Minimapa

- [ ] `LC-MIN-01` Muestra tres cosas: el jugador, las bases enemigas y los ataques especiales de formación
- [ ] `LC-MIN-02` El mundo se repite en dos dimensiones: llegar a un lado hace que se vaya al otro extremo del minimapa

### Condición de alerta

El juego tiene tres niveles de alerta en cada nuevo nivel.

- [ ] `LC-ALE-01` Si no se está jugando, está en VERDE por defecto
- [ ] `LC-ALE-02` **VERDE:** no salen enemigos. Todos los niveles comienzan en VERDE. Después de un tiempo corto pasa a AMARILLO
- [ ] `LC-ALE-03` **AMARILLO:** salen enemigos dependiendo de la dificultad del nivel. Salen enemigos en formación cada cierto tiempo. Destruir una base hace pasar temporalmente a VERDE
- [ ] `LC-ALE-04` **ROJO:**
  - [ ] `LC-ALE-04.1` Si el nivel se demora mucho tiempo en terminar
  - [ ] `LC-ALE-04.2` ⭐ ***Si un espía no se elimina antes de desaparecer de la pantalla***
  - [ ] `LC-ALE-04.3` Salen enemigos todo el tiempo sin piedad. No se puede bajar de ROJO
  - [ ] `LC-ALE-04.4` Los enemigos se mueven más o menos al doble de velocidad y salen al doble del ritmo del nivel actual
  - [ ] `LC-ALE-04.5` Recuerden probar esto bien para que no sea demasiado difícil
- [ ] `LC-ALE-05` Cada paso de alerta viene con un sonido

### Vidas

- [ ] `LC-VID-01` El jugador tiene cuatro vidas (cero vidas se considera una vida)
- [ ] `LC-VID-02` Se obtiene una vida extra:
  - [ ] `LC-VID-02.1` A los 50.000 puntos
  - [ ] `LC-VID-02.2` A los 100.000 puntos
  - [ ] `LC-VID-02.3` Cada 100.000 puntos (200.000, 300.000, 400.000, etc.)
- [ ] `LC-VID-03` Si supera el máximo número de vidas visibles (cuatro), sale un número mostrando el total en la esquina inferior derecha de las vidas

### Ronda (nivel)

- [ ] `LC-RON-01` Texto que marca en qué ronda/nivel se encuentra el jugador. Si no se está jugando, por defecto el número es 1

## Jugador

- [ ] `LC-JUG-01` Movimiento automático, con aceleración lenta al comenzar el nivel
- [ ] `LC-JUG-02` Selección de dirección con flechas
- [ ] `LC-JUG-03` Disparo de DOS balas, una hacia adelante del jugador y otra hacia atrás, con la tecla Z
- [ ] `LC-JUG-04` Con la primera habilidad especial se pueden disparar tres balas de frente
- [ ] `LC-JUG-05` Las balas desaparecen al salir de la pantalla

### Habilidad especial (tres balas disparando al frente)

- [ ] `LC-HAB-01` El jugador debe tener una habilidad especial
  - [ ] `LC-HAB-01.1` En el juego original, recibe la posibilidad de disparar tres balas hacia adelante
  - [ ] `LC-HAB-01.2` Esto se define por nivel: si tiene la habilidad especial o no
  - [ ] `LC-HAB-01.3` Al principio del nivel sale un mensaje marcando la habilidad especial

### ⭐ Segunda habilidad especial (naturaleza definida por ustedes)

- [ ] `LC-HAB2-01` ⭐ ***NO ES UNA HABILIDAD AGRESIVA ESTÁNDAR (e.g. NO "mata naves")***
- [ ] `LC-HAB2-02` ⭐ ***Debe estar definida en configuración***
- [ ] `LC-HAB2-03` ⭐ ***Se activa con la tecla X***
- [ ] `LC-HAB2-04` ⭐ ***Debe tener un límite/cooldown/número limitado de usos***
- [ ] `LC-HAB2-05` ⭐ ***Definida por un ítem que se consigue en el mundo. El ítem se ve en el minimapa cuando aparece, y su probabilidad de aparecer cada cierto tiempo se define por nivel***

### ⭐ Juego con control (i.e. gamepad)

- [ ] `LC-GPD-01` ⭐ ***Se puede cambiar entre teclado y gamepad sin problema***

## Enemigos

- [ ] `LC-ENE-01` Los enemigos salen al azar desde todas las direcciones. Aumentan dependiendo de la dificultad
- [ ] `LC-ENE-02` Los enemigos tienen comportamiento de IA con "steering behaviours"
  - [ ] `LC-ENE-02.1` Dependiendo de la dificultad, se aproximan más al jugador o se desvían más
  - [ ] `LC-ENE-02.2` Su velocidad siempre es un poco mayor que la del jugador

### Tipos de enemigos

- [ ] `LC-TEN-01` **Tipo I** (50 puntos): persiguen y se van después de un rato
- [ ] `LC-TEN-02` **Tipo P** (60 puntos): persiguen pero rápidamente se vuelven aleatorios
- [ ] `LC-TEN-03` **Tipo E** (70 puntos): van derecho, rápido, y no se desvían
- [ ] `LC-TEN-04` Salen del núcleo de las bases cuando están abiertas (se abren y cierran)
- [ ] `LC-TEN-05` ⭐ ***O en formación***
- [ ] `LC-TEN-06` ⭐ ***Tipo espía***
  - [ ] `LC-TEN-06.1` ⭐ ***Puntaje: 200-1600 dependiendo de la distancia al eliminarlo (200-400-800-1600)***
  - [ ] `LC-TEN-06.2` ⭐ ***Cambia la condición a "¡ESPÍA!" mientras está visible***
  - [ ] `LC-TEN-06.3` ⭐ ***El espía no se sale de la pantalla la primera vez. Primero "rebota" en el borde y luego sí sale***
  - [ ] `LC-TEN-06.4` ⭐ ***Si no se elimina al espía, la condición de alerta cambia a ROJA***

### Bases

- [ ] `LC-BAS-01` Puntaje: base 1500, torres 200
- [ ] `LC-BAS-02` Las bases están quietas en el mundo, con su posición y orientación definidas anteriormente en el config. de nivel
- [ ] `LC-BAS-03` Desplegadas en modo horizontal o vertical (esto marca la dirección de la vulnerabilidad del núcleo)
- [ ] `LC-BAS-04` Conformadas por seis torretas y un "núcleo"
- [ ] `LC-BAS-05` Las torres se abren y disparan pequeñas balas al estar cerca del jugador, a diferentes intervalos
  - [ ] `LC-BAS-05.1` Los enemigos pueden chocar contra estas balas
- [ ] `LC-BAS-06` El núcleo se puede abrir y cerrar. Al abrirse, dispara un enemigo tipo E
  - [ ] `LC-BAS-06.1` Esto depende de la dificultad del nivel. En algunos niveles está siempre abierto y no dispara. En otros se abre y cierra y dispara
- [ ] `LC-BAS-07` Se destruye de dos formas:
  - [ ] `LC-BAS-07.1` Al eliminar las seis torretas
  - [ ] `LC-BAS-07.2` Con un único disparo al núcleo

### ⭐ Ataques en formación

- [ ] `LC-FOR-01` ⭐ ***Cada cierto tiempo aparece un ataque de formación. Aparecen en el minimapa y salen desde una base enemiga. Entre más difícil, más frecuentes son los ataques***
- [ ] `LC-FOR-02` ⭐ ***Todos los ataques en formación son siempre cuatro enemigos de un tipo y su "capitán"***
- [ ] `LC-FOR-03` ⭐ ***Los enemigos de la formación pueden ser de cualquier tipo, excepto el espía***
- [ ] `LC-FOR-04` ⭐ ***Hay cuatro tipos de formación:***
  - [ ] `LC-FOR-04.1` ⭐ ***En línea (formación I, líder en un extremo)***
  - [ ] `LC-FOR-04.2` ⭐ ***En triángulo (formación V, líder en la punta de la V)***
  - [ ] `LC-FOR-04.3` ⭐ ***En X (líder en el centro)***
  - [ ] `LC-FOR-04.4` ⭐ ***En suma (formación +, líder en el centro)***
- [ ] `LC-FOR-05` ⭐ ***La formación siempre va más rápido que el jugador y siempre va directo hacia él***
- [ ] `LC-FOR-06` ⭐ ***Si el jugador mata al "capitán", la formación desaparece y las demás naves "huyen"***
  - [ ] `LC-FOR-06.1` ⭐ ***Puntaje del capitán: 90 puntos***
- [ ] `LC-FOR-07` ⭐ ***Si se elimina toda la formación se ganan 1500 puntos***

## Obstáculos

- [ ] `LC-OBS-01` **Rocas** (10 puntos)
  - [ ] `LC-OBS-01.1` Estáticas
- [ ] `LC-OBS-02` **Minas** (20 puntos)
  - [ ] `LC-OBS-02.1` Estáticas, con luces animadas en los extremos
  - [ ] `LC-OBS-02.2` ¡Las explosiones de las minas son letales!
  - [ ] `LC-OBS-02.3` Para ser claros, mejor hacerlas de otro color
- [ ] `LC-OBS-03` **Rocas indestructibles**
  - [ ] `LC-OBS-03.1` Móviles, en una dirección al azar
  - [ ] `LC-OBS-03.2` ¡Nada las puede destruir!
  - [ ] `LC-OBS-03.3` Destruyen al jugador, enemigos y balas, pero no destruyen bases (rebotan)
- [ ] `LC-OBS-04` Los enemigos pueden chocar contra todos los obstáculos y morir con ellos, así como el jugador
