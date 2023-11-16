# RISK
Hecho por Hermann Hernández y Juan Esteban Granada

‼️_**El programa de este proyecto esta destinado a compilarse y ejecutarse en una terminal Linux**_‼️

⌨️Comando de compilación y encadenación (escribir en la terminal):⌨️

```
g++ -o risk main.cpp
```
⌨️Comando de ejecución (escribir en la terminal):⌨️
```
./risk
```
1. Introducción:

   * En este documento se presenta una descripción completa del proyecto de implementación del juego de mesa "Risk" utilizando programación. 
     El objetivo principal del proyecto es desarrollar una versión digital del juego que permita a los usuarios disfrutar de la experiencia 
     del juego de mesa "Risk" en una plataforma virtual. El juego contará con características esenciales como la creación y gestión de 
     ejércitos, la conquista de territorios y la estrategia global.
   
2. Marco Teórico

   * En este apartado, se explorarán los conceptos fundamentales y teorías relevantes para comprender la base del juego de mesa "Risk" y su 
     implementación en un entorno de programación.

   * ⌨️Comandos⌨️:

     * Es una instrucción textual que se ingresa para comunicarse con el sistema operativo y ejecutar diversas acciones, como ejecutar 
       programas, manipular archivos o realizar tareas específicas.

   * 🎭Funcionalidad🎭:

     * Se refiere a la capacidad de un sistema, programa o dispositivo para realizar tareas o acciones específicas de manera efectiva y con un 
       propósito definido. 
    
   * 🛡️Juego de Mesa "Risk"🛡️:

     * "Risk" es un juego de estrategia de conquista territorial diseñado por Albert Lamorisse en 1957. El juego se juega en un tablero 
        dividido en regiones y continentes, y los jugadores toman el papel de líderes militares que compiten por la conquista global. Los 
        jugadores despliegan tropas, atacan a sus oponentes y se enfrentan a decisiones estratégicas para lograr el objetivo final: dominar el 
        mundo.

   * 🤿Elementos del Juego🤿:
     
      * 🌐Territorios🌐:

          * El tablero de juego se compone de territorios interconectados. Cada territorio puede ser controlado por un jugador y contiene un 
            número variable de tropas.

      * ⚔️Ejércitos⚔️:

          * Los jugadores tienen ejércitos que utilizan para controlar territorios y lanzar ataques. El número de ejércitos disponibles 
            depende de la cantidad de territorios controlados y el canjeo de cartas de territorio.

      * 🔱Fases de Juego🔱:

         * "Risk" consta de tres fases: colocación de ejércitos, ataque y fortificación. En la fase de colocación, los jugadores refuerzan sus 
            territorios con nuevas tropas. La fase de ataque permite a los jugadores conquistar territorios enemigos a través de batallas con 
            dados. La fase de fortificación permite el movimiento de ejércitos entre territorios propios.

      * 🃏Cartas de Territorio🃏:

         * Los territorios se asocian con cartas que los jugadores obtienen al conquistar un territorio. Las cartas se pueden canjear por 
           ejércitos adicionales.

      * 🗺️Continentes🗺️:

         * Los territorios están agrupados en continentes, y si un jugador controla todos los territorios de un continente, recibe un bono de 
           ejércitos en la fase de colocación.
   
3. Etapas del proyecto

   * ✅Entrega 0✅: 

       * La entrega inicial corresponderá únicamente a la interfaz de usuario necesaria para interactuar con el sistema. De esta forma, se 
         verificará el indicador de línea del comando, y que el sistema realice la validación de los comandos permitidos y sus parámetros.

   * ✅Entrega 1✅: 

      * [Componente 1](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Componente-1)  completo y funcional. Esta entrega tendrá una sustentación 
        durante la correspondiente sesión de clase, y se compone de: 
   
      * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas y 
        condiciones para el procedimiento principal y las operaciones auxiliares (comandos). Para la descripción de los TADs utilizados, debe seguirse la 
        plantilla definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general de las 
        operaciones (comandos) principales.

      * Plan de pruebas Para el comando ```inicializar```.

      * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo).

   * ✅Entrega 2✅:

     * [Componentes 1 & 2](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Componente-1-&-2) completos y funcionales. 

     * Completar la funcionalidad que aún no haya sido desarrollada de la primera entrega. Se debe generar un acta de evaluación de la entrega 
       anterior (incluirla al principio del documento de diseño) que detalle los comentarios textuales (literales) hechos a la entrega y la 
       forma en la que se corrigieron, arreglaron o completaron para la segunda entrega.

     * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas 
       condiciones para el procedimiento principal y las operaciones auxiliares. Para la descripción de los TADs utilizados, debe seguirse la 
       plantilla  definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general 
       de las operaciones (comandos) principales.

     * Plan de pruebas. Adjuntar al documento de diseño un plan de pruebas, que siga las pautas vistas en clase, para el comando 
       ```guardar_comprimido```.

     * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo). 

   * ✅Entrega 3✅:

     * [Componentes 1, 2 & 3](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Componente-1,-2-&-3)

     * Completar la funcionalidad que aún no haya sido desarrollada de la primera y segunda entregas. Se debe generar un acta de evaluación de 
       la entrega anterior (incluirla al principio del documento de diseño) que detalle los comentarios textuales (literales) hechos a la 
       entrega y la forma en la que se corrigieron, arreglaron o completaron para la tercera entrega.

     * Documento de diseño. El documento de diseño debe seguir las pautas de ingeniería que usted ya conoce: descripción de entradas, salidas 
       y condiciones para el procedimiento principal y las operaciones auxiliares. Para la descripción de los TADs utilizados, debe seguirse 
       la plantilla definida en clase. Además, se exigirán esquemáticos (diagramas, gráficos, dibujos) que describan el funcionamiento general 
       de las operaciones (comandos) principales.

     * Plan de pruebas. Adjuntar al documento de diseño un plan de pruebas, que siga las pautas vistas en clase, para el comando 
      `costo_conquista`.

     * Código fuente compilable en el compilador gnu-g++ v4.0.0 (mínimo).

4. Desarrollo del proyecto

   * 🕛 [Entrega 0](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Entrega-0) 🕛

   * 🕐 [Entrega 1](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Entrega-1) 🕐
   
   * 🕑 [Entrega 2](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Entrega-2) 🕑

   * 🕑 [Entrega 3](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Entrega-3) 🕑
