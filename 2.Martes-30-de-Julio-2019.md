Se conformarón grupos para realizar lecturas sobre gestión de memoria, luego dos personas de cada grupo se pasaba a otro grupo y explicaban su tema. Finalmente pasó una persona por tema a dar una breve explicación.

#### Resumen de los temas vistos


***

**Sistema operativo**
***
Es el encargado de procesar la información, es un API que facilita la interacción del usuario con el hardware. Algunas de sus funciones son: manejar procesos, manejar la memoria y gestionar la entrada/salida del computador. Debe estar almacenado en ROM por que si se almacena en la RAM se puede dañar con el mal uso de algún puntero.


***

**Gestión de memoria**
***
 Gestionar el espacio en memoria RAM, liberar, ocupar o aumentar la memoria de un proceso. De esto se encarga el gestor de memoria.
Es necesario realizar una gestión eficiente de la memoria porque a pesar de que la memoria crece cada día, los programas tambien crecen y cada vez es mas la cantidad de programas ejecutados simultaneamente en una computadora.


***

**Esquema de gestión de memoria sin abstracción**
***
En este esquema se trataba a la memoria como un solo bloque de memoria. Para simular multiprogramación el SO debía quitar y poner programas en ejecución, con reubicaciones estaticas o swapping, para que pareciera multiprogramación pero realmente no se lograba. Se cargaban los programas que alcanzaban en la memoria.


***

**Esquema de bloque de direcciones**
***
Cada programa tenía una base y un límite para poder hacer reubicaciones dinamicas. Cada vez que se necesitaba una instrucción solo se recalculaba el lugar de esta y no de todas. Al igual que el esquema sin abstracción todo el programa debía estar cargado en memoria.


***

**Esquema de memoria virtual**
***
En este esquema el programa se divide en paginas, cada pagina guarda un pequeño rango de direcciones de memoria física de instrucciones. El programa le consulta a la memoria virtual si la pagina que contiene la instrucción que este necesita esta cargada en memoria, si no esta cargada da un fallo y va al disco duro a cargar la pagina a la memoria física, si hay espacio disponible simplemente la carga, si no hay campo debe reemplazar alguna de las que están cargadas por esta. El MMU es el encargado de traducir las direcciones de memoria virtual en direcciones fisicas, ese es el unico trabajo que debe realizar.

