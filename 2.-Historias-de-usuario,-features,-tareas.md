#### Historias de Usuario

1. Yo como usuario quiero poder jugar simultáneamente con otros jugadores. (US#1)
2. Yo como usuario deseo que cada jugador especifique su nombre. (US#2)
3. Yo como usuario quiero que el juego se realice sobre un tablero. (US#3)

1. Yo como usuario quiero seleccionar una cantidad específica de fichas (letras). (US#4)
2. Yo como usuario quiero poder formar palabras que aparezcan en el diccionario. (US#5)
3. Yo como usuario quiero que las palabras puedan formarse tanto de manera horizontal como vertical y que se puedan cruzar. (US#6)
4. Yo como usuario deseo pulsar un botón para validar la palabra y jugar mi turno. (US#7)
5. Yo como usuario quiero obtener un puntaje por cada palabra, de acuerdo con el valor respectivo y la posición en el tablero de cada letra utilizada. (US#8)
6. Yo como usuario deseo consultar al experto si una palabra no es válida. (US#9)

------

#### Features

1. Crear un servidor para que jueguen varios usuarios. (US#1)
2. Obtener el nombre de cada jugador. (US#1)
3. Crear una cuadrícula de 15x15 casillas.(US#2)
4. Asignar puntaje a cada letra.
5. Crear diccionario de palabras aceptadas.
6. Otorgar 7 fichas aleatoriamente a cada jugador. (US#3)
7. Validar cada palabra formada.
8. Calcular puntaje obtenido por la palabra.
9. Manipular las palabras con listas.
10. Registrar los puntos pertinentes al jugador una vez validado su turno.
11. Crear un botón de consulta que comunique con un experto.

------

#### Distribución de historias de usuario por criticalidad

------

#### Descomposición en tareas

US#1

- Crear un servidor que controle toda la dinámica de juego.
- Crear una aplicación de escritorio que sea el cliente.
- Mostrar una ventana al jugador donde pueda seleccionar la opción de crear un nuevo juego o unirse a uno existente.
- Solicitar la cantidad máxima de jugadores cada vez que se crea un juego nuevo.
- Al crear un nuevo juego se debe generar un código de 6 dígitos, con el fin de que pueda ser compartido con otros usuarios para que se unan al juego.
- Mostrar un error si un jugador trata de unirse a un juego que ya alcanzó su cantidad máxima de personas.
- Utilizar Sockets para la comunicación entre el servidor y el cliente.
- Enviar y recibir la información en formato JSON.

US#2

- Al crear un nuevo juego o al unirse a un juego existente, se debe solicitar el nombre del jugador.
- Obtener y guardar el nombre del jugador.

US#3

- 