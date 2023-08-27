# RISK
Hecho por Hermann Hernández y Juan Esteban Granada

_**El programa de este proyecto esta destinado a compilarse y ejecutarse en una terminal Linux**_

Comando de compilación y encadenación (escribir en la terminal):

```
g++ -std=c++11 -o risk ImplemenTAD.cxx main.cpp
```
Comando de ejecución (escribir en la terminal):
```
./risk_ejec
```
1. Introducción:

   * En este documento se presenta una descripción completa del proyecto de implementación del juego de mesa "Risk" utilizando programación. El objetivo 
     principal del proyecto es desarrollar una versión digital del juego que permita a los usuarios disfrutar de la experiencia del juego de mesa "Risk" 
     en una plataforma virtual. El juego contará con características esenciales como la creación y gestión de ejércitos, la conquista de territorios y la 
     estrategia global.
   
2. Marco Teórico

   * En este apartado, se explorarán los conceptos fundamentales y teorías relevantes para comprender la base del juego de mesa "Risk" y su 
     implementación en un entorno de programación.

   * Comandos:

     * Es una instrucción textual que se ingresa para comunicarse con el sistema operativo y ejecutar diversas acciones, como ejecutar programas, 
       manipular archivos o realizar tareas específicas.

   * Funcionalidad:

     * Se refiere a la capacidad de un sistema, programa o dispositivo para realizar tareas o acciones específicas de manera efectiva y con un propósito 
       definido. 
    
   * Juego de Mesa "Risk":

     * "Risk" es un juego de estrategia de conquista territorial diseñado por Albert Lamorisse en 1957. El juego se juega en un tablero dividido en 
        regiones y continentes, y los jugadores toman el papel de líderes militares que compiten por la conquista global. Los jugadores despliegan 
        tropas, atacan a sus oponentes y se enfrentan a decisiones estratégicas para lograr el objetivo final: dominar el mundo.

   * Elementos del Juego:
     
      * Territorios:

          * El tablero de juego se compone de territorios interconectados. Cada territorio puede ser controlado por un jugador y contiene un número 
            variable de tropas.

      * Ejércitos:

          * Los jugadores tienen ejércitos que utilizan para controlar territorios y lanzar ataques. El número de ejércitos disponibles depende de la 
            cantidad de territorios controlados y el canjeo de cartas de territorio.

      * Fases de Juego:

         * "Risk" consta de tres fases: colocación de ejércitos, ataque y fortificación. En la fase de colocación, los jugadores refuerzan sus 
            territorios con nuevas tropas. La fase de ataque permite a los jugadores conquistar territorios enemigos a través de batallas con dados. La 
            fase de fortificación permite el movimiento de ejércitos entre territorios propios.

      * Cartas de Territorio:

         * Los territorios se asocian con cartas que los jugadores obtienen al conquistar un territorio. Las cartas se pueden canjear por 
           ejércitos adicionales.

      * Continentes:

         * Los territorios están agrupados en continentes, y si un jugador controla todos los territorios de un continente, recibe un bono de ejércitos 
           en la fase de colocación.
   
3. Etapas del proyecto

   * Entrega 0: 

       * La entrega inicial corresponderá únicamente a la interfaz de usuario necesaria para interactuar con el sistema. De esta forma, se verificará el 
         indicador de línea del comando, y que el sistema realice la validación de los comandos permitidos y sus parámetros.

   * Entrega 1: 

      * [Componente 1](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Componente-1)  completo y funcional. Esta entrega tendrá una sustentación 
        durante la correspondiente sesión de clase, y se compone de: 
   
      * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas y 
        condiciones para el procedimiento principal y las operaciones auxiliares (comandos). Para la descripción de los TADs utilizados, debe seguirse la 
        plantilla definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general de las 
        operaciones (comandos) principales.

      * Plan de pruebas Para el comando inicializar.

      * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo). 
   * Entrega 2:

     * Completar la funcionalidad que aún no haya sido desarrollada de la primera entrega. Se debe generar un acta de evaluación de la entrega 
       anterior  (incluirla al principio del documento de diseño) que detalle los comentarios textuales (literales) hechos a la entrega y la forma en la 
       que se corrigieron, arreglaron o completaron para la segunda entrega.

     * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas y 
       condiciones para el procedimiento principal y las operaciones auxiliares. Para la descripción de los TADs utilizados, debe seguirse la plantilla 
       definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general de las
       operaciones (comandos) principales.

     * Plan de pruebas. Adjuntar al documento de diseño un plan de pruebas, que siga las pautas vistas en clase, para el comando guardar_comprimido.

     * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo). 

   * Entrega 3:

     * Completar la funcionalidad que aún no haya sido desarrollada de la primera y segunda entregas. Se debe generar un acta de evaluación de la 
       entrega anterior (incluirla al principio del documento de diseño) que detalle los comentarios textuales (literales) hechos a la entrega y la forma 
       en la que se corrigieron, arreglaron o completaron para la tercera entrega.

     * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas y 
       condiciones para el procedimiento principal y las operaciones auxiliares. Para la descripción de los TADs utilizados, debe seguirse la plantilla 
       definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general de las
       operaciones (comandos) principales.

     * Plan de pruebas. Adjuntar al documento de diseño un plan de pruebas, que siga las pautas vistas en clase, para el comando costo_conquista.

     * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo).

