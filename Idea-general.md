**## "BlackJack"**

El proyecto a desarrollar será el juego "BlackJack".

**# Estructura:**
Se usarán inicialmente 2 estructuras de datos.
La primera, consistirá en una pila(la cual será la "baraja"), en la que se irán guardando cada una de las cartas de la baraja utilizando un Random que simulará el "barajeo".

La siguiente estructura será una lista circular(la cual serán los turnos), en el cual se guardarán los datos de cada jugador(nombre/alias, carta jugada, cantidad de cartas y la suma de los valores de cada carta)

**# Funcionamiento:**
El juego empieza preguntando por el número de jugadores en la mesa (4-7), siendo este el número de nodos de la lista; despúes la lista que llevará los turnos realizará el primer recorrido preguntando el nombre o el alias del jugador, en la segunda vuelta de la lista comenzarán los turnos.

La máquina(simulando el crupier) comenzará dandole una carta al jugador 1 y se le preguntará si desea otra carta, en caso de que la suma de las cartas sea <=21 se le preguntará si desea otra carta o desea plantarse. Si la respuesta es otra carta se le dará y se volverá a hacer la suma.Suponiendo que la suma de las cartas es 23 el jugador pierde su turno y su apuesta, y la máquina(el crupier) cambia al siguiente jugador(nodo 2).
En caso de plantarse, la apuesta se deja abierta y vuelve a cambiar de jugador, y así sucesivamente hasta el último jugador. Posterior a esto la máquina jugará su turno, en caso de perder el turno pagará apuesta a los que tengan apuesta abierta, de lo contrario automáticamente recolectará la apuesta de los jugadores plantados.

Al final se preguntará si se quiere jugar otra partida, en caso de que sea un si, se iniciará el proceso de nuevo, guardando la cantidad de dinero ganado. En caso de no querer jugar otra ronda el juego termina.