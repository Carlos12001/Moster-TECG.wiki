# Tipo de estructuras Implementadas
Las estructuras de datos abstractas implementadas son:
* Arreglos y Matrices
* Lista Doblemente Enlazada
* Lista Circular Doblemente Enlazada
* Pilas
A continuación se explica como se utilizan dichas estructuras, para el desarrollo del videojuego.

## Arreglos y Matrices
Los arreglos se utilizaron para almacenar los datos en la pila (esto se explicara con más detalle adelante), y las matrices se utilizan en los datos básicos de la Cartas. 
Este último es debido a que en el archivo "Cards.json", se almacenan los datos de dicha forma para facilitar su acceso y organización.

![image](https://user-images.githubusercontent.com/62664256/98180645-200d4d80-1ec7-11eb-8ffc-7fe7066c9bd7.png)

`Ilustración 2.1: Matriz de JSON`

El tamaño de la matrices es de 3x10, donde cada espacio de la matrices almacena un objeto "Card". Este objeto tiene los atributos de "category", "code", "costCard" y "image" de cada carta en el juego. Cada fila de la matrices está asociada a la categoría de la carta. En la fila 1 están las cartas "Hencheman", en la fila 2 están las cartas "Secrets" y en la fila 3 están las cartas "Spells".

## Lista Doblemente Enlazada
La lista doblemente enlazadas se utilizan para manejar el historial de jugadas de la partida. El nombre de la clase es "HistoryList", esta lista almacena nodos de la clase "HistoryNode". Los nodos 