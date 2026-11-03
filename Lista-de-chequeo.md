Esta es una lista posible de elementos para "hacer check", para que ustedes tengan una guía del funcionamiento del juego. Se ve como una lista larga, pero se espera que sea bien específica y desglosada para que tengan una idea de qué es lo que les falta para tener un juego completo.

> ⭐ **Nota:** todos los elementos marcados con ⭐ (en negrita + itálica) son los **bonos**.

## Estructura general

- [ ] El juego debe ser implementado únicamente utilizando Pygame + Esper
  - [ ] Solamente se permiten API externos para cargar archivos JSON
  - [ ] Traten de no abusar de las librerías de Python. Limítense a lo básico
- [ ] Deben utilizar la arquitectura ECS utilizando Esper
- [ ] Debe tener al menos 10 niveles individuales antes de lograr la victoria
- [ ] Implementen un modo "trampa" para que sea fácil observar el juego
- [ ] ⭐ ***Diseño de un nivel "jefe"***
  - [ ] Esto implica el diseño de un personaje "jefe" y un mundo jefe
- [ ] Todas las definiciones de nivel, jugador, enemigos, recursos, etc. deben estar definidas en algún archivo externo (JSON, XML, CSV, binario, etc.)

## Flujo de escenas

- [ ] ⭐ ***Intro animado***
  - [ ] Al iniciar el juego. Se debe poder saltar al presionar un botón
- [ ] Escena de título
  - [ ] Selección de niveles
  - [ ] Opción para seleccionar los créditos (o mostrarlos en el título)
  - [ ] Opción para ver las instrucciones (o esperar y salen)
- [ ] ⭐ ***Modo atractor + instrucciones***
  - [ ] El modo atractor se ejecuta solo después de un tiempo sin hacer nada
  - [ ] Debe contener el modo atractor seguido de las instrucciones
  - [ ] Se debe poder interrumpir el modo atractor en cualquier momento
- [ ] Escenas de niveles (al menos 10 niveles)
  - [ ] ⭐ ***"Cutscene" al comenzar el juego***
    - [ ] Animación sencilla, ver el juego para darse una idea
  - [ ] Al iniciar, texto y sonido de "BLAST OFF!" o similar. No se puede mover el jugador en este momento
  - [ ] Se debe poder pausar el juego
    - [ ] Al pausar el juego, los enemigos y el jugador desaparecen
    - [ ] Las estrellas permanecen brillando pero quietas
    - [ ] Las imágenes del minimapa desaparecen
    - [ ] Aparece un texto que diga "JUEGO PAUSADO" o algo parecido
    - [ ] Se puede acceder al mismo menú de opciones de la escena de título
  - [ ] Se pasa de nivel al eliminar todas las bases del mismo
- [ ] Escena de victoria al terminar todos los niveles (i.e. nivel 10 o nivel jefe → victoria)
  - [ ] Pasa a la escena de título al presionar un botón
  - [ ] Muestra cuántas vidas y continuaciones se usaron
- [ ] Escena de derrota al perder todas las vidas
  - [ ] Tiene una opción de "continuar" en el mismo nivel en que se encuentra, con un tiempo máximo de 5 segundos para aceptar. Si no se acepta, se devuelve a la escena de título
  - [ ] Continuar significa recuperar todas las vidas y perder todo el puntaje
- [ ] ⭐ ***Escena de felicitación de puntaje máximo***
  - [ ] En victoria o derrota, si se supera el puntaje máximo, sale esta escena de celebración
- [ ] ⭐ ***Modo editor***
  - [ ] Presionar un botón en gameplay para entrar y salir de "modo editor"
  - [ ] Se pueden cargar y guardar niveles
  - [ ] Se pueden colocar las bases enemigas del juego (rotadas o no) y definir el punto de partida del jugador
  - [ ] Se definen otras opciones que consideren relevantes (e.g. dificultad, música de fondo, si recibe la habilidad especial o no, etc.)

## General

### Colisiones

- [ ] Se deben usar colisiones rectangulares tipo AABB
- [ ] Se debe usar un componente tipo HitBox para tener colisiones aparte
- [ ] Si los enemigos chocan entre ellos o contra una base, "rebotan"
- [ ] Si los enemigos o balas enemigas chocan con el jugador, mueren ellos y el jugador también
- [ ] Toda colisión provoca una explosión, con la excepción del jugador, que provoca varias
- [ ] Las explosiones de los enemigos conservan la velocidad del enemigo

### Estrellas

- [ ] Generadas al azar en todas las escenas, con colores al azar
- [ ] Las estrellas brillan lentamente con transparencia de 0 a 255, a una velocidad fija pero a diferentes tiempos
- [ ] Efecto paralaje (parallax): las estrellas se mueven a una velocidad diferente, más despacio que los elementos del frente
- [ ] En los menús diferentes al juego, las estrellas van de arriba hacia abajo

### Cámara

- [ ] Debe existir una "cámara" que siga al jugador en el mundo
- [ ] Todos los elementos dependen del posicionamiento de la cámara
- [ ] La interfaz NO depende de la cámara. Deben encontrar un modo de distinguir entre los dos elementos

## Interfaz

### Puntaje

- [ ] Texto de HI-SCORE. Comienza por defecto en 20.000 puntos
- [ ] 1UP marca el puntaje del jugador
- [ ] Si supera el HI-SCORE, se actualiza al mismo tiempo

### Minimapa

- [ ] Muestra tres cosas: el jugador, las bases enemigas y los ataques especiales de formación
- [ ] El mundo se repite en dos dimensiones: llegar a un lado hace que se vaya al otro extremo del minimapa

### Condición de alerta

El juego tiene tres niveles de alerta en cada nuevo nivel.

- [ ] Si no se está jugando, está en VERDE por defecto
- [ ] **VERDE:** no salen enemigos. Todos los niveles comienzan en VERDE. Después de un tiempo corto pasa a AMARILLO
- [ ] **AMARILLO:** salen enemigos dependiendo de la dificultad del nivel. Salen enemigos en formación cada cierto tiempo. Destruir una base hace pasar temporalmente a VERDE
- [ ] **ROJO:**
  - [ ] Si el nivel se demora mucho tiempo en terminar
  - [ ] ⭐ ***Si un espía no se elimina antes de desaparecer de la pantalla***
  - [ ] Salen enemigos todo el tiempo sin piedad. No se puede bajar de ROJO
  - [ ] Los enemigos se mueven más o menos al doble de velocidad y salen al doble del ritmo del nivel actual
  - [ ] Recuerden probar esto bien para que no sea demasiado difícil
- [ ] Cada paso de alerta viene con un sonido

### Vidas

- [ ] El jugador tiene cuatro vidas (cero vidas se considera una vida)
- [ ] Se obtiene una vida extra:
  - [ ] A los 50.000 puntos
  - [ ] A los 100.000 puntos
  - [ ] Cada 100.000 puntos (200.000, 300.000, 400.000, etc.)
- [ ] Si supera el máximo número de vidas visibles (cuatro), sale un número mostrando el total en la esquina inferior derecha de las vidas

### Ronda (nivel)

- [ ] Texto que marca en qué ronda/nivel se encuentra el jugador. Si no se está jugando, por defecto el número es 1

## Jugador

- [ ] Movimiento automático, con aceleración lenta al comenzar el nivel
- [ ] Selección de dirección con flechas
- [ ] Disparo de DOS balas, una hacia adelante del jugador y otra hacia atrás, con la tecla Z
- [ ] Con la primera habilidad especial se pueden disparar tres balas de frente
- [ ] Las balas desaparecen al salir de la pantalla

### Habilidad especial (tres balas disparando al frente)

- [ ] El jugador debe tener una habilidad especial
  - [ ] En el juego original, recibe la posibilidad de disparar tres balas hacia adelante
  - [ ] Esto se define por nivel: si tiene la habilidad especial o no
  - [ ] Al principio del nivel sale un mensaje marcando la habilidad especial

### ⭐ Segunda habilidad especial (naturaleza definida por ustedes)

- [ ] ⭐ ***NO ES UNA HABILIDAD AGRESIVA ESTÁNDAR (e.g. NO "mata naves")***
- [ ] ⭐ ***Debe estar definida en configuración***
- [ ] ⭐ ***Se activa con la tecla X***
- [ ] ⭐ ***Debe tener un límite/cooldown/número limitado de usos***
- [ ] ⭐ ***Definida por un ítem que se consigue en el mundo. El ítem se ve en el minimapa cuando aparece, y su probabilidad de aparecer cada cierto tiempo se define por nivel***

### ⭐ Juego con control (i.e. gamepad)

- [ ] ⭐ ***Se puede cambiar entre teclado y gamepad sin problema***

## Enemigos

- [ ] Los enemigos salen al azar desde todas las direcciones. Aumentan dependiendo de la dificultad
- [ ] Los enemigos tienen comportamiento de IA con "steering behaviours"
  - [ ] Dependiendo de la dificultad, se aproximan más al jugador o se desvían más
  - [ ] Su velocidad siempre es un poco mayor que la del jugador

### Tipos de enemigos

- [ ] **Tipo I** (50 puntos): persiguen y se van después de un rato
- [ ] **Tipo P** (60 puntos): persiguen pero rápidamente se vuelven aleatorios
- [ ] **Tipo E** (70 puntos): van derecho, rápido, y no se desvían
- [ ] Salen del núcleo de las bases cuando están abiertas (se abren y cierran)
- [ ] ⭐ ***O en formación***
- [ ] ⭐ ***Tipo espía***
  - [ ] ⭐ ***Puntaje: 200-1600 dependiendo de la distancia al eliminarlo (200-400-800-1600)***
  - [ ] ⭐ ***Cambia la condición a "¡ESPÍA!" mientras está visible***
  - [ ] ⭐ ***El espía no se sale de la pantalla la primera vez. Primero "rebota" en el borde y luego sí sale***
  - [ ] ⭐ ***Si no se elimina al espía, la condición de alerta cambia a ROJA***

### Bases

- [ ] Puntaje: base 1500, torres 200
- [ ] Las bases están quietas en el mundo, con su posición y orientación definidas anteriormente en el config. de nivel
- [ ] Desplegadas en modo horizontal o vertical (esto marca la dirección de la vulnerabilidad del núcleo)
- [ ] Conformadas por seis torretas y un "núcleo"
- [ ] Las torres se abren y disparan pequeñas balas al estar cerca del jugador, a diferentes intervalos
  - [ ] Los enemigos pueden chocar contra estas balas
- [ ] El núcleo se puede abrir y cerrar. Al abrirse, dispara un enemigo tipo E
  - [ ] Esto depende de la dificultad del nivel. En algunos niveles está siempre abierto y no dispara. En otros se abre y cierra y dispara
- [ ] Se destruye de dos formas:
  - [ ] Al eliminar las seis torretas
  - [ ] Con un único disparo al núcleo

### ⭐ Ataques en formación

- [ ] ⭐ ***Cada cierto tiempo aparece un ataque de formación. Aparecen en el minimapa y salen desde una base enemiga. Entre más difícil, más frecuentes son los ataques***
- [ ] ⭐ ***Todos los ataques en formación son siempre cuatro enemigos de un tipo y su "capitán"***
- [ ] ⭐ ***Los enemigos de la formación pueden ser de cualquier tipo, excepto el espía***
- [ ] ⭐ ***Hay cuatro tipos de formación:***
  - [ ] ⭐ ***En línea (formación I, líder en un extremo)***
  - [ ] ⭐ ***En triángulo (formación V, líder en la punta de la V)***
  - [ ] ⭐ ***En X (líder en el centro)***
  - [ ] ⭐ ***En suma (formación +, líder en el centro)***
- [ ] ⭐ ***La formación siempre va más rápido que el jugador y siempre va directo hacia él***
- [ ] ⭐ ***Si el jugador mata al "capitán", la formación desaparece y las demás naves "huyen"***
  - [ ] ⭐ ***Puntaje del capitán: 90 puntos***
- [ ] ⭐ ***Si se elimina toda la formación se ganan 1500 puntos***

## Obstáculos

- [ ] **Rocas** (10 puntos)
  - [ ] Estáticas
- [ ] **Minas** (20 puntos)
  - [ ] Estáticas, con luces animadas en los extremos
  - [ ] ¡Las explosiones de las minas son letales!
  - [ ] Para ser claros, mejor hacerlas de otro color
- [ ] **Rocas indestructibles**
  - [ ] Móviles, en una dirección al azar
  - [ ] ¡Nada las puede destruir!
  - [ ] Destruyen al jugador, enemigos y balas, pero no destruyen bases (rebotan)
- [ ] Los enemigos pueden chocar contra todos los obstáculos y morir con ellos, así como el jugador
