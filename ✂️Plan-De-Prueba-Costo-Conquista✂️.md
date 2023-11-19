
![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/cc75c0af-59a7-4648-aaab-0a6e5830eef5)


## Caso: Digitamos un territorio que no es nuestro:

  Cuando escribimos en la línea de comandos el siguiente comando: `costo_conquista Alberta` en la pantalla tenemos los siguientes mensajes 
  
  
  ![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/17a02a25-024e-4a6c-8f97-451462f3e4b4)


  El sistema de apoyo sacara la ruta mas corta con algún territorio que no le pertenezca, esto lo hace mediante al recorrido distintas 
  condiciones entre los los objetos del jugador que involucren el territorio y sus tropas.

## Caso: Digitamos un territorio propio:

  Cuando escribimos en la línea de comandos el siguiente comando: `costo_conquista Japon` donde, Japón es un territorio del cual somos 
  dueños, entonces se mostrara el siguiente mensaje por pantalla:

  
  ![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/ebc84ba8-b312-4f1a-b939-66f927419bac)


  El sistema de apoyo nos mostrara este mensaje de esta forma ya que, como Japón es un territorio de nuestra propiedad eso quiere decir que va 
  a tener costo 0, entonces al no tener prácticamente costo no genera una ruta.

## Caso: Digitamos un numero:

   Cuando escribimos en la línea de comandos el siguiente comando: `costo_conquista 6` en la pantalla tenemos los siguientes 
   mensajes:

   
  ![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/caedc8ae-bfae-43df-a5b0-3f437aa543de)


   En la funcionalidad del comando esta recibe un string como parametro, el string lo busca dentro de los territorios existentes, como no lo 
   encuentra, muestra este mensaje por pantalla.

## Caso: Digitamos un territorio que no existe: 

   Cuando escribimos en la línea de comandos el siguiente comando: `costo_conquista Colombia` en la pantalla tenemos los siguientes 
   mensajes:

  
  ![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/d3205e2b-7c23-48ac-95a3-e68c9c21124e)


  En la funcionalidad del comando esta recibe un string como parametro, el string lo busca dentro de los territorios existentes, como no lo 
  encuentra, muestra este mensaje por pantalla.

## Caso: No Digitamos un territorio
    
   Cuando escribimos en la línea de comandos el siguiente comando: `costo_conquista` en la pantalla tenemos los siguientes 
   mensajes:

   ![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/1184bdaf-40f1-4af2-94b5-7e266dd2a649)

   En la funcionalidad del comando esta recibe un string como parametro, para que se pueda usar el comadno es nesesario que se cumpla la 
   condición de que por lo menos haya un string seguido de un espacio despues del `costo_conquista`