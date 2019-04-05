Scrabble es una versión hecha videojuego del juego de mesa homónimo, donde varios jugadores compiten entre sí al construir palabras en un tablero de 15 por 15 casillas de manera horizontal y vertical. Este videojuego se rige por las reglas de juego clásicas provenientes de la versión original, de manera que el juego finaliza cuando se acaban las fichas disponibles para jugar.
El juego se rige por una arquitectura cliente-servidor, donde el manejo de la creación de palabras se maneja en una interfaz visual del cliente y se procesan las jugadas, y sus puntuaciones, en un servidor lógico. Esta interacción se ejecuta gracias al uso de sockets y comunicación en formato JSON.

En la aplicación se tienen las opciones de crear una partida o unirse. Al crearla el jugador puede determinar el límite de jugadores que se unirán y se genera un código único de acceso a la partida, por otro lado, para unirse solo basta con especificar el código correspondiente a la partida.

Este proyecto se programa en el lenguaje C++, y para la creación de la interfaz visual se emplea la plataforma de desarrollo Qt Creator, así mismo, cabe destacar que el programa se realiza para ser ejecutados en Linux.