4. Desarrollo del proyecto

   * Entrega 0:

      * Se verá un carácter `$` que iniciara la terminal lista para escribir los comandos.

        * La lista de comandos es la siguiente: 

          * El comando `inicializar` tiene la siguiente función: 

            * Realiza las operaciones necesarias para inicializar el juego, de acuerdo a las instrucciones entregadas. De esta forma, el comando debería 
              preguntar la cantidad de jugadores, para cada jugador su nombre o identificador, y luego, por turnos,  preguntar a cada jugador en qué 
              territorio desea ubicar sus  unidades de ejército. En cada turno, el jugador solo puede indicar un único territorio a ocupar. En este 
              comando es clave utilizar una interfaz adecuada de asignación de territorios que sea fácil de seguir para los jugadores en pantalla.

            * Al escribir este comando vamos a ver una salida por pantalla `El juego ya ha sido inicializado` y después nos preguntará la cantidad de 
              jugadores que van a jugar y sucesivamente el programa nos pedirá asignar un nombre o identificador para el jugador, el siguiente paso es la 
              repartición de los territorios, los turnos para escoger los territorios son de acuerdo al nombre o identificador que se digitó en orden. Se 
              desplegará un menú con los continentes y dentro de cada continente hay un menú con los territorios disponibles, se escoge el territorio y 
              este dejará de estar disponible y no se mostrará más adelante en los siguientes turnos.

          * El comando `guardar <nombre_del_archivo>` tiene la siguiente función:

            * El estado actual del juego es guardado en un archivo de texto. El archivo debe contener la cantidad de jugadores, y para cada jugador debe 
              almacenar su nombre, su color de jugador, la cantidad de países que ocupa, el identificador de cada país junto con la cantidad de unidades 
              de ejército en él, la cantidad de tarjetas que posee y el identificador de cada tarjeta. 

            * Al escribir este comando nos mostrará unos posibles mensajes por pantalla:
    
              `Esta partida no ha sido inicializada correctamente` si el juego no se ha inicializado correctamente
    
              `La partida ha sido guardada correctamente` si el comando cumplió su función correctamente
    
              `La partida no ha sido guardada correctamente` si el comando no cumplió su funcionalidad

            * Para esta entrega la funcionalidad del comando no ha sido implementada, los mensajes por pantalla sí son funcionales dentro del código ya 
              que es el objetivo de la entrega

           * El comando `guardar_comprimido <nombre_archivo>` tiene la siguiente función:

              * El estado actual del juego es guardado en un archivo binario (con extensión .bin) con la información comprimida, utilizando la 
                codificación de Huffman.

                `Esta partida no ha sido inicializada correctamente` si el juego no se inicializado correctamente
    
                `La partida ha sido codificada y guardada correctamente` si el comando cumplió su función correctamente
    
                `La partida no ha sido codificada ni guardada correctamente` si el comando no cumplió su funcionalidad

             * Para esta entrega la funcionalidad del comando no ha sido implementada, los mensajes por pantalla sí son funcionales dentro del código ya 
               que es el objetivo de la entrega.

            * El comando  `inicializar <nombre_archivo>` tiene la siguiente función:

              * Inicializa el juego con los datos contenidos en el archivo identificado por <nombre_archivo>.

                `El juego ya ha sido inicializado` si el juego se inicializó correctamente
    
                `“nombre_archivo” no contiene información válida para inicializa el juego.` si cuando leyó el archivo no encontró datos compatibles con 
                  una partida Risk

              * Para esta entrega la funcionalidad del comando no ha sido implementada, los mensajes por pantalla sí son funcionales dentro del código ya 
                que es el objetivo de la entrega.

          * El comando `costo_conquista <territorio>` tiene la siguiente función:

             * El programa debe calcular el costo y la secuencia de territorios a ser conquistados para lograr controlar el territorio dado por el 
               usuario. El territorio desde donde debe atacar debe ser aquel que el jugador tenga controlado más cerca al dado por el jugador. Esta 
               información se analiza desde el punto de vista del jugador que tiene el turno de juego.

               `Esta partida no ha sido inicializada correctamente` Cuando la partida no se ha inicializado
    
               `Esta partida ya tuvo un ganador` Si la partida ya tuvo un ganador
    
               `Para conquistar el territorio <territorio>, debe atacar desde <territorio_1>, pasando por los territorios <territorio_2>, <territorio_3>    
                ,..., <territorio_m>. Debe conquistar <n> unidades de ejército.` Cuando el comando funciono correctamente

            * Para esta entrega la funcionalidad del comando no ha sido implementada, los mensajes por pantalla sí son funcionales dentro del código ya 
              que es el objetivo de la entrega.

          * El comando `conquista_mas_barata` tiene la siguiente función:

            * De todos los territorios posibles, calcular aquel que pueda implicar un menor número de unidades de ejército perdidas. Esta información se 
              analiza desde el punto de vista del jugador que tiene él turno de juego.

              `Esta partida no ha sido inicializada correctamente` Cuando la partida no se ha inicializado
    
              `Esta partida ya tuvo un ganador` Si la partida ya tuvo un ganador
    
              `La conquista más barata es avanzar sobre el territorio <territorio_1> desde el territorio <territorio_2>. Para conquistar el territorio 
               <territorio_1>, debe atacar desde <territorio_2>, pasando por los territorios <territorio_3>, <territorio_4>,..., <territorio_m>. Debe 
               conquistar <n> unidades de ejército.` Cuando el comando funciono correctamente

            * Para esta entrega la funcionalidad del comando no ha sido implementada, los mensajes por pantalla sí son funcionales dentro
              del código ya que es el objetivo de la entrega.

   * Entrega 1:
        
     * Diseño de TADs:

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
