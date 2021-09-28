Welcome to the Math_Socket_Project_1 wiki!
================================================================================================================
## Introducción
El presente proyecto se trata de un juego de mesa multijugador, este tendrá como escenario principal un tablero en el cual habrán diversas casillas y cada una de estas tiene una función. Existen 3 tipos de casilla: la de reto, túnel y trampa. Las casillas de retos, almacenan diversas preguntas las cuales los jugadores que se encuentran en estas casillas deben de contestar, la casilla de túnel hace que el jugador pueda avanzar de 1-3 posiciones mientras que la función de la casilla de trampa es que el jugador retroceda de 1-3 posiciones.
El juego contará con un dado numerado del 1 al 4, el cual será el encargado de decidir de forma aleatoria cuantas casillas avanzará cada jugador, el primer jugador en llegar al final del tablero será el ganador. 

## Diagrama de Clases 


## Secciones de Código Importantes 

**Generacion de casillas aleatorias**
public void add_randomly(LinkedList lista){
        int max_challenge = maxsize/2;
        int max_trampa = maxsize/4;
        int max_tunel = maxsize/4;
        int challenge=0;
        int trampa=0;
        int tunel=0;
        for (int i=0; i<maxsize; i++){
            List<String> types = new ArrayList<>();
            if(challenge<max_challenge){
                types.add("challenge");
            }if(tunel<max_tunel){
                types.add("tunel");
            }if (trampa<max_trampa){
                types.add("trampa");
            }
            String new_type = generate_random_s(types);
            if (new_type == "challenge"){
                lista.add(new_type);
                challenge++;
            }if (new_type == "trampa"){
                lista.add(new_type);
                trampa++;
            }if (new_type == "tunel"){
                lista.add(new_type);
                tunel++;
            }
        }lista.show();
        System.out.println(lista.size);
    }