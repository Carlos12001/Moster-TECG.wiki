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

# Patrón de diseño Singleton

Este patrón de diseño creacional funciona creando una única instancia de un objeto para así obtener la misma información desde cualquier otra parte del código. En el caso del Monster TECG! App, se crea el singleton llamado “Game”, el cual se llama en reiteradas ocasiones fuera de la misma clase. Es importante manéjalo en este tipo de estructura, ya que solo se puede tener la misma información en el juego para que este funcione de una manera eficiente, sin posibles errores. 

## ¿Cómo funciona?

Primero se debe crear una clase la cual tiene su método constructor de manera privada, esto significa que solo se puede crear dentro de la misma clase. Luego se crea un método que verifique la existencia del objeto, es decir, verifica si ya existe una instancia de la clase. En caso de ya existir, este método retornaría la instancia. En caso de no existir, se crea la instancia desde el constructor privado y luego la retorna. De esta manera se puede acceder al objeto desde cualquier otro código. 

![image](https://user-images.githubusercontent.com/53590021/98324047-d731c380-1fb0-11eb-8e46-aa5f77fca6df.png)

`Ilustración 3.2: Singleton`

# Clases destacables y métodos

A continuación se dará una explicación de como los controladores utilizan la información de los modelos y algunos métodos especiales que se encargan del buen funcionamiento del videojuego.
