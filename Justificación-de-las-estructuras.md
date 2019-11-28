JUSTIFICACIÓN DEL USO DE LAS ESTRUCTURAS

Lista: Las listas constituyen una estructura flexible en particular, porque pueden crecer y acotarse según se requiera; los elementos son accesibles y se pueden insertar y suprimir en cualquier posición de la lista. Dado que el juego se define con una sola ronda se usó una lista ligada para guardar los datos del jugador como lo son el nombre, la apuesta, el estado, el valor y la lista de cartas de cada uno de los participantes. También se utilizó otra lista ligada para guardar cada una de las cartas repartidas al jugador ya que era la forma más fácil de almacenarlas y acceder a ellas cuando se requirió.

Pila: Una de las funciones a utilizar es el repartir las cartas de la baraja a cada uno de los participantes y esta función se comporta como una pila dado que toma la carta que esta es la parte de arriba, la pila es una estructura de datos en la que todas las inserciones y supresiones tienen lugar en un extremo denominado tope. 

Colas: Una cola es una estructura la cual funciona como lo hace una fila en diversos lugares que ofrecen servicios a los usuarios, donde los primeros en llegar son los primeros en ser atendidos. En este juego se pudo utilizar una cola para los turnos de los jugadores pero se descarta por el hecho de que al ser "atendidos" tendrían que ser eliminados y eso no es posible a menos que el jugador obtenga un Game Over sumando más de 21 con sus cartas. Por lo que esta estructura se descartó de las posibles a usar.

Árboles: El árbol es una estructura muy útil para la toma de decisión, la búsqueda de datos, realizar recorridos, entre otros. No es una estructura útil en el juego ya que ninguna de sus características fue necesaria en la programación de este.

Tablas Hash: No es una estructura que nos ayude para la implementación de el juego ya que sirve solo para dispersión de datos y búsqueda, además de que no se puede utilizar la función mostrar y esta fue necesaria en el juego.

