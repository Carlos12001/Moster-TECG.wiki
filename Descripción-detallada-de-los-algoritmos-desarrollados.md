# Patron de Arquitectura
La estructura del proyecto esta basado en el modelo de MVC(model-view-controller), además cuenta con otros paquetes como el data, images, y main. A continuación se explicará cada uno de los paquetes principales.

* controller

El paquete tiene dos controladores de las dos vistas del juego, que son la MenuController y GameController, y es el encargado de utilizar todos la mayoría de métodos del modelo, este los traduce datos del modelo a la interfaz Gráfica.

* data

El paquete tiene datos JSON como la información que se transmite y la información básicas de las cartas.

* images

El paquete tiene todas la imágenes que se utilizan el programa.

* main

El paquete solo almacena la clase que se ejecuta para correr el programa.

* model

En este paquete es donde verdaderamente se encuentra el lógica del programa, ya que aqui por ejemplo se encuentran las listas enlazadas, las conexiones por sockets, el singleton, entre otros.

* view

En este hay solo archivos fmxl, que son lo encargados setear la base de la interfaz grafica, la cual se ira modificando en el controller según los eventos del juego.

![image](https://user-images.githubusercontent.com/62664256/98329544-13b7ec00-1fbe-11eb-8e6f-32fbb6a87e22.png)

`Ilustración 3.1: Paquetes del Proyecto`


# Patrón de diseño Singleton

Este patrón de diseño creacional funciona creando una única instancia de un objeto para así obtener la misma información desde cualquier otra parte del código. En el caso del Monster TECG! App, se crea el singleton llamado “Game”, el cual se llama en reiteradas ocasiones fuera de la misma clase. Es importante manéjalo en este tipo de estructura, ya que solo se puede tener la misma información en el juego para que este funcione de una manera eficiente, sin posibles errores. 

## ¿Cómo funciona?

Primero se debe crear una clase la cual tiene su método constructor de manera privada, esto significa que solo se puede crear dentro de la misma clase. Luego se crea un método que verifique la existencia del objeto, es decir, verifica si ya existe una instancia de la clase. En caso de ya existir, este método retornaría la instancia. En caso de no existir, se crea la instancia desde el constructor privado y luego la retorna. De esta manera se puede acceder al objeto desde cualquier otro código. 

![image](https://user-images.githubusercontent.com/62664256/98329724-7e692780-1fbe-11eb-8bdc-91cae8119953.png)

`Ilustración 3.2: Singleton`

# Clases destacables y métodos

A continuación se dará una explicación de como los controladores utilizan la información de los modelos y algunos métodos especiales que se encargan del buen funcionamiento del videojuego.
## MenuController 

Al iniciar el juego es necesario tener una interfaz que permita al jugador escoger el tipo de conectividad que se desea. Para ello se realiza un menú que permita ingresar el nombre del jugador y escoger el tipo de conectividad que se quiera. 

### Funcionamiento: MenuController

* Crear partida 

Cuando el jugador presiona el botón que dice “crear partida” se ejecuta el método “handleCreateServer(ActionEvent event)” el cual primero crea la instancia del singleton Game, utilizando el nombre del jugador y el tipo de conexión “SERVER”. Después se indica al jugador que debe esperar que se conecte otro jugador a su partida, es por ello por lo que se actualiza la interfaz indicando el IP y el puerto que el oponente debe colocar para conectarse. Finalmente, se inicia el servidor y se pone a la escucha en el puerto indicado en pantalla. 

* Unirse a una partida

Por otra parte, si el jugador desea unirse a una partida se repite el proceso de crear la instancia del singleton Game, con tipo de conexión “CLIENT”, mediante el método “handleJoinServer(ActionEvent event)”. Seguidamente, se habilita en la interfaz dos entradas de texto donde el jugador debe indicar el IP y el puerto al cual se quiere unir, esta información es necesaria para el método “handleInitGame(ActionEvent event)” el cual se encarga de crear la conexión con el servidor y cambiar la vista de la aplicación por la vista del juego. 

## GameController

Antes de comenzar es importante recordar aquí sólo llama a los métodos de otras clases, y obtiene la información necesaria para mostrarlo en pantalla. Por lo no confundir las acciones que realizan dichos métodos con las operaciones las estructuras de datos, ya que las operaciones de las estructuras de datos se encuentran en sus respectivas clases.

### Funcionamiento GameController

* Eliminar cartas del deck y agregarlas al HandCardList

El método addCardHandCard() es el encargado de eliminar la carta que se encontrada en el top de la pila y agregarlo a la lista circular. Tiene una lógica adicional que verifica que si la listas se encuentra llena en su capacidad o si la pila se encuentra vacía.

* Mover el current de las listas

Los métodos de handlePreCard (), handleNextCard (), son los se encuentran asociadas a la lista circular. Y los métodos handlePreHistory () y handleNextHistory (), son los estan asociados a lista circular. La diferencia entre ellos dos radica, que la lista doblemente enlazada evalúa la condición de que si encuentra al final de la lista, ya que en ese momento evitará que el usuario quiera seguir intentado en avanzar.

* Eventos de lectura y escritura al otro jugador

Cuando el jugador decide terminar su jugada ya sea mandando una carta al contrincante con los métodos de handleSend() y  handleSkipTurn (). El juego verifica primero si es posible mandar la carta, ya que puede suceder que no sea el turno, o que no tenga suficiente dinero, etc. Realiza la acción para que el usuario vea se ejecutó dicha acción en la interfaz como eliminando la carta que se envió, bloqueando la interfaz, ejecuta la carta que envió, entre otros. Luego se envía la información con métodos de escritura de sockets, seguidamente la interfaz se prepara ponerse al tanto cuando reciba la nueva información.  Los métodos que realizan dichas acciones son recibeMessage () y recibeMessageAux (), estos últimos son los encargados de dicha acción. Cuando el otro jugador da fin a su jugada se llaman a los métodos de updateGUI(), GAMEOVER (), blockTurn (), actionCard(), estos métodos se ejecutan una vez que es recibido el mensaje. Esto se repite las veces sea necesario hasta llegar al fin de la partida.

* Accciones de las cartas 

Es importante destacar que las cartas en sí almacenan la información necesaria para ejecutar acciones, sin embarga las cartas no son las ejecutan dichas acciones. Esto sucede ya que para ejecutar dichas acciones se tiene que interactuar con muchos atributos del GameController, por lo cual para poder realizar dichas acciones es imposible de modificar dichos atributos en otro lugar que no sea la clase, por lo cual se decidió manejar las acciones con un método llamado actionCard(), recibe como parámetro la acción a quien debe realizarse (si el que recibe o envia la carta) y la carta que ejecuta la acción. Este método cuenta con auxiliares para cada categoría de carta los cuales son: acctionHenchman, acctionSpelll y actionSecret.

## Game

Cuando la partida es iniciada, esta clase se encarga de manejar todos los objetos necesarios para tener un juego, es decir, maneja el jugador, las cartas, la vida, maná y los Jackson. El método constructor es privado, como ya se menciono antes, este es un singleton. Esta clase, contiene setters y getters, los cuales sirven para obtener desde el nombre del jugador hasta obtener el tipo de conexión. Un método que cabe resaltar es “setUpdateInfo(UpdateInfo updateInfo)” el cual recibe como parámetro un objeto UpdateInfo el cual es una clase con la nueva información, así que este método permite actualizar toda la información del juego cada ves que se realiza una jugada. Pero ¿cómo se envía esta información? Como se mencionó anteriormente, las dos aplicaciones se comunican mediante sockets, pero si se pasara la información String por String no seria tan eficiente. Es por ello por lo que se decidió utilizar una librería llamada Jackson, la cual permite serializar y deserializar la información. Esta enviar archivos tipo JSON y ser interpretados en la aplicación del contrincante. El método “generateJackson()” se encarga de leer el archivo JSON y generar el String serializado para que este sea enviado mediante el socket. 

* Inicializar las estructuras de datos

Hay dos estructuras de datos que necesitan se inicializadas, para que los jugadores puedan comenzar a jugar. Que son la pila y la lista circular, en estos métodos ( initDeckCard() y initHandCard() ) se cargan los datos básicos de las cartas como el código, la imagen, la categoría y el costo de mana de cada carta. Luego crea 16 cartas para la pila y 4 cartas para la lista circular, estas cartas son aleatorias por lo cual pueden tocar de los 3 tipos de cartas.


