# Algoritmo de parejas
En esta clase vamos a implementar el algoritmo para encontrar parejas: 
1. Primero debemos implementar dos atibutos en nuestro MemoramaControlador que indice que solamente podemos seleccionar 2 tarjetas:
* primeraTarjeta
* segundaTarjeta

2. Debemos de implementar en el mismo MemoramaControlador un atributo que de alguna manera si todavia podemos seleccionar una de las dos cartas
* Dale de nombre puedeMostrarse (Qué lógica crees que debe tener?)

3. Implementa en ese mismo script un método donde se implemente la lógica qué carta se esta mostrando
*  A dicho método dale de nombre CartaMostrada y debe recibir como argumento una carta de tipo CartaMemorama y debera tener una comparación que indique si es la primera carta o la segunda la que se está mostrando. Si es la primera asignar la carta de entrada a la primeraCarta sino, asignar a la segundaCarta, y ene ste caso como ya tenemos las dos. invocar aqui un método que indique  si las cartas coinciden: Llamarlo ChecarParejas()

4. En el método checar parejas  primero checar si las dos cartas: primeraCarta y segundaCarta coinciden, si es asi "hallaste un par" sino da un pequeño lapso de tiempo, "Ocultar" las dos cartas. Al terminar este método independientemente de si acertatse o fallaste iniciar la primeraCarta y la segundaCarta.

5.  En la clase CartaMemorama implementar el método Ocultar que se indica en el paso 4. ¿Como debe de ser este método?. Como crees que se deba de enterar eset script de lo que hace MemoramaControlador??.

6. En el "if" del metodo "OnMouseDown" agergarle a la condicion el hecho de si es que  "puedeMostrarse" la carta cliqueada del  paso 2 , e indicarle al controlador que se le pase a su método "CartaMostrada()"   precisamente "esta" carta, ya que él necesita saber si es la primera o la segunda.
