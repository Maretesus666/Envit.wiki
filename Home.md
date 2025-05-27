Propuesta de tema 
Programación sobre redes 
Tema:Juego de truco 2D

Fecha: 20/04/24 
Integrantes del grupo: 
Francisco Colombo 
Facundo Bellini
Profesor:Pablo Jasinski 




Tabla de Contenidos
1 INTRODUCCIÓN 
1.1	Objetivo	
1.2	Alcance	
2 TEMAS A INVESTIGAR
3 DESCRIPCIÓN DE LA PROPUESTA	
2.1	Tácticas de trabajo	
2.2	Gráficos o bocetos ilustrativos	
2.3	Otros aspectos a tener en cuenta	
4 MULTIJUGADOR
5 APORTES	
6 APROBACIÓN

introducción
Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de truco en 2D para PC, inspirado en el estilo y mecánicas del Balatro y Tic Card Toe. Se busca lograr una mezcla entre los dos en la cual uno pueda jugar contra otras personas al truco.
Se desea lograr que, al finalizar el proyecto, se cumplan todos los objetivos propuestos, resultando en un videojuego en red funcional y atractivo. Este proyecto nos permitirá aplicar de manera práctica los conocimientos de programación vistos en la materia, desarrollo en red y diseño de juegos, fomentando tanto la creatividad como las habilidades técnicas.

 

 

Alcance
El alcance del proyecto "Envit" se desarrolla de la siguiente manera:
Alcance Deseable:
El proyecto idealmente incluirá además de el juego normal de truco, los sistemas de puntuación del envido y modificadores y/o objetos los cuales podrán ser utilizados dentro del juego, los cuales se dan a elección cada cierta cantidad de rondas y pueden cambiar el curso de la partida.
Alcance Mínimo:
En caso de no alcanzar el alcance deseable completo, se implementará como mínimo un juego de truco normal y corriente el cual se podrá jugar de forma multijugador contra otras personas se incluirá la jerarquía de cartas, rondas, sistema de puntos, truco, retruco y vale cuatro. 
Temas a investigar

Assets para su Utilización en el Proyecto
Gráficos y Sprites: Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al estilo visual del juego.
Animaciones: Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.

Música y Efectos Sonoros
Bancos de Sonido: Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.

Gestión del Proyecto
Control de versiones: Aprender a usar sistemas de control de versiones como Git para gestionar el código fuente del proyecto.

Lógica del Juego y Reglas del Truco
Reglas regionales del Truco.
Flujo de una ronda: repartir, truco, cartas, puntos.
Lógica de turnos, jerarquía de cartas (espada, basto, etc.).
Evaluación de manos (quién gana, empates, etc.).

Interfaz Gráfica (GUI)
Diseño de la mesa, animaciones simples, interacción con cartas.
Ventanas emergentes para declarar Truco, Retruco, etc.

Multijugador Online
transmisión de datos mediante protocolo UDP, TCP.

Lógica de Baraja Española
Generación de baraja española (40 cartas sin 8 ni 9).
Mezcla, reparto aleatorio, control de cartas jugadas.
Evaluación de combinaciones (valores jerárquicos del Truco).


Descripción de la propuesta

Vista y Aspecto Gráfico:
En la implementación gráfica, se tiene pensado un estilo de arte similar al de balatro, el cual es pixel art sencillo, pero manteniendo diseños tradicionales argentinos (ej: el tres de basto al principio).
La “cámara” tendrá vista cenital osea, que  el juego se va a ver desde arriba hacia abajo.

Controles del Juego e interacción: 
Controles: Para los controles del juego, solo el mouse se utiliza para interactuar con cartas, objetos,  para cantar truco y todos las demás interacciones. 
interacción:Se muestran tres cartas en la mano de las cuales se selecciona una y se juega, a los costados hay botones para cantar truco, retruco,etc, en el momento adecuado y por último, también los objetos se utilizan con el ratón.
Objetos,mecánicas y truco: 
Objetos: Los cuales son inspirados en los “jockers” del balatro pero su utilización es similar a la del Tic Card Toe, en la cual algunos de estos objetos tendrán habilidades o efectos pasivos y activos, los cuales se activan mediante cierta condición o por acción del jugador. Algunos ejemplos de estos objetos son: 
¿Qué miras bobo?: al activarse puedes ver una carta de el otro jugador. 3 manos de cooldown
Cartas Marcadas: deja una marca visible en una carta del otro jugador por el resto de la partida que cualquier jugador puede ver siempre. Solo se utiliza una vez.
	Palo borracho: convierte todos los 1 a 4 y todos los 4 a 1 de su respectivo palo. Pasiva.
	Tablas
	Escaleras: haces que una carta sea 1 rango más alto ej:  2 copas→ 3 copas. 3 manos de cooldown
	Vale cinco: permite cantar vale 5 después del vale 4.


imagen de ejemplo, disposición de HUD no finales.


Multijugador
Descripción General
La funcionalidad multijugador en "Envit" permite a dos jugadores enfrentarse en una partida de Truco en línea. La partida se desarrolla en tiempo real, sin límite de tiempo para cada jugada, lo que permite un ritmo más relajado y adaptable a los jugadores.
Desarrollo de la partida:
Antes de la primera partida puedes elegir diferentes objetos para empezar, luego, el anfitrión de la sala multijugador empieza como mano, el cual tira las cartas primero y gana en caso de empate, exceptuando que haya algún objeto en juego que defina el empate.
Cada cierta cantidad de rondas se van a dar a elegir más objetos y se juega a 15 puntos, los cantos son los mismos que en el truco original y dan los mismos puntos.
Aportes 
El desarrollo del proyecto "Envit" aportará varias características y mejoras que aportaran a la cultura argentina y lo convierten en juego excepcional.

1. Simulación de Reglas Tradicionales
Reproduce las reglas del Truco de forma precisa:
Sistemas de puntos y manos.

2. Estética y Ambientación
Diseño visual que evoque la cultura del Truco:
Mesas de truco en bares, clubes o casas rurales.
Mates, empanadas, vino, radio de fondo y ambientación sonora típica.
Cartas de la baraja española.


