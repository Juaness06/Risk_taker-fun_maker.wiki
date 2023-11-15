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

## Componente 2

* 👾comando: ```guardar <nombre_archivo>```👾

  * 📤salida en pantalla📤:
    * (Juego no inicializado) Esta partida no ha sido inicializada correctamente.
    * (Comando correcto) La partida ha sido guardada correctamente.
    * (Error al guardar) La partida no ha sido guardada correctamente.

  * 📃Descripción📃: 

    * El estado actual del juego es guardado en un archivo de texto. El archivo debe contener la
     cantidad de jugadores, y para cada jugador debe almacenar su nombre, su color de jugador, la cantidad
     de países que ocupa, el identificador de cada país junto con la cantidad de unidades de ejército en él, la
     cantidad de tarjetas que posee y el identificador de cada tarjeta. Note que este comando guarda un archivo
     de texto plano, sin codificación.

* 👾comando: ```guardar_comprimido <nombre_archivo>```👾

  * 📤salida en pantalla📤:
    * (Juego no inicializado) Esta partida no ha sido inicializada correctamente.
    * (Comando correcto) La partida ha sido codificada y guardada correctamente.
    * (Error al codificar y/o guardar) La partida no ha sido codificada ni guardada correctamente.

  * 📃Descripción📃:
 
    * El estado actual del juego es guardado en un archivo binario (con extensión .bin) con la
      información (la misma que se almacenaría en un archivo de texto normal, ver comando guardar) comprimida,
      utilizando la codificación de Huffman en el formato descrito más arriba.

* 👾comando: ```inicializar <nombre_archivo>```👾

  * 📤Posibles salidas en pantalla📤:
    * (Juego en curso) El juego ya ha sido inicializado.
    * (Archivo vacío o incompleto) “nombre_archivo” no contiene información válida para inicializar el juego.

  * 📃Descripción📃: 
    
    * Inicializa el juego con los datos contenidos en el archivo identificado por ```<nombre_archivo>```.
      El archivo debería contener la información descrita en el comando guardar. El comando debe poder inicializar
      el juego desde un archivo de juego normal (generado por el comando guardar) o un archivo binario
      con los datos comprimidos (generado por el comando guardar_comprimido).

## Componente 3

* 👾comando: `costo_conquista <territorio>`👾

  * 📤Posibles salidas en pantalla📤:
     * (Juego no inicializado) Esta partida no se ha inicializada correctamente.
     * (Juego terminado) Esta partida ya tuvo un ganador
     * (Comando correcto) Para conquistar el territorio <territorio>, debe atacar desde <territorio_1>, pasando por los territorios 
       <territorio_2>, <territorio_3>, ..., <territorio_m>. Debe conquistar <n> unidades de ejército.

  * 📃Descripción📃:

     * El programa debe calcular el costo y la secuencia de territorios a ser conquistados para lograr controlar el territorio dado por el 
       usuario. El territorio desde donde debe atacar debe ser aquel que el jugador tenga controlado más cerca al dado por el jugador. Esta 
       información se analiza desde el punto de vista del jugador que tiene el turno de juego.

* 👾comando: `conquista_mas_barata <territorio>`👾
  
  * 📤Posibles salidas en pantalla📤:
     * (Juego no inicializado) Esta partida no se ha inicializada correctamente.
     * (Juego terminado) Esta partida ya tuvo un ganador
     * (Comando correcto) La conquista más barata es avanzar sobre el territorio <territorio_1> desde el territorio <territorio_2>. Para 
       conquistar el territorio <territorio_1>, debe atacar desde <territorio_2>, pasando por los territorios <territorio_3>,   
      <territorio_4>,..., <territorio_m>. Debe conquistar <n> unidades de ejército.

  * 📃Descripción📃:

     * De todos los territorios posibles, calcular aquel que pueda implicar un menor número de unidades de ejército perdidas. Esta información 
       se analiza desde el punto de vista del jugador que tiene el turno de juego.