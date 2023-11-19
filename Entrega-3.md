## 🫠Acta de correcciones de la Entrega 2🫠

* 😵 **- Plan de pruebas guardar_comprimido** 😵:

   * En la entrega 2 el plan de pruebas quedo incompleto, se mostro una tabla con las columnas de descripción de caso, valores de entrada, 
     resultado esperado y resultado obtenido, en la tabla se mostraron 4 casos para el uso del comando llenando la tabla. Para las 
     correcciones se explico detalladamente para cada caso, por que sucede y un poco de contexto del funcionamiento detrás de la función del 
     comando.

* 😵 **- Diagrama de relación** 😵:

   * En la entrega 2 se adjunto un enlace de wiki en la [Entrega 2](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Entrega-2) que se 
     suponía que tenia que redirigir al diagrama de relación del diseño del proyecto, el diagrama si existía dentro del repositorio, entonces 
     solo se cambio el enlace incorrecto al que si contenía el [diagrama de relación](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación-&-Dibujo-De-DIseño).

* 😵 **- El comando `guardar_comprimido <nombre_archivo>,`** 😵:

   * El comando guardar comprimido tenia un error, el error consistía en que el comando traducía el formato en el que iba a guardar a texto 
     binario (unos y ceros) y lo guardaba en un archivo de extensión .bin , cuando el objetivo del comando era que se guardara en un archivo 
     binario de forma binaria, se corrigió el error de manera que ahora la información guardada en el archivo binario no es legible, lo que 
     indica que si se guarda de manera correcta. Además no se hizo documentación al respecto, lo cual ya se corrigió.

* 😵 **- El comando `inicializar <nombre_archivo>` no esta** 😵:

   * El comando `inicializar <nombre_archivo>` no se entrego en la entrega 2, el comando ya esta corregido para que a partir de la los datos 
   de un archivo de extensión .txt se creen los objetos necesarios y la partida se inicialice correctamente.

## DOCUMENTO DE DISEÑO

* 🙊[Plan de pruebas: comando costo_conquista](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/✂%EF%B8%8FPlan-De-Prueba-Costo-Conquista✂%EF%B8%8F)🙊
* 📝[TADs](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/📝Diseño-de-TADs📝)📝
* 🔷[Diagrama de relación](https://github.com/Juaness06/Risk_taker-fun_maker/wiki/Diagrama-De-Relación-&-Dibujo-De-DIseño)🔷

* ⌨️Comando `costo_conquista <territorio>`⌨️:

     * El comando `costo_conquista <territorio>` tiene como funcionalidad 
       
* ⌨️Comando `conquista_mas_barata`⌨️:

     * El comando `conquista_mas_barata` tiene como funcionalidad encontrar la conquista mas barata posible, esto lo hace viendo primero 
       cuales los los territorios vecinos a los territorios del jugador actual. Esta será la conquista mas barata ya que, si se quiere llegar 
       a un territorio mas lejano de los vecinos aumentara en costo considerablemente. Cuando ejecutamos el comando, este tomara en cuenta los 
       territorios del jugador en turno, si es para el turno rojo, se nos mostrara un mensaje por pantalla que se ve así:

        En el territorio: Alaska, la conquista mas barata es:
 
        Para el territorio "Territorio Noroccidental" con costo de: 1 tropas

        Para el territorio "Kamchatka" con costo de: 1 tropas


        En el territorio: Estados Unidos Orientales, la conquista mas barata es:

        Para el territorio "Ontario" con costo de: 1 tropas

        Para el territorio "Quebec" con costo de: 1 tropas

        Para el territorio "Estados Unidos Occidentales" con costo de: 1 tropas


        En el territorio: Ontario, la conquista mas barata es:

        Para el territorio "Groenlandia" con costo de: 1 tropas

       Para el territorio "Territorio Noroccidental" con costo de: 1 tropas

       Para el territorio "Quebec" con costo de: 1 tropas

       Para el territorio "Estados Unidos Occidentales" con costo de: 1 tropas


       En el territorio: Argentina, la conquista mas barata es:

       Para el territorio "Brasil" con costo de: 1 tropas

       Para el territorio "Peru" con costo de: 1 tropas


       En el territorio: Venezuela, la conquista mas barata es:

       Para el territorio "Brasil" con costo de: 1 tropas

       Para el territorio "Peru" con costo de: 1 tropas


       En el territorio: China, la conquista mas barata es:

       Para el territorio "Afghanistan" con costo de: 1 tropas

       Para el territorio "India" con costo de: 1 tropas

       Para el territorio "Mongolia" con costo de: 1 tropas

       Para el territorio "Siam" con costo de: 1 tropas

       Para el territorio "Siberia" con costo de: 1 tropas

       Para el territorio "Ural" con costo de: 1 tropas


       En el territorio: Japon, la conquista mas barata es:

       Para el territorio "Kamchatka" con costo de: 1 tropas

       Para el territorio "Mongolia" con costo de: 1 tropas


       En el territorio: Mongolia, la conquista mas barata es:

       Para el territorio "China" con costo de: 1 tropas

       Para el territorio "Irkutsk" con costo de: 1 tropas

       Para el territorio "Japon" con costo de: 1 tropas

       Para el territorio "Kamchatka" con costo de: 1 tropas

       Para el territorio "Siberia" con costo de: 1 tropas

       En el territorio: Ural, la conquista mas barata es:

       Para el territorio "Ucrania" con costo de: 1 tropas

       Para el territorio "Afghanistan" con costo de: 1 tropas

       Para el territorio "China" con costo de: 1 tropas

       Para el territorio "Siberia" con costo de: 1 tropas


       En el territorio: Africa Oriental, la conquista mas barata es:

       Para el territorio "Congo" con costo de: 1 tropas

       Para el territorio "Egipto" con costo de: 1 tropas

       Para el territorio "Madagascar" con costo de: 1 tropas

       Para el territorio "Africa Del Norte" con costo de: 1 tropas

       Para el territorio "Africa Del Sur" con costo de: 1 tropas


       En el territorio: Africa Del Norte, la conquista mas barata es:

       Para el territorio "Brasil" con costo de: 1 tropas

       Para el territorio "Europa Del Sur" con costo de: 1 tropas

       Para el territorio "Europa Occidental" con costo de: 1 tropas

       Para el territorio "Congo" con costo de: 1 tropas

       Para el territorio "Africa Oriental" con costo de: 1 tropas

       Para el territorio "Egipto" con costo de: 1 tropas


       En el territorio: Europa Del Norte, la conquista mas barata es:

       Para el territorio "Gran Bretana" con costo de: 1 tropas

       Para el territorio "Escandinavia" con costo de: 1 tropas

       Para el territorio "Europa Del Sur" con costo de: 1 tropas

       Para el territorio "Ucrania" con costo de: 1 tropas

       Para el territorio "Europa Occidental" con costo de: 1 tropas


       En el territorio: Ucrania, la conquista mas barata es:

       Para el territorio "Europa Del Norte" con costo de: 1 tropas

       Para el territorio "Escandinavia" con costo de: 1 tropas

       Para el territorio "Europa Del Sur" con costo de: 1 tropas

       Para el territorio "Afghanistan" con costo de: 1 tropas

       Para el territorio "Medio Oriente" con costo de: 1 tropas

       Para el territorio "Ural" con costo de: 1 tropas


       En el territorio: Indonesia, la conquista mas barata es:

       Para el territorio "Siam" con costo de: 1 tropas

       Para el territorio "Australia Oriental" con costo de: 1 tropas

       Para el territorio "Nueva Guinea" con costo de: 1 tropas

      
      El comando va a mostrar los territorios vecinos de los territorios que el jugador rojo posee, y únicamente mostrara los de menor costo, 
      como se puede ver hay muchos territorios con una tropa ya que de esa manera estan asignas las tropas en el tablero de juego, osea la 
      matriz de adyacencia.