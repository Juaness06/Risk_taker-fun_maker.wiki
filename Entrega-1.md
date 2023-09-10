* Diseño de TADs:

* [Diagrama de relaciones]()

* [Dibujo de diagramación]()

       * Sistema Apoyo Risk: 

            * Conjunto mínimo de datos: 

              * partidas, lista de Partida, representa la información de todas las partidas iniciadas y guardadas en el sistema de apoyo.  

            * Comportamiento (operaciones) del objeto C                 

              * rearPartida(), Inicia una nueva partida con la lista de jugadores, continentes y modo de juego especificados. 

                * Llama al constructor de partida (cantJ, listavacia de jugadores,  

              * CargarPartida(idPartida), Carga y retorna el estado de una partida guardada previamente. 

       * Partida: 

            * Conjunto mínimo de datos: 

              * idPartida, cadena de caracteres, representa el identificador de la partida numero de 4 dígitos  

              * jugadores, lista de Jugador, representa la información de jugadores, misiones y tarjetas de la partida actual. 

              * continentes, arreglo de Continente, representa la información de continentes y territorios de la partida actual. 

              * modoDeJuego, carácter, representa el modo de juego de la partida actual  

                 * M → Modo de juego tipo misión (debe cumplir con sus misiones para ganar) 

                 * N → Modo de juego tipo normal (debe conquistar todos los territorios para ganar) 

            * Comportamiento (operaciones) del objeto 

              * ObtenerJugadores(), retorna el conjunto de jugadores de la partida actual  

              * ObtenerContinentes(), retorna el conjunto de continentes de la partida actual 

       * Continente: 

            * Conjunto mínimo de datos: 

              * nombreCont, cadena de caracteres, representa el nombre del continente  

                * (se utiliza como identificador del continente, no hay continentes con el mismo nombre) 

              * territorios, arreglo de Territorio, representa los territorios del continente. 

            * Comportamiento (operaciones) del objeto 

              * A 

              * B 

              * C 

       * Territorio: 

            * Conjunto mínimo de datos: 

              * nombreTerri, cadena de caracteres, representa el nombre del territorio 

                 * (se utiliza como identificador del territorio, no hay territorios con el mismo nombre) 

              * terriAdy, arreglo de cadenas de caracteres, representa en los territorios adyacentes al territorio. 

              * duenoAct, cadena de caracteres, representa el nombre del dueño actual del territorio 

              * uniInfanteria, entero, representa la cantidad actual de unidades de infantería en el territorio. 

            * Comportamiento (operaciones) del objeto 

              * A 

              * B 

              * C 

       * Jugador: 

            * Conjunto mínimo de datos: 

              * color, cadena de caracteres, representa el color que identifica al jugador 

              * ejercito, arreglo de enteros, representa las unidades de cada tipo de ejercito 

                 * [0] infantería 

                 * [1] caballería 

                 * [2] artillería 

              * tarjetas, lista de Tarjeta, representa el conjunto de tarjetas del jugador 

              * misiones, lista de misiones, representa el conjunto de misiones del jugador 

            * Comportamiento (operaciones) del objeto 

              * AgregarJugador(jugador), agrega un jugador a la partida 

              * B 

              * C 

       * Tarjeta 

            * Conjunto mínimo de datos: 

              * tipoTar, cadena de caracteres, representa el tipo de tarjeta 

              * tipoEjer, cadena de caracteres, representa el tipo de ejército de la tarjeta 

                 * infantería 

                 * caballería 

                 * artillería 

              * terriTar, cadena de caracteres, representa el territorio de la tarjeta 

              * nombre 

            * Comportamiento (operaciones) del objeto 

              * A 

              * B 

              * C 

       * Misión:

           * Conjunto mínimo de datos: 

              * cantTerri, entero, representa la cantidad de territorios que necesita conquistar para ganar el juego 

              * uniEjer, entero positivo, representa la unidad de ejército que necesita en cada territorio para ganar el jugo 

              * nomTerris, arreglo de cadenas de caracteres, representa los nombres de los territorios que debe conquistar el jugador para ganar el 
                juego. 

           * Comportamiento (operaciones) del objeto 

              * A 

              * B 

              * C 