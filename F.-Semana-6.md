## Martes 27
El profesor explico el proyecto, además unos compañeros hicieron un pequeño resumen de los temas vistos hasta el momento.

**Resumen de temas vistos**


***
CPU Time

***
Es la cantidad de ciclos o instrucciones que ejecuta el cpu por segundo.

***
Velocidad del reloj

***
Es la frecuencia que tiene un cpu, se mide en Hertz, su simbolo es Hz.


***
 
CPU Performance

***
* Cantidad de ciclos por instrucción.
* Introducción por ciclo.
* Introducción por segundo.

***
Instrucciones elementarias

***
* Es una instrucción que siempre tarda el mismo tiempo para ejecutarse, sin importar el dato de entrada.
* No importa cuantos ciclos necesita una instrucción para ser ejecutada.
* T es una variable que depende de la arquitectura y del hadware donde se este corriendo la instrucción.
* Algunas instrucciones elementarias:
    1. Operaciones aritmeticas.
    2. Operaciones de corrimiento.
    3. Operadores logicos.
    4. Jumps
    5. Asignaciones.
    6. Acceso a una estructura indexada.

***

Complejidad de un algoritmo

***
Los algoritmos deben analizarse línea por línea para obtener una función que lo describa.
Siempre se usa para describirlo el que tenga mayor complejidad de la función(Big O).

***
Notación Asintotica

***
* Se refiere a como crece el tiempo de ejecución de un algoritmo mientras crece el tamaño del input.
* Analiza el crecimiento de la función en el límite.

***

Algoritmos de búsqueda

***
#### Búsqueda Secuencial
* Es simple
* Busca indice por indice un elemento en una lista o un vector.
* Su complejidad es de O(n).

#### Binary Search
* Busca un elemento en un array ordenado.
* Compara la entrada con el elemento del medio del array.
* Si el elemento coincide retorna el indice.
* Si no, trabaja con la parte derecha o izquierda del array dependiendo si el elemento que busca es mayor o menor.
* SU complejidad es de O(log(n))

#### Interpolation Search
* Es una modificación del binary search.
* En cada paso trata de calcular un mejor middle.
* El array debe estar ordenado.

#### Hashing
* Trabaja con llaves o slots.
* Mapea largos datos en estructuras de datos más pequeñas.
* Es de rapido acceso.
* Cada slot tiene un conjunto de buckets.
* Se puede mapear muchas llaves en el mismo index.
* A cada slot del Hash Table se le fue asignada data.
* No usa la función identidad.
* Transforma las llaves en indices.
* Formas de calcular el index:
    1. Restas sucesivas.
    2. Aritmetica modular.
    3. Método mid-square
    4. Truncation method.
    5. Folding method.

## Jueves 29

**Resumen de temas vistos**

***

Pathfinding

***

* Es un algoritmo heurístico, osea que no siempre va a devolver la misma salida con la misma entrada.
* Es un algoritmo voraz, no siempre encontrara el camino optimo.
* Trata de buscar el camino más corto.
* Calcula la ruta con iteraciones.
* Es más rapido que otros.

***

A*

***
Es preciso.
Rapido.
Uno de los más utilizados en juegos .
Es configurable de acuerdo al juego o mapa que se vaya a utilizar.
Agrega el punto inicial a una lista de elementos.
Checkea las celdas adyacentes y las guarda siendo el inicial el padre de estas.
Agrega el inicial al close list.
Toma otro del open list(el que tenga menor valor de F) y repite el proceso.
F = G + H
Tiene valores para los movimientos verticales, diagonales y horizontales.
Cuando encuentra la meta, se devuelve recalculando los padres.