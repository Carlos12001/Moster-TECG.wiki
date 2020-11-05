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

La lista doblemente enlazada se utiliza para manejar el historial de jugadas de la partida, ya que con la lista doblemente en la enlzada es muy fácil de navegar entre los nodos, además de contar con un principio y fin. 

![image](https://user-images.githubusercontent.com/62664256/98297899-c36b6a80-1f7a-11eb-8792-689cd996fded.png)


`Ilustración2.1: HistoryList`

### Descripción de la estructura de datos
El nombre de la lista es "HistoryList", en ella se almacena  los nodos de la clase "HistoryNode". Estos nodos contiene la información como el tipo de carta que envió el otro jugador ("card", "cardcode") la ronda que se encontraban ("round") por úylimo, la vida y nombre ("senderLife", "reciberLife", "senderName", "reciberName") de ellos dos en ese momento. Además de contar con la referencia a los nodos "previous"y "next". Todos los atributos de "HistoryNode"  tienen sus metodos getters y setters. En la lista es donde se utilizan dichos métodos donde se setean las referencias y características de cada nodo. 

Por su lado la lista tienen los atributos básicos de una lista doblemente enlazada, como un "head" (nodo inicial), "tail" (nodo final), "size" (tamaño de la lista) y "current"(el nodo actual que se encuentra apuntado la lista). Los métodos desarrollados en la lista son:

* "HistoryList()": crea la lista.
* "isEmpty()": revisa si la lista está vacía.
* "setCurrent": setea en la ultima posición el current.
* "getSize()": obtener el tamaño de la posición
* "insertLast(--param--)": agrega en el último campo un nuevo nodo. 
* "displayHistory(--param--)": mueve el current, aun nodo "previous" o "next".


## Lista Circular Doblemente Enlazada

### ¿Dónde? se utilizan y ¿Por qué? se utilizan

La lista circular doblemente enlazadas se utiliza para manejar la mano de cartas de cada jugador, se hizo con este fin para que cada jugador tenga una gran movilidad para observar todas sus cartas. 

![Captura de pantalla 2020-11-05 145054](https://user-images.githubusercontent.com/62664256/98294997-72597780-1f76-11eb-9f7f-ca61e671dc95.png)

`Ilustración2.3: HandCardList`

### Descripción de la estructura de datos
El nombre de la lista es "HandCardList", en ella se almacena  los nodos de la clase "HandCardNode". Estos nodos contiene la información de la carta que tiene el jugador para emplear ("cardN"). Además de contar con la referencias a los nodos "previous" y "next". Todos los atributos de "HistoryCarsNode"  tienen sus metodos getters y setters. En la lista es donde se utilizan dichos métodos donde se setean las referencias y características de cada nodo. 

Por su lado la lista tienen los atributos básicos de una lista circular doblemente enlazada, como un "head" (nodo inicial), "tail" (nodo final), "size" (tamaño de la lista) y "current"(el nodo actual que se encuentra apuntado la lista). Los métodos desarrollados en la lista son:

* "HandCardNode()": crea la lista.
* "isEmpty()": revisa si la lista está vacía.
* "setCurrent": setea en la ultima posición el current.
* "getSize()": obtener el tamaño de la posición
* "insertLast(--param--)": agrega en el último campo un nuevo nodo. 
* "deleteCard(--param--)": recibe el codigo de la carta que se desea borrar de la lista, y la borra.
* "displayListPrint(--param--)": imrpime en consola todos los códigos de la cartas que contiene.
* "setCurrentDisplayTail()": setea el current en la cola si existe.
* "displayCard(--param--)": mueve el current, aun nodo "previous" o "next".
* "getHead()": regresa la carta que esta en la cabeza.
* "getTail()": regresa la carta que esta en la cola.

## Pila

### ¿Dónde? se utilizan y ¿Por qué? se utilizan

La pila se utilizan en el deck de cartas del juego, esto es porque se tienen que acceder a última que almacena dicha pila, con el fin de tener un orden  de las cartas que se tomadas para agregar a la mano de cartas . 

![image](https://user-images.githubusercontent.com/62664256/98296505-a46bd900-1f78-11eb-9048-0536321bdfc4.png)

`Ilustración2.4: DeckStack`

### Descripción de la estructura de datos
El nombre de la pila es "DeckStack", la pila está formada por un arreglo de tamaño 16, esto a que la pila no puede crecer más que eso, ya que son las caracteríticas del juego. 
Por su lado la pila tienen los atributos básicos de una pila que utliza arreglos, como "stackArray" (el array de Cartas), "maxSize" (tamaño de la pila), "top" (posición actual de la pila). Los métodos desarrollados en la lista son:

* "DeckStack(--param--)": crea una pila.
* "push(-param--)": agrega una carta en la úlltima posición si hay espacio.
* "pop()": elimina y retorna la última carta.
* "peek()": retorna la última carta.
* "getTop()": regresa la posición del arreglo.
* "getMaxSize()": regresa el tamaño máximo del arreglo.



# Porqué se crearon dichos métodos

Todos los métodos de las cartas son utilizados para el funcionamiento del juego, a cabe agregar que estas clases solo almacenan cartas y características. Por lo cuál la interacción con la interfaz gráfica se realiza solo mostrando dichas características en los atributos del GameController, con el fin que el usuario visulice dichas características.