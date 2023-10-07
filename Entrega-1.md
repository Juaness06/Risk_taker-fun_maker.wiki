# 📝Diseño de TADs📝:

* [🔷Diagrama de relaciones🔷]()

* [🔶Dibujo de diagramación del diseño🔶](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación)

* [🙊Plan de pruebas, inicializar🙊]()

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

  * 🔮TAD Misión🔮:

    * 🎩 **Conjunto mínimo de datos** 🎩:
 
      * completada, de tipo buleano, representa si la misión esta completada.

      * cantTerri, de tipo entero, representa la cantidad de territorios que se deben conquistar.

      * nomTerris, vector de tipo string, representa los nombres de los territorios que se deben conquistar.
 
    * 😵‍💫 **Comportamiento (operaciones básicas)** 😵‍💫:

       * Mision(string), esta operación de constructor representa la creación de las misiones.
   