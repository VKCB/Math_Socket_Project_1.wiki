Welcome to the Math_Socket_Project_1 wiki!
================================================================================================================
## Introducción
El presente proyecto se trata de un juego de mesa multijugador, este tendrá como escenario principal un tablero en el cual habrán diversas casillas y cada una de estas tiene una función. Existen 3 tipos de casilla: la de reto, túnel y trampa. Las casillas de retos, almacenan diversas preguntas las cuales los jugadores que se encuentran en estas casillas deben de contestar, la casilla de túnel hace que el jugador pueda avanzar de 1-3 posiciones mientras que la función de la casilla de trampa es que el jugador retroceda de 1-3 posiciones.
El juego contará con un dado numerado del 1 al 4, el cual será el encargado de decidir de forma aleatoria cuantas casillas avanzará cada jugador, el primer jugador en llegar al final del tablero será el ganador. 

## Diagrama de Clases 
![](https://github.com/VKCB/Math_Socket_Project_1/blob/b03ca7e1e2182ef3a48620c16e599a3b5273b65b/Diagrama%20de%20clases.jpeg)

## Secciones de Código Importantes 

**Generación de casillas aleatorias**
![](https://github.com/VKCB/Math_Socket_Project_1/blob/main/WhatsApp%20Image%202021-09-27%20at%2011.40.04%20PM.jpeg)
Esta sección de código lo que realiza es la creación de una lista enlazada donde el orden de las casillas es aleatoria, además añade de forma aleatoria tipos distintos de nodos a la lista enlazada. El limite de la cantidad de nodos de la lista está determinado por el tamaño del tablero.


**Método Ramdom**
![](https://github.com/VKCB/Math_Socket_Project_1/blob/aa1a9689c33ceaedd275fa27f6d0a1418bb9eafd/Metodo%20random.jpeg)
El método de añadir ramdom, el cual va a añadir los nodos que recibe