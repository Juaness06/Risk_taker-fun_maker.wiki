* 🙊[Plan de pruebas: comando inicializar](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/🔧Plan-de-pruebas:-comando-inicializar🔧)🙊
* 📝[TADs](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/📝Diseño-de-TADs📝)📝
* 🔷[Diagrama de relación](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación)🔷

## **DOCUMENTO DE DISEÑO**

* ⌨️Comando ```salir```⌨️:

  * Para el comando salir su única funcionalidad es salir inmediatamente del programa interrumpiendo cualquier partida que este en juego

* ⌨️Comando ```inicializar```⌨️: 

  * Para el comando inicializar lo primero que hace es preguntar al usuario la cantidad de jugadores mostrando el siguiente mensaje por 
    pantalla: ```Cuantas personas van a jugar? (min 3 - max 6)```. El usuario digita el numero (dato de tipo entero) de jugadores, el programa 
    permitirá únicamente  permitirá recibir un numero entre 3 y 6 como indica en la instrucción por el mensaje por pantalla, de lo contrario, 
    volverá a preguntar al usuario por la cantidad de jugadores.

  * Despues de haber digitado la cantidad de jugadores, el programa preguntara el modo de juego en el se desea jugar, esto lo hará mostrando 
    el siguiente mensaje por pantalla:
 
    👾```Risk, tiene dos formas de jugar:```👾

    👾```Para el modo por Misiones, ingrese la tecla 'm'```👾

    👾```Para el modo Normal, ingrese la tecla 'n'```👾

    👾```Ingrese un modo de juego valido:```👾

    Como la instrucción indica, se debe introducir un carácter ya sea 'n' o 'm', si se introduce cualquier otro carácter o algún dato de otro 
    tipo, el programa volverá a preguntar por un modo de juego.

  * Despues de haber introducido un modo de juego valido, viene la repartición de territorios, el programa empezara preguntado lo siguiente en 
    un mensaje por pantalla: 
   
    👾```Jugador (rojo) es su turno para:```👾

    👾```Elijir uno de los siguientes continetes:```👾

    👾```1. America del Norte```👾

    👾```2. America del Sur```👾

    👾```3. Europa```👾

    👾```4. Africa```👾

    👾```5. Asia```👾

    👾```6. Australia```👾

    👾```Ingrese el numero del continente seleccionado:```👾

     En esta parte, el programa indica a que jugador le toca escoger un territorio, despues pregunta de que continente desea seleccionar un 
     territorio, el jugador actual, en este caso el jugador rojo selecciona cualquiera de las opciones mostradas en pantalla. Despues de 
     seleccionar un continente el programa mostrara los territorios que existen en ese continente mostrando el siguiente mensaje por pantalla:

     👾```Territorios disponibles en America del Norte:```👾

     👾```1. Alaska```👾

     👾```2. Alberta```👾

     👾```3. America Central```👾

     👾```4. Estados Unidos Orientales```👾

     👾```5. Groenlandia```👾

     👾```6. Territorio Noroccidental```👾

     👾```7. Ontario```👾

     👾```8. Quebec```👾

     👾```9. Estados Unidos Occidentales```👾

     👾```Ingrese el numero del territorio seleccionado:```👾

     Una vez nos haya mostrado los territorios del continente seleccionado, el jugador actual debe realizar la misma operación. Sucesivamente 
     el programa seguirá con el siguiente jugador preguntado por los mismos datos.

* ⌨️Comando `turno <id_jugador>`⌨️

  * Para el comando de `turno <id_jugador>` el programa informa al jugador en turno la cantidad de territorios que posee y que tiene 4 tropas 
    adicionales para asignar tropas, como lo muestra en este mensaje por pantalla:

    ```Como actualmente tienes 14 territorios conquistados, vas a recibir: 4 tropas adicionales.```

    ```Del continente: América Del Norte```

    ```Justo ahora tienes en total: 4 tropas disponibles.```

    ```- El territorio: Alaska va a tener 4 +```
   
    El jugador en turno debe digitar un numero mayor igual a 0 y menor que 4, si es igual a 0 el programa seguirá con los otros territorios 
    del jugador en turno. Posteriormente el programa pregunta al usuario en turno si quiere atacar o fortificar, como lo muestra en el 
    siguiente mensaje por pantalla:
    
    `Ya que recibiste tus tropas adicionales y las repartiste en tus territorios`

    `Elije lo que deseas hacer en este turno:`

    `1. Atacar`

    `2. Fortificar`

    `Ingrese el numero de la acción que desea realizar:`

    Si el jugador en turno escoge la opción de atacar se mostraran todos los territorios con sus tropas de los otros jugadores y sucesivamente  
    el programa pregunta desde que territorio se desea atacar y hacia cual territorio se desea atacar. Escogidos los dos territorios el 
    programa preguntara cuantos quiere tirar, tirados los dados se mostrara el siguiente mensaje por pantalla:

    `Cuantos dados quieres tirar? 1`

    `El atacante saco: 6`

    `El defensor saco: 6`

    `El defensor (amarillo) logro resistir el ataque`

    `El territorio Japon ahora tiene 0 tropas`

    `El territorio Congo ahora tiene 1 tropas`
    
   Si los dados coinciden el defensor va a vaganr de lo contrario se le restara una tropa al territorio que se esta atacando
       
 