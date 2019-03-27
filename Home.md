## **Proyecto I Scrabble**

#### Descripción del problema

Scrabble es un juego de mesa en el cual cada jugador intenta ganar más puntos mediante la construcción de palabras sobre un tablero de 15x15 casillas. Las palabras pueden formarse horizontal o verticalmente y se pueden cruzar siempre y cuando aparezcan en el diccionario estándar.

El juego se realiza entre 2, 3 o 4 jugadores. Cada jugador recibe 7 fichas de juego aleatoriamente. Las letras se encuentran numeradas con su respectivo valor, obteniéndose por cada palabra formada una puntuación que depende tanto del valor de las letras empleadas como de la posición de dichas letras dentro del tablero.

En total hay 100 fichas, 98 marcadas con letras y dos en blanco (sin puntos, actúan como comodines usándose para reemplazar letras). Según su frecuencia de aparición, las letras tienen más o menos puntos, siempre las de mayor frecuencia valen menos.

Este es un juego multijugador y cliente-servidor. El servidor lleva el control de la puntuación de los jugadores y del estado actual del tablero y tiene un diccionario de palabras para validar que las palabras propuestas por los jugadores sean correctas.

El juego se acaba cuando las fichas se hayan agotado y un jugador se quede sin fichas, en ese momento se procede a contar los puntos totales de cada jugador, el jugador con mayor cantidad de puntos será el ganador.
