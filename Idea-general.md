**"BlackJack"**

El proyecto a desarrollar será el juego "BlackJack".

**# Estructuras:**
La primera estructura es una Carta. Esta contiene el número de las cartas (valor), que va desde el 1 (As) hasta el 13, y el símbolo de la carta (palo), cada uno representado por la letra inicial de el nombre del símbolo.

La segunda estructura es una Pila. La pila contiene las cartas que después serán repartidas a cada jugador y al crupier.

La tercera estructura es una lista ligada. Esta lista guardará las cartas repartidas a cada jugador.

La cuarta estructura es otra lista ligada. Esta contiene los datos de cada jugador como el nombre, la apuesta (la cual inicialmente está limitada a 100 créditos), el estado de el jugador (0 si sigue en juego y 1 si perdió), el valor el cual es la suma de todas las cartas que obtuvo hasta antes de perder y la lista de cartas que obtuvo durante el juego.

**# Funcionamiento:**
Comienza preguntando el nombre de el jugador y posteriormente si se agregará otro, hasta que el usuario diga que ya no se ingresará a más jugadores. Comienza el juego y se muestra la lista de jugadores con el crupier al final. Se recorre la lista de jugadores ahora preguntando cuanto, de la cantidad total de créditos que tienen, quieren apostar. Y estos se descuenta de los 100 créditos iniciales que tienen para apostar. 

Después se reparten 2 cartas que salen de la pila a cada jugador y al crupier. Entra en el switch y ahora cada jugador se encuentra con 3 opciones. La primera es doblar apuesta, en esta el jugador solo recibe una carta más y se duplica su apuesta pero solo en caso de que esta no sea mayor que el total de créditos que puede usar. La segunda es pedir cartas, en esta puede pedir cartas hasta que quiera o hasta que se pase de 21 y pierda. La tercera es plantarse, en esta no pide ninguna carta y la suma total de sus cartas será la suma de las primeras 2 cartas que se le repartieron al inicio. A final el crupier también tiene la opción de pedir más cartas si el valor de sus cartas es <=16 si es >=17 entonces se planta. *En todas las decisiones si el jugador obtiene 2 o más Ases se le pregunta si quiere darles valor de 1 u 11*.

Al final para pagar las apuestas se evalúa quien se pasó de 21. Si el crupier perdió y el jugador ganó entonces el jugador tiene el doble de la cantidad que apostó al inicio. Si el jugador y el crupier siguen en juego entonces se evalúa quien consiguió una suma mayor. En caso de Blackjack se paga el 1.5 de la apuesta original más la misma cantidad de la apuesta inicial.

Al ser un Blackjack simple el juego se termina en una ronda.