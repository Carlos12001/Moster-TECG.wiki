# Patron de Arquitectura
La estructura del proyecto esta basado en el modelo de MVC(model-view-controller), además cuenta con otros paquetes como el data, images, y main. A continuación se explicará cada uno de los paquetes principales.

## controller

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

En este hay solo archivos fmxl, que son lo encargados setear la base de la interfaz grafica, la cual se ira modificando en el controller según los eventos del jeugo.
