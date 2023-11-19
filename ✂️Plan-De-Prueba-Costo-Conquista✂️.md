![plan de pruebas2](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/66f07c89-fa3e-43ea-a7b0-5102c46d029f)

## Caso: Digitamos un territorio que no es nuestro:

  Cuando escribimos en la línea de comandos el siguiente comando: `guardar_comprimido 1234` en la pantalla tenemos los siguientes mensajes 
  
  `El archivo se creo correctamente`

  `El archivo fue guardado correctamente`

  `La partida ha sido guardada correctamente`

  En el sistema de apoyo va permitir digitar numero ya que como el dato de entrada es una cadena de caracteres, el sistema de apoyo lo va a 
  reconocer como una cadena y no como un dato de tipo entero. Los mensajes por pantalla nos indicaran que el archivo se crea y en el proceso 
  se va escribiendo en el los datos de la partida y sucesivamente un mensaje de confirmación que es: `La partida ha sido guardada 
  correctamente`.

## Caso: Digitamos un territorio propio:

  Cuando escribimos en la línea de comandos el siguiente comando: `guardar_comprimido partida1.txt` en la pantalla tenemos los siguientes 
  mensajes:

  `El archivo se creo correctamente`

  `El archivo fue guardado correctamente`

  `La partida ha sido guardada correctamente`

  El sistema va permitir digitar '.txt' ya que como el dato de entrada es una cadena de caracteres, el sistema de apoyo lo va a reconocer 
  como una cadena completa, la función interna del comando no tiene contemplada alguna separación por ' . ' en la creación del archivo, la 
  manera como la función escoge el formato del archivo es, añadirá una cadena a la cadena digitada por el usuario que es `'.bin'` y lo guarda en una variable que se va utilizar como el nombre del archivo. Los mensajes por pantalla nos indicaran que el archivo se crea y en el proceso 
  se va escribiendo en el los datos de la partida y sucesivamente un mensaje de confirmación que es: `La partida ha sido guardada correctamente`.
 
  `El archivo se creo correctamente`

  `El archivo fue guardado correctamente`

  `La partida ha sido guardada correctamente`

## Caso: Digitamos un numero:

   Cuando escribimos en la línea de comandos el siguiente comando: `guardar_comprimido partida binario` en la pantalla tenemos los siguientes 
   mensajes:

   `El archivo se creo correctamente`

   `El archivo fue guardado correctamente`

   `La partida ha sido guardada correctamente`

   El sistema de apoyo permite digitar el nombre del archivo con espacios debido a que como recibe una cadena de caracteres la reconoce como 
   tal Los mensajes por pantalla nos indicaran que el archivo se crea y en el proceso se va escribiendo en el los datos de la partida y 
   sucesivamente un mensaje de confirmación que es: `La partida ha sido guardada correctamente`.

## Caso: Digitamos un territorio que no existe: 

   Cuando escribimos en la línea de comandos el siguiente comando: `guardar_comprimido partida2.bin` en la pantalla tenemos los siguientes 
   mensajes:

  `El archivo se creo correctamente`

  `El archivo fue guardado correctamente`

  `La partida ha sido guardada correctamente`

  El sistema va permitir digitar '.bin' ya que como el dato de entrada es una cadena de caracteres, el sistema de apoyo lo va a reconocer 
  como una cadena completa, la función interna del comando no tiene contemplada alguna separación por ' . ' en la creación del archivo, la 
  manera como la función escoge el formato del archivo es, añadirá una cadena a la cadena digitada por el usuario que es `'.bin'` y lo guarda 
  en una variable que se va utilizar como el nombre del archivo. Los mensajes por pantalla nos indicaran que el archivo se crea y en el 
  proceso se va escribiendo en el los datos de la partida y sucesivamente un mensaje de confirmación que es: `La partida ha sido guardada 
  correctamente`.

## Caso: No Digitamos un territorio



![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/81473dbe-d016-4e3d-b5d9-47def2e7b91d)


![image](https://github.com/Juaness06/Risk_taker-fun_maker/assets/134427814/d4e4db80-47b4-4e5c-8435-3812b2add34d)




