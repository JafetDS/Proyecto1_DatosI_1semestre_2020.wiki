# Descripción del problema

* Se nos pide crear una aplicación que simule un juego de mesa de tipo familiar, llamado Datos party, en el se deberá crear un tipo de tablero que contenga diferentes tipos de casillas y que la meta principal sea recolectar la mayor cantidad de estrellas. En el tablero habrán 3 tipos de casillas: las verdes (dan monedas para así poder comprar estrellas), las rojas (te quitan monedas) y las amarillas (casillas de eventos; los eventos van desde robar y regalar monedas, hasta ganar de 1 a 5 estrellas, o perder una, ademas de un evento de duelo y teletransportación).

# Diagrama de clases

# Descripción de las estructuras de datos desarrolladas

* Creamos una Lista simple, que es un conjunto de nodos colocados en una solo dirección, por lo tanto solo cuenta con head, y funciona como pila o sea, primero que entra, ultimo que sale. Se uso para varias funciones, ya que funcionan como arrays y ademas de eso, se implemento una en el tablero principal como camino de un solo sentido.

* Creamos una Lista simple, pero doblemente enlazada, que al igual que la otra es un conjunto de nodos conectados los unos con los otros en ambas direcciones, o sea, cuenta con un head y un tail, para así poder moverse dentro de la lista en ambas direcciones, ya sea izquierda o derecha. Esta se uso principalmente para colocar un camino en el tablero.

* Creamos una Lista circular, de un solo sentido, al igual que las otras, es un conjunto de nodos, la característica de la lista circular, es que la ultima posición esta conecta a la primera, o sea, no tiene fin. Esta se uso para crear la ruta principal del tablero.

* Creamos una Lista circular doblemente enlazada, o sea parecida a la anterior, pero esta se puede recorrer en ambos sentidos, entonces cuanta con un head, un next y un preview. Esta se usa para crear un mapa o un recorrido aparte del camino principal del tablero.

* Por ultimo creamos una matriz simple, que es un conjunto de listas simples enlazadas. Esta se uso para hacer funcionar uno de los minijuegos; el gato.

# Descripción detallada de los algoritmos desarrollados

### Se explicaran los algoritmos principales del juego.
* El primero es el algoritmo que utilizamos para setear el tablero (mapa), en el se implementan las 4 estructuras de datos principales, una lista simple, una lista doblemente enlazada, una lista circular y una lista circular doblemente enlazada. Este algoritmo esta pensado para crear todos los nodos necesarios e interconectar la lista circular con la lista simple y la lista doblemente enlazada. Su funcionalidad se basa principalmente en asignar un nodo especifico, para así asignarlo como nodo de cruce, o sea, el nodo donde se junta, cualquier nodo de la lista circular, como primer nodo de la lista simple, y así crear 2 caminos, también asigna el ultimo nodo de la lista simple con un nodo de la lista circular y así crear una salida de la lista simple. Así con ambas listas, la lista simple y la lista doblemente enlazada.

* El segundo es el algoritmo para randomizar las casillas dentro de los nodos de las lista, este funciona añadiendo todas las casillas que se necesitan agregar a una lista simple y luego haciéndole un shuffle a la misma lista, así quedan las casillas colocadas de manera random, para así luego irlas colocando dentro de cada estructura de archivos. Se hacen 2 funciones diferentes, una para el tablero principal y una para asignar las casillas de evento a la lista circular doblemente enlazada.

* Un algoritmo que interconecta a las diferentes ventanas de las juegos mediante una instansiasion y y toma del controller de la clase del juego y así inicializarlos mediante un objeto de su misma clase a partir de dicho objeto, luego mediante la implemanetacion de hilos se espera el resultado del juego para poder utilizarlo en la interfaz principal.

# Problemas encontrados en forma de bugs

* No se pudo crear el juego Pollito por falta de Tiempo.
* No se pu crear el juego SpaceRace por falta de Tiempo.

# Lecciones aprendidas

* Como lección principal, es organizarse desde un inicio, para así lograr una división del trabajo equitativa, y así lograr que todos los integrantes del grupo, puedan empezar a trabajar desde que se comienza el proyecto.

* Se recomienda estar en constante comunicación para así estar al día con los avances de los demás integrantes, y ver como va avanzando el proyecto.

* ![Diagrama de flujo](https://drive.google.com/drive/u/0/my-drive)