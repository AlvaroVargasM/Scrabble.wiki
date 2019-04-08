## LinkedList

Normal, empieza con un header (nodo sin información) que apunta a al primer nodo y ese nodo apunta al siguiente así hasta el final de la lista donde el último nodo apunta a nulo.

En nuestro caso usamos las linked list para dos usos para la lógica nuestra lista tiene nodos muy similares a la clase Tile, de una manera son una representación simplificada de Tile, con solo la información necesaria para ejecutar la lógica de palabras y puntuación del juego, esto significa que solo tiene las coordenadas en relación a al gameboard, la letra que contienen y los puntos que vales esa letra.

El propósito de nuestra linked list es ser usada por la clase searcher y sirva como contenedor para las palabras nuevas dadas por el usuario, y junto al game board hacer la gran mayoría de operaciones básicas de la lógica necesarias para el juego juego.

Nuestro segundo uso de las linked list se encuentra afuera de la parte lógica del juego donde se usan varias linkedlist genéricas para almacenamiento de  datos de comunicación.




## Stack

Es una estructura que sigue un principio de  I/O de datos LIFO(last in first out),la pila  está estructurada por una clase nodo, que mediante un encapsulamiento, permite hacer uso  y modificación de los datos que vaya almacenar y a los nodos siguientes que este vaya apuntar. 

Cada nodo que se vaya insertando en el Stack, se irá siendo apilado  uno sobre otro hasta que: 
Se llene  el  total de inserciones requerida por el feature que se está modelando(condición de parada).
Que el heap donde está solicitando memoria para cada nodo se llene  y  se produzca un error lógico.

Para el propósito de este proyecto se implementa esta estructura con el fin de que en ella se almacenen Pack Tiles,  y se generen 98 de ellos para estar realizando  solicitudes de cambio  con el usuario cuando este ya  no tenga fichas para jugar en el tablero y necesite renovarlas.

Los métodos que componen esta estructura  y que permiten abstraer el comportamiento de una pila en la vida real son 2 principalmente.
Push() y pop(), Estos realizan  inserciones al cascarón de la pila  cada vez que el usuario desee realizarlo  y retiro de nodos de la pila respectivamente.


imagen recuperada del libro deitel deitel cpp.


Como se aprecia  en la imagen, se parte de un nodo inicial nulo de referencia, posteriormente  al realizar más inserciones se va quedando los primero nodos  insertados cada vez más adentro de la pila, es por eso que se conoce  como una estructura LIFO


## Matrices

Las matrices  son estructuras de dos  más dimensiones con  capacidad de almacenar data  en cada una de sus  dimensiones de forma indexada,  en la cual se pueden  hacer modificaciones exactas a un valor que yo tengo ubicado en el  juego. Es importante mencionar  que en las matrices no pueden existir  datos de diferentes tipo.

en la imagen se  puede mostrar cómo se  logra indexar a un valor de la matriz  en los subíndices [ i ] y[ j ] 
