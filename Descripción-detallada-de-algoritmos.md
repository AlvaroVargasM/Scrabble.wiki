## VERIFY

Verify es un algoritmo que recibe un array de _PackTile_ desde el cliente y determina si lo que se pasó forma una palabra, en el caso que sí lo sea se cuenta los puntos que darían dicha palabra en el juego. El algoritmo devuelve un std::string que contiene tanto si la palabra es permitida, como los puntos en el caso que sí lo sea.

Al principio del algoritmo se crean dos variables, un std::string llamado response y una variable tipo _LinkedList_ llamada word.

Después se recorre el array de _PackTile_ que se pasó como parámetro, se van tomando los pack tiles y se usan crear nuevos _Node_ en word.

Cuando ya se convirtió todo el array de _PackTile_ en una _LinkedList_, se toma word y se verifica que tenga una posición permitida, eso significa que sea una línea recta en forma vertical, u horizontal, y que no haya espacios en medio de las letras, para esto se usa un método de searcher llamado wordCorrectPosition, en el caso que no cumpla se termina y se devuelve response como cero.

Si la palabra si tiene una posición válida se continua el algoritmo, el siguiente paso es usar un método de la clase _Searcher_ para expandir la palabra. Este método toma una _LinkedList_ y un _GameBoard_ y busca en qué orientación se encuentra la lista, vertical o horizontal, después, busca los nodos adyacentes del inicio y el final de la lista en relación de su ubicación en el _GameBoard_ que tengan información válida para agregarlos a la lista. El método sigue buscando en los nuevos nodos de la lista hasta no poder encontrar nodos adyacentes con información válida, de esa manera se expande la lista. Esta nueva lista expandida se almacena en una variable tipo _LinkedList_ llamada expWord.


El siguiente paso del algoritmo es verificar si la palabra se expandió, para esto se usa un método de _Searcher_ que recibe dos listas de parámetros, para verificar si sus tamaños coinciden, en nuestro caso le pasariamos word y expWord. 

En el caso de que sí se haya expandido word, tomariamos expWord y verificaremos su gramática. Si es correcta modifica response, declarado al inicio del algoritmo, para que contenga “1,” seguido de los puntos de expWord. Para sacar los puntos se usa un método de _Searcher_ al cual se le pasa una _LinkedList_ y un _GameBoard_, este método toma la lista y suma los puntos de cada nodo tomando en cuenta si en las posiciones que estarían en _GameBoard_ tienen multiplicadores ya sea de palabra o de letra. En el caso que la palabra no sea aceptada se envía un response como un std::string de de cero.

Si la palabra no fue expandida, se toma word y se revisa si tiene alguna conexión con otra palabra, para esto se una un método de Searcher llamado wordConnect, este recibe una _LinkedList_ y un _GameBoard_, el método empieza revisando la orientación de la lista, cuando la tenga empieza a revisar todos los nodos adyacentes en dirección opuesta a la orientación de la _LinkedList_, por ejemplo:

***

Si se le pasa una lista con coordenadas de nodo [1,0][1,1] se revisará su orientación, que en este caso es horizontal entonces el método revisaria [0,0][0,1] y [2,0][2,1], si encuentra información en al menos uno  de estos _Tile_, recordemos que la revisa con el contexto de _GameBoard_, devuelve verdadero en el caso que no significa que la _LinkedList_ no está conectada. Si la linked que no se expandió si tiene alguna conexión se le verifica su gramática y si su esta es permitida response se vuelve “1,” seguido de los puntos de word, en el caso de que no tenga conexión o una gramática permitida response cambia a “0”.

***

## Organizer

Organizer es una clase cuyo objetivo es reducir el tiempo que tardará el programa en encontrar si una palabra se encuentra en el diccionario global. Este se genera al mismo tiempo que se inicia el servidor y se mantiene constante a lo largo de la vida de este. El proceso que sigue el organizer es bastante sencillo. Este enfoque sacrifica rendimiento por espacio de la siguiete manera. Primero se comienza por leer el diccionario desde el principio y ir acomodando las palabras en una lista enlazada que pertenezcan a la misma letra de tal manera que las que tienen menor cantidad de letras este en el primer lugar. Segundo se procese a crear un nuevo diccionario con las palabras de esa letra y en paralelo se crea tambien un archivo chart el cual tiene la informacion para encontrar las palabras con "n" letras con su posicion inicial en el diccionario y posicion final en este. Todo este proceso con el fin de volver la busqueda binaria más rápida.


