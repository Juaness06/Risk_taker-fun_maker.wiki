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

       Jugador: rojo

       Contienente: America Del Norte

       Territorio:Alaska

       Tropas:22

       Contienente: America Del Norte

       Territorio:Estados Unidos Orientales

       Tropas:1

       Contienente: America Del Norte

       Territorio:Ontario

       Tropas:1

       Contienente: America Del Sur

       Territorio:Argentina

       Tropas:1

       Contienente: America Del Sur

       Territorio:Venezuela

       Tropas:1

       Contienente: Asia

       Territorio:China

       Tropas:1

       Contienente: Asia

       Territorio:Japon

       Tropas:1

       Contienente: Asia

       Territorio:Mongolia

       Tropas:1

       Contienente: Asia

       Territorio:Ural

       Tropas:1

       Contienente: Africa

       Territorio:Africa Oriental

       Tropas:1

       Contienente: Africa

       Territorio:Africa del Norte

       Tropas:1

       Contienente: Europa

       Territorio:Europa del Norte

       Tropas:1

       Contienente: Europa

       Territorio:Ucrania

       Tropas:1

       Contienente: Australia

       Territorio:Indonesia

       Tropas:1




       Jugador: azul

       Contienente: America Del Norte

       Territorio:Alberta

       Tropas:22

       Contienente: America Del Norte

       Territorio:Groenlandia

       Tropas:1

       Contienente: America Del Norte

       Territorio:Quebec

       Tropas:1

       Contienente: America Del Sur

       Territorio:Brasil

       Tropas:1

       Contienente: Asia

       Territorio:India

       Tropas:1

       Contienente: Asia

       Territorio:Kamchatka

       Tropas:1

       Contienente: Asia

       Territorio:Siam

       Tropas:1

       Contienente: Asia

       Territorio:Yakutsk

       Tropas:1

       Contienente: Africa

       Territorio:Egipto

       Tropas:1

       Contienente: Africa

       Territorio:Africa del Sur

       Tropas:1

       Contienente: Europa

       Territorio:Gran Bretana

       Tropas:1

       Contienente: Europa

       Territorio:Escandinavia

       Tropas:1

       Contienente: Europa

       Territorio:Europa Occidental

       Tropas:1

       Contienente: Australia

       Territorio:Nueva Guinea

       Tropas:1




       Jugador: amarillo

       Contienente: America Del Norte

       Territorio:America Central

       Tropas:22

       Contienente: America Del Norte

       Territorio:Territorio Noroccidental

       Tropas:1

       Contienente: America Del Norte

       Territorio:Estados Unidos Occidentales

       Tropas:1

       Contienente: America Del Sur

       Territorio:Peru

       Tropas:1

       Contienente: Asia

       Territorio:Afghanistan

       Tropas:1

       Contienente: Asia

       Territorio:Irkutsk

       Tropas:1

       Contienente: Asia

       Territorio:Medio Oriente

       Tropas:1

       Contienente: Asia

       Territorio:Siberia

       Tropas:1

       Contienente: Africa

       Territorio:Congo

       Tropas:1

       Contienente: Africa

       Territorio:Madagascar

       Tropas:1

       Contienente: Europa

       Territorio:Islandia

       Tropas:1

       Contienente: Europa

       Territorio:Europa del Sur

       Tropas:1

       Contienente: Australia

       Territorio:Australia Oriental

       Tropas:1

       Contienente: Australia

       Territorio:Australia Occidental

       Tropas:1

* ⌨️Comando `guardar_comprimido <nombre_archivo>`⌨️:

   * El comando `guardar_comprimido <nombre_archivo>` hace la misma función de `guardar <nombre_archivo`, pero esta vez, en vez de guardarlo 
     en un archivo .txt lo guarda en un archivo binario mediante la codificación Huffman, la información guardada dentro de este archivo es la 
     misma que de en el de texto.

* ⌨️Comando `inicializar <nombre_archivo>`⌨️

   * El comando `inicializar <nombre_archivo>` tiene como funcionalidad iniciar una partida con los datos de los jugadores en un archivo .txt, 
     entonces la función para el comando va a tomar un archivo previamente creado y con los datos de este, se crearan los objetos para la 
     partida y se inicializara automáticamente y en la lineal de comandos se mostrara un mensaje en pantalla: `Se ha inicializado la partida 
     exitosamente` y despues en la línea de comando en signo dólar `$`.
