# Tipo de estructuras Implementadas
Las estructuras de datos abstractas implementadas son:
* Arreglos y Matrices
* Lista Doblemente Enlazada
* Lista Circular Doblemente Enlazada
* Pilas

A continuación se explica como se utilizan dichas estructuras, para el desarrollo del videojuego.


## Arreglos y Matrices

### ¿Dónde y por qué? se utilizan

Los arreglos (este se explicara con más detalle adelante) se utilizaron para almacenar los datos en la pila , y las matrices se utilizan en los datos básicos de la Cartas. 
Este último es debido a que en el archivo "Cards.json", se almacenan los datos de dicha forma para facilitar su acceso y organización.

![image](https://user-images.githubusercontent.com/62664256/98180645-200d4d80-1ec7-11eb-8ffc-7fe7066c9bd7.png)

`Ilustración 2.1: Matriz de JSON`
### Descripción de la estructura de datos

El tamaño de la matrices es de 3x10, donde cada espacio de la matrices almacena un objeto "Card". Este objeto tiene los atributos de "category", "code", "costCard" y "image" de cada carta en el juego. Cada fila de la matrices está asociada a la categoría de la carta. En la fila 1 están las cartas "Hencheman", en la fila 2 están las cartas "Secrets" y en la fila 3 están las cartas "Spells".


## Lista Doblemente Enlazada

### ¿Dónde? se utilizan y ¿Por qué? se utilizan

La lista doblemente enlazadas se utilizan para manejar el historial de jugadas de la partida, ya que con la lista doblemente en la enlzada es muy fácil de navegar entre los nodos, además de contar con un principio y fin. 

![image](https://user-images.githubusercontent.com/62664256/98252419-8930a780-1f3f-11eb-9cc0-380f0b0e2268.png)

### Descripción de la estructura de datos
El nombre de la lista es "HistoryList", en ella se almacena  los nodos de la clase "HistoryNode". Estos nodos contiene la información como el tipo de carta que envió el otro jugador, la ronda que se encontraban y la vida de ellos dos en ese momento. Además de contar con la referencia al nodo anterior y posterior. Todos los atributos de "HistoryNode"  tienen sus metodos getters y setters. En la lista es donde se utilizan dichos métodos donde se setean las referencias y características de cada nodo. 

Por su lado la lista tienen los atributos básicos de una lista doblemente enlazada, los cuales con como "head" (nodo inicial), "tail" (nodo final), "size" (tamaño de la lista) y "current"(el nodo actual que se encuentra apuntado la lista). La lista además cuenta con métodos como:
 un metodo llamado "displayHistory".La lista tienen los siguientes atributos:
* 
* 
* 
* 
* 
* 


