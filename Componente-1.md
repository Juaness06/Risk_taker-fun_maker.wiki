## Componente 1

Objetivo: Los algoritmos implementados en este componente servirán para gestionar la inicialización del juego,
así como el desarrollo por turnos del mismo. Este componente se implementará con las siguientes funciones:

* 👾comando: `inicializar`👾

  * 📤Posibles salidas en pantalla📤: 

    * (Juego en curso) El juego ya ha sido inicializado.
    * (Inicialización satisfactoria) El juego se ha inicializado correctamente.

   * 📃Descripción📃: 
     
     * Realiza las operaciones necesarias para inicializar el juego, de acuerdo a las instrucciones
       entregadas. De esta forma, el comando debería preguntar la cantidad de jugadores, para cada jugador su
       nombre o identificador, y luego, por turnos, preguntar a cada jugador en qué territorio desea ubicar sus
       unidades de ejército. En cada turno, el jugador sólo puede indicar un único territorio a ocupar. En este
       comando es clave utilizar una interfaz adecuada de asignación de territorios que sea fácil de seguir para los
       jugadores en pantalla.

* 👾comando: ```turno <id_jugador>```👾

  * 📤Posibles salidas en pantalla📤:

    * (Juego no inicializado) Esta partida no ha sido inicializada correctamente.
    * (Juego terminado) Esta partida ya tuvo un ganador.
    * (Jugador no válido) El jugador <id_jugador> no forma parte de esta partida.
    * (Jugador fuera de turno) No es el turno del jugador <id_jugador>.
    * (Turno terminado correctamente) El turno del jugador <id_jugador> ha terminado.

  * 📃Descripción📃: 

    * Realiza las operaciones descritas dentro del turno de un jugador (obtener nuevas unidades, atacar y fortificar). De esta forma, el 
      comando debería primero informar al jugador cuántas unidades adicionales puede reclamar, para luego preguntarle en cuáles de sus 
      territorios las quiere asignar y en qué cantidad. A continuación, debería preguntar la configuración del ataque, desde cuál territorio y 
      hacia cuál territorio, verificando las condiciones ya descritas. Luego debería informar los valores obtenidos con los
      dados, y la cantidad de unidades que se ganan o pierden. Este proceso se repite hasta que alguno de los dos territorios se quede sin 
      unidades, o hasta que el atacante decida detenerse. Finalmente, el comando debería preguntar al jugador los territorios vecinos que 
      desea seleccionar para la fortificación, así como la cantidad de unidades que se trasladarán de uno al otro. De nuevo, en este comando 
      es clave utilizar una interfaz adecuada que sea fácil de seguir para los jugadores en pantalla.

* 👾comando: `salir`👾

  * 📤posibles salidas en pantalla📤:

    * (No tiene salida por pantalla)

   * 📃Descripción📃: 

     * Termina la ejecución de la aplicación.