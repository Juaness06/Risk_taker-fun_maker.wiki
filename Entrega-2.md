## 🫠Acta de correcciones de la Entrega 1🫠

* 😵 **- Comportamientos del los objetos en la documentación falta** 😵:

   * Este error en la documentación fue arreglado pasando por el diseño del código y documentando las descripciones de cada operación básica 
     que se usa en cada TAD

* 😵 **- Salir no funciona** 😵:

   * Este error fue corregido tras analizar exhaustivamente las partes del código fuente que involucraban los comandos seguidos por el 
     carácter `$`. Tras un gran análisis se encontró la llamada de la función crearPartida() en un lugar que no le correspondía, eliminando 
     este llamado el comando `salir` funciono con completa normalidad.

* 🥴 **+ Ponerle color al texto** 🥴:

   * Esta corrección se hizo en el comando inicializar, se cambio de modo que en la repartición de territorios el programa muestre el jugador 
     que esta en turno con la letra del color respectivo del jugador.

* 😵 **- El comando INICIALIZAR no termina** 😵:

   * Despues de varias prueba y analizar el código varias veces, no se logro determinar la razón del por que, no finalizaba el ciclo de 
     repartición de territorios, hasta que se eliminaron unas líneas de código que estaban comentadas, despues de realizar esta acción el 
     comando funciono con normalidad.

* 😵 **- El comando TURNO no esta** 😵:

   * Por mala organización en los tiempo no se llego a desarrollar la funcionalidad del comando TURNO, sin embargo para la segunda entrega ya 
     quedaron completamente implementadas y funcionales las funciones relacionadas con el comando TURNO, como lo son: accionesTurno(), 
     fortificar() y atacar().

## DOCUMENTO DE DISEÑO

* 🙊[Plan de pruebas: comando guardar_comprimido](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/🔨Plan-de-pruebas:-comando-guardar_comprimido)🙊
* 📝[TADs](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/📝Diseño-de-TADs📝)📝
* 🔷[Diagrama de relación](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación-&-Dibujo-De-DIseño)🔷

* ⌨️Comando `guardar <nombre_archivo`⌨️:

     * El comando guardar <nombre_archivo> tiene como funcionalidad guardar los la información de cada jugador, su color, sus territorios y 
       cuantas tropas en cada uno, para que el comando funcione la partida tiene que estar en estado de "En Curso" de lo contrario el comando 
       no va a funcionar por que no tiene información de los jugadores. Cuando se digita el comando por teclado se mostrara el siguiente 
       mensaje por pantalla.

       `$ guardar partida1`
       `El archivo se creo correctamente`

       `La partida ha sido guardada correctamente`

       Posteriormente se creara un archivo de texto plano que contendrá la información de los jugadores que se vera asi:

       Partida de Risk

       Jugador: azul

       Alberta tiene: 4 tropas

       Groenlandia tiene: 4 tropas

       Quebec tiene: 4 tropas

       Brasil tiene: 4 tropas

       India tiene: 10 tropas

       Kamchatka tiene: 1 tropas

       Siam tiene: 1 tropas

       Yakutsk tiene: 1 tropas

       Egipto tiene: 1 tropas

       Africa del Sur tiene: 1 tropas

       Gran Bretana tiene: 1 tropas

       Escandinavia tiene: 1 tropas

       Europa Occidental tiene: 1 tropas

       Nueva Guinea tiene: 1 tropas



       Jugador: amarillo

       America Central tiene: 6 tropas

       Territorio Noroccidental tiene: 6 tropas

       Estados Unidos Occidentales tiene: 6 tropas

       Peru tiene: 7 tropas

       Afghanistan tiene: 1 tropas

       Irkutsk tiene: 1 tropas

       Medio Oriente tiene: 1 tropas

       Siberia tiene: 1 tropas

       Congo tiene: 1 tropas

       Madagascar tiene: 1 tropas

       Islandia tiene: 1 tropas

       Europa del Sur tiene: 1 tropas

       Australia Oriental tiene: 1 tropas

       Australia Occidental tiene: 1 tropas



       Jugador: rojo

       Alaska tiene: 7 tropas

       Estados Unidos Orientales tiene: 9 tropas

       Ontario tiene: 4 tropas

       Argentina tiene: 13 tropas

       Venezuela tiene: 1 tropas

       China tiene: 1 tropas

       Japon tiene: 1 tropas

       Mongolia tiene: 1 tropas

       Ural tiene: 1 tropas

       Africa Oriental tiene: 1 tropas

       Africa del Norte tiene: 1 tropas

       Europa del Norte tiene: 1 tropas

       Ucrania tiene: 1 tropas

       Indonesia tiene: 1 tropas

* ⌨️Comando `guardar_comprimido <nombre_archivo>`⌨️:

   * El comando `guardar_comprimido <nombre_archivo>` hace la misma función de `guardar <nombre_archivo`, pero esta vez, en vez de guardarlo 
     en un archivo .txt lo guarda en un archivo binario mediante la codificación Huffman, la información guardada dentro de este archivo es la 
     misma que de en el de texto.

* ⌨️Comando `inicializar <nombre_archivo>`⌨️

   * El comando `inicializar <nombre_archivo>` tiene como funcionalidad iniciar una partida con los datos de los jugadores en un archivo .txt, 
     entonces la función para el comando va a tomar un archivo previamente creado y con los datos de este, se crearan los objetos para la 
     partida y se inicializara automáticamente y en la lineal de comandos se mostrara un mensaje en pantalla: `Se ha inicializado la partida 
     exitosamente` y despues en la línea de comando en signo dólar `$`.
