***

# ¿De qué trata?

El proyecto es un juego de Mesa. El juego trata de invocación de cartas  de monstruos, cual es una modalidad 1v1 donde cada jugador tiene un deck de cartas y una mano de cartas la cual invoca una carta para pelear contra contrincante, el jugador que gana es el que baja en su totalidad la vida del oponente.


# Características básicas del juego

El juego esta basado en gameplay del juego Yu-Gi-Oh Monsters Game, por ende las partes fundamentales que conforman el juego son:
1. Cartas
2. Mano de Cartas
3. Deck de Cartas
4. Coste de Cartas("Maná")
5. Vida del Jugador
6. Historial de Jugadas

# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es Java, además se utiliza la biblioteca  por defecto de Java y de importar las bibliotecas externas:

* JavaFX
* Jackson

La encargada de todo despliegue gráfico del programa es JavaFX, dicha biblioteca se utiliza con la aplicación Scene Builder. Con el fin brindar simplificar la programación de la Interfaz del juego.

La comunicación entre los jugadores, se realiza por una comunicación de Sockets Java. Los mensajes que se envía o se reciben, se encuentran en formato JSON, serializar y deserializar se utiliza la biblioteca de Jackson para poder realizar dicha acción.

# Implantación de elementos del curso CE1103

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Programación Orientada a Objetos
* Diagramas de Clase
* Planificación y Modelización 
* Patrones de Diseño
* Estructuras de Datos Abstractas 

Por último para la planificación y modelización del proyecto se realiza con AzureDevops.