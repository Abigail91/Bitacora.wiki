### Martes 17
### Jueves 19
**Resumen de temas vistos**

***
Algoritmos Genéticos

***

Estos algoritmos están inspirados en los procesos genéticos de los organismos vivos. Son algoritmos de búsqueda heurísticos(generar  candidatos  de  soluciones  posibles  de  acuerdo  a  un  patrón  dado) y evolutivos(basados en los postulados de la evolución biológica).
Estos algoritmos tratan de simular el proceso de selección natural de los seres vivos.
Utilizan tecnicas como cruce, matación e inversión.
* Cruce: Se combina la información o material genético de dos individuos para crear uno nuevo.
* Mutación: Algunos de los genes de un individuo varían su valor de forma aleatoria.
* Inversión: Se toma un gen del individuo y se intercambia.

Cada individuo tiene un fitness que es lo que determina que tan apto es para sobrevivir, reproducirse, mutarse o invertirse.
Tienen: celulas que son cadenas de ADN y contienen cromosomas, los cromosomas están compuestos por genes, genotipos que son colecciones de genes de un rasgo en partícular.

#### Pasos de un algorítmo genetico.

* Inicia con una población ramdon.
* Calcula el fitness para cada individuo.
* Se seleccionan los individuos más aptos según su fitness.
* Los seleccionados se reproducen entre ellos.
* Los que no fueron seleccionados se descartan.
* Se crea una generación nueva con mejor fitness

#### ¿Cuando se detiene un algoritmo genetico?

* Cuando se llega a un número dado de generaciones.
* Cuando entra en un ciclo en el que la generación no mejora.
* Cuando se encuentra a un individuo en particular.

#### Individuo
Es una posible solución.

#### Población
Es un grupo de individuos.

#### Espacio de búsqueda
Todas las posibles soluciones a un problema.

####  Cromosomas
Conforman el ID de un individuo.

#### Rasgo
Aspecto particular de un individuo.

#### Genoma
Colección de cromosomas de un individuo.

#### Representación de la solución
Generalmente es un arreglo de bits.
Se pueden representar con vectores de bits, estructuras especiales para trabajar con arreglos de bits que hacen que no se desperdicie espacio y un uso eficiente de los recursos, pero no todos los lenguajes permiten el uso de estos



