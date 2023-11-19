* [🔷Diagrama de relaciones y dibujo de diseño🔷](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación-&-Dibujo-De-Diseño)

* [🙉Plan de pruebas guardar inicializar🙉](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/🔧Plan-de-pruebas:-comando-inicializar🔧)

* [🙉Plan de pruebas guardar comprimido🙉](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/🔨Plan-de-pruebas:-comando-guardar_comprimido)

* [🙉Plan de pruebas costo conquista🙉](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Plan-De-Prueba-Costo-Conquista)

     * ⌨️**TAD Sistema Apoyo Risk**⌨️: 
          * 🎩**Conjunto mínimo de datos**🎩:
 
            *  partida, apuntador de tipo partida, representa el apuntador que se utilizará para acceder a las operaciones básicas de la clase 
               partida.  

          * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:     
       
              * SistemaApoyo(), esta operación de constructor tiene como función predeterminar una partida como nula.

              * crearPartida(), no retorna nada, esta operación tiene como función crear una partida preguntándole al usuario la cantidad de 
                jugadores y el modo de juego.

              * escojerTerris(Partida *partidaAct), no retorna nada, esta operación tiene como función repartir los territorios con la 
                cantidad de jugadores asignados en crearPartida().

              * repartirTropas(Partida *partidaAct), no retorna nada, esta operación tiene como función repartir la tropas en los territorios 
                previamente repartidos por el usuario.

              * accionesTurno(Partida *partidaAct), no retorna nada, esta operación tiene como función hacer el manejo interno de los turnos 
                de los jugadores que se encuntran en la partida.

              * reanudarPartida(std::string nombreArchivo), no retorna nada, esta operación básica representa la función para el comando 
                `inicializar <nombre_archivo`, a partir de un nombre de archivo recibido por parametro se iniciara una partida con los datos 
                 de este.

             * inicializarTablero(), no retorna nada, esta operación básica tiene como función crear el tablero de juego osea, el grafo 
               completo y crea las conexiones entre los territorios.

             * actTableroInfoActual(), no retorna nada, esta operación básica tiene como función actualizar el tablero de juego con las nuevas 
               conexiones.

             * costoConquista(std::string), no retorna nada, esta operación básica tiene como función, usar el algoritmo de Dijsktra para 
               encontrar la ruta de menor costo entre un territorio propio del usuario y el territorio dado por el usuario.

             * conquistaMasBarata(Partida *partidaAct), no retorna nada, esta operación básica tiene como función hacer ejecutar las 
               funcionalidades del comando `conquista_mas_barata`

   * 📌**TAD Partida**📌: 

     * 🎩 **Conjunto mínimo de datos** 🎩: 

       * estado, cadena de caracteres, representa el estado de la partida.

       * jugadores, cola de objetos de tipo Jugador, representa la información de los jugadores de la partida.

       * continentes, arreglo de apuntadores de tipo continentes, representa la información de continentes y territorios de la partida actual.
 
       * modoDeJuego, carácter, representa el modo de juego de la partida actual.
  
      * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫: 

         * Partida(char, int), esta operación de constructor tiene como función crear la partida.

         * buscaJ(string), retorna un apuntador a Jugador, esta operación tiene como función buscar un jugador cuya referencia la recibe por 
           parámetro como un cadena de caracteres que hace referencia al color del jugador.

         * buscaC(string), retorna un apuntador a a Continente, esta operación tiene como función buscar un continente cuya referencia la 
           recibe por parámetro como un cadena de caracteres que hace referencia al continente.

         * fortificar(), no retorna nada, permite al jugador actual mover tropas de un territorio a otro

         * atacar(), no retorna nada, permite al jugador actual iniciar, llevar acabo y terminar un ataque en busca de conquistar un 
           territorio.

         * guardarPartida(std::string), no retorna nada, esta operación guarda la partida en un archivo de texto plano

         * guardarCompimido(std::string), no retorna nada, esta operación tiene como función guardar la partida en un archivo binario con la 
           codificación de Huffman

         * actualizarMatrizTropas(std::string territorio, int cantidadTropas), esta operación básica tiene actualizar la matriz de adyacencia.

  * 🗺️**TAD Continente**🗺️: 

    * 🎩 **Conjunto mínimo de datos** 🎩: 

        * nombreCont, cadena de caracteres, representa el nombre del continente.

        * territorios, vector de Territorio, representa los territorios del continente.
 
    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

        * Continente(std::string), esta operación de constructor tiene como función asignar los territorios a los continentes.

        * buscaT(std::string), retorna un apuntador a Territorio, esta operación tiene como función buscar un territorio dado por parametro 
          por la cadena de caracteres.

  * 🌐**TAD Territorio**🌐:

     * 🎩 **Conjunto mínimo de datos** 🎩: 

          * nombreTerri, cadena de caracteres, representa el nombre del territorio.
 
          * terriAdy, vector de tipo de cadenas de caracteres, representa en los territorios adyacentes al territorio.
 
          * duenoAct, apuntador de tipo Jugador, representa el nombre del dueño actual del territorio.

          * uniInfanteria, entero, representa la cantidad actual de unidades de infantería en el territorio.

    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

         * Territorio(string), esta operación de constructor tiene como función asignarle un nombre al territorio dado por el parámetro y 
           predeterminar el dueño actual del territorio.

  * 🟡**TAD Jugador**🟡: 

    * 🎩 **Conjunto mínimo de datos** 🎩:
 
       * color, cadena de caracteres, representa el color que identifica al jugador.

       * modoPartida, de tipo carácter, representa el modo de juego en el que se encuentra la partida.

       * ejercito, de tipo entero, representa la cantidad de tropas que tiene el jugador.

       * mision, apuntador de tipo Misiones, representa la misión que el jugador tiene. 
 
    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

       * Jugador(int, char, string), esta operación de constructor representa la asignación de cantidad de ejércitos, el color del jugador, y 
         la asignación de misiones si es que el jugador las tiene.

       * miMision, no retorna nada, esta operación tiene como función asignarle la misión al jugador.

  * 🔮**TAD Misión**🔮:

    * 🎩 **Conjunto mínimo de datos** 🎩:
 
      * completada, de tipo buleano, representa si la misión esta completada.

      * cantTerri, de tipo entero, representa la cantidad de territorios que se deben conquistar.

      * nomTerris, vector de tipo string, representa los nombres de los territorios que se deben conquistar.
 
    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

       * Mision(string), esta operación de constructor representa la creación de las misiones.

   * 🍁**HuffmanNodo**🍁:

      * 🎩**Conjunto mínimo de datos**🎩:

         * dato, de tipo carácter, representa el dato que tendrá el nodo

         * freq, de tipo entero no asignado, representa la frecuencia de los caractres

         * der, apuntador de tipo HuffmanNodo, representa el hijo derecho de un nodo

         * izq, apuntador de tipo HuffmanNodo, representa el hijo izquierdo de un nodo

      * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

        * HuffmanNodo(), esta operación de constructor tiene como función predeterminar los hijos de nodo en nulo

        * HuffmanNodo(char dato, unsigned int freq), esta operación de constructor tiene como función, hacer un nodo con con un dato y una 
          frecuencia

        * obtenerHijoIzq(), retorna un apuntador de tipo HuffmanNodo, esta operación tiene como función, obtener el hijo izquierdo 

        * obtenerHijoDer(), retorna un apuntador de tipo HuffmanNodo, esta operación tiene como función, obtener el hijo derecho

        * fijarHijoDer(HuffmanNodo* der), no retorna nada, esta operación tiene como función fijar el hijo del nodo con 
          el apuntador recibido por parámetro

        * fijarHijoIzq(HuffmanNodo* izq), no retorna nada, esta operación tiene como función fijar el hijo del nodo con 
          el apuntador recibido por parámetro

        * obtenerFreq(), retorna un dato de tipo entero sin asignar, esta operación tiene como función encontrar la frecuencia 

        * obtenerDato(), retorna un dato de tipo caracter, esta operación tiene como función encontrar la frecuencia
    
        * esHoja(), retorna un dato de tipo buleano, esta operación tiene como función verificar si el nodo es una hoja

  * 🌳**HuffmanArbol**🌳:

     * 🎩**Conjunto mínimo de datos**🎩:

        * raiz, apuntador de tipo HuffmanArbol, representa la raíz del árbol

        * codigos, vector de pares de tio caracter y cadena de caracteres, representa el código en binario.
     
        * comparar, estructura, representa la comparación entre los nodos

     * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

        * HuffmanArbol(), esta operación de constructor tiene como función crear el árbol

        * generarArbol(char dato[], long freq[],int size), esta operación de constructor tiene como función crear el árbol
    
        * guardarCodigos(HuffmanNodo *inicio, string str), no retorna nada, esta operación básica tiene como función guardar el código

        * imprimirCodigos(), no retorna nada, esta operación básica tiene como función imprimir el código

        * obtenerCodigo(char caracter), retorna una cadena de caracteres, esta operación básica tiene como función

        * cifrar(std::string sec), retorna una cadena de caracteres, esta operación básica tiene como función transforma de string a binario

        * desCifrar(string cif, long longiSec), retorna una cadena de caracteres, esta operación básica tiene como función, pasar de código 
          bianrio a una cadena de caracteres

        * deCodificar(HuffmanNodo *nodo, char dir, int &cont, string &des), retorna un apuntador de tipo HuffmanNodo, esta operación básica 
          tiene como función hacer el proceso de códificar
        
        * getRaiz(), retorna un apuntador de tipo HuffmanNodo, esta operación básica tiene como función, esta operación básica tiene como 
          función obtener la raiz

  * ❇️**Tablero**❇️:

    * 🎩**Conjunto mínimo de datos**🎩:

      * territorios, vector de tipo T (plantilla), representa los vértices dentro del grafo

      * matriz_dayacencia, multi vector de tipo U (plantilla), representa la matriz de adyacencia donde se podrá ver las conexiones entre los 
        vértice.

    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

      * buscarTerritorio(T territorio), retorna un dato de tipo booleano, esta operación básica tiene como función revisar dentro del vector 
        de territorios si el territorio mandado por parámetro existe dentro del vector.

      * indiceTerritorio(T territorio), retorna in dato de tipo entero, esta operación básica tiene como función retornar el índice en el que 
        esta la ubicado el territorio dentro del vector de territorios.

      * insetarTerritorio(T territorio), retorna un dato de tipo booleano, esta operación básica tiene como función revisar si el territorio 
        se inserto en el vector de territorios y agrandar el tamaño de la matriz de adyacencia

      * InsertarCamino(T territorio, T territorio2, U peso), retorna un dato de tipo booleano, esta operación básica tiene como función 
        asignarle la conexión a los dos territorios con el peso.

      * buscarCamino(T territorio1, T territorio2), retorna un dato de tipo booleano, esta operación básica tiene como función verificar si 
        existe una conexión entre los dos territorios mandados por parámetro

      * valorConexion(T territorio1, T territorio2), retorna un dato de tipo booleano, esta operación básica tiene como función retornar el 
        valor de la conexión entre los dos territorios.

      * prim(T territorio), no retorna nada, representa la ejecución del algoritmo de Prim sobre el territorio mandado por parámetro.

      * dijkstra(T territorio), vector de pares de tipo T (plantilla), representa la ejecución del algoritmo de dijkstra sobre el territorio 
        mandado por parámetro.