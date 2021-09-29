Welcome to the Math_Socket_Project_1 wiki!
================================================================================================================
## Introducción
El presente proyecto se trata de un juego de mesa multijugador, este tendrá como escenario principal un tablero en el cual habrán diversas casillas y cada una de estas tiene una función. Existen 3 tipos de casilla: la de reto, túnel y trampa. Las casillas de retos, almacenan diversas preguntas las cuales los jugadores que se encuentran en estas casillas deben de contestar, la casilla de túnel hace que el jugador pueda avanzar de 1-3 posiciones mientras que la función de la casilla de trampa es que el jugador retroceda de 1-3 posiciones.
El juego contará con un dado numerado del 1 al 4, el cual será el encargado de decidir de forma aleatoria cuantas casillas avanzará cada jugador, el primer jugador en llegar al final del tablero será el ganador. 

## Diagrama de Clases 
![](https://github.com/VKCB/Math_Socket_Project_1/blob/b03ca7e1e2182ef3a48620c16e599a3b5273b65b/Diagrama%20de%20clases.jpeg)

## Secciones de Código Importantes 

**Generación de casillas aleatorias**
![](https://github.com/VKCB/Math_Socket_Project_1/blob/0355c3e0fbaab6716ee2a65d28d28b1d0acb963c/LinkedList.jpeg)

Esta sección de código lo que realiza es la creación de una lista enlazada donde el orden de las casillas es aleatoria, además añade de forma aleatoria tipos distintos de nodos a la lista enlazada. El limite de la cantidad de nodos de la lista está determinado por el tamaño del tablero.

El código se basa en que se crea una lista de string, la cual contiene las palabras challenge, tunel y trampa, esta lo que hace es revisar si no se ha alcanzado el limite de casillas de cierto tipo de nodo y si no se ha alcanzado dicho limite se agrega una palabra elegida por el método random y esto se repite hasta que se alcance el limite de la lista que es este caso es de 16. 
En caso de que ya se haya utilizado la mayor cantidad de veces de una palabra, el método ramdon se encarga igualmente de asignar los valores a las casillas siguientes pero ya no tomaría en cuenta la palabra que ya esta en su limite de uso.

**Método Ramdom**
![](https://github.com/VKCB/Math_Socket_Project_1/blob/393c8a89fca5346593cec05012cf1d8b1eb6144d/Random.jpeg)

Su función es recibir una lista de string y a partir de esta escoger de manera aleatoria una palabra ramdon de la lista, la cual será el siguiente nodo en el tablero