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



# Semana 10
### Martes 24

Realizamos el quiz respectivo y un resumen de la materia vista la clase anterior.

**Resumen de temas vistos**

***
Diseño

***

Es un plan o bosquejo de como debería verse el proyecto realizado.
Técnicas comunes de diseño:
* Divide y vencéras.
* Backtracking
* Programación dinamica.
* Algoritmos voracez.
* Algoritmos geneticos.
* Algoritmos probabilisticos.

#### Divide y vencéras

* Divide el problema en subproblemas.
* Resuelve los subproblemas.
* Combina las soluciones de los subproblemas para llegar a la solución general.
* Cuando un subproblema es suficientemente pequeño se llega a un caso recursivo.
* Recursividad: resolver un problema con llamadas recursivas a sí misma.
* Muy eficiente.
* Ejemplos: Binary Search y Merge Sort.

#### Backtracking

* Trata varias secuencias de desiciones hasta encontrar la que trabaje mejor (descartando otras).
* Utilizado en prolog
* Se puede representar como un árbol
* Es recursivo
* Llega a un nodo que no es parte de la solución, lo descarta y se devuelve a un punto que le permita tomar una desición distinta.

### Jueves 26
	
**Resumen de conceptos vistos.**

***

Tecnica de programación dinamica

***


Es una método para resolver optimización de problemas de division de subproblemas, después de resolver subproblemas doy la solución a problemas más grandes.
La diferencia con divide y vencéras es que la programación dinamica trata de no resolver subproblemas 2 veces, busca los suproblemas repetidos para no volver a resolverlos.
La solucion es dada debido a la solución de subproblemas.

Overlapping: Si quiero calcular el fibnacci de 10 tengo que calcular el fibonacci de 7. Buscamos casos donde los subproblemas se repitan.

Memorización: La parte de la memorización es la diferencia entre divide y venceras, almaceno en una tabla algo que ya calcule.

***

Algoritmos voraces

***

* Un algoritmo voraz toma la mejor decisión con la información que tiene en cada momento.
* Podría no encontrar la solución optima, pero se sacrifica decisión por rendimiento.
* Respuesta en un menor tiempo.
* Son rapidos pero no precisos, me dan una respuesta cerca de la mejor.

***

Algoritmos probabilisticos

***

* Es preferible tomar una decisión con un factor de Random, cuando encontrar la solucion optima requiere mucho tiempo y muchos recursos. 
* Siempre que tenga el mismo input es probable que optenga resultados diferentes.
* El tiempo de ejecución y resultados van a depender de cuanto tiempo lo este ejecuntado. 
* Comparado con los algoritmos deterministicos, los probabilisticos puede fallar o nunca termine de ejecutarse. Encuentra diferentes posibles soluciones para el mismo input. 
*  Existen 3 categorias de algortimos probabilisticos 
      1. Algoritmos numericos. 99% de acertacion 
      2. Algoritmos de las vegas Toma las decisiones basadas en el random. 
      3. Algoritmo de monte carlo Calcula la correcta solucion con un alto grado de probabilidad. El tiempo mas largo de ejecucion da una mayor probabilidad de acertacion

Diferencia de un web aplicacion y un web page. Un Web page es un documento que se puede acceder a traves de un world wide web. Tenemos la pagina en el servidor, el va a el servidor de la pagina y envia la información de la pagina. Interpreta el codigo que pasa al servidor para interpretarlo en pantalla.

Pagina dinamica, secciones dentro de ella que cambian de alguna base de datos.

Web aplicacion: Software que voy a correr desde el buscador. Esta compuesta de capas 
* Presentación 
* Negocios 
* Datos

Componentes necesario: Browser DB Server Application server.

Web server embebido. Elegir diferentes tecnologias para cada componente. La idea es disminuir el trabajo, se utiliza AJAX para mejorar la experiencia de usuario. AJAX permite tener secciones paginas en el background. AngularJS es del lado del cliente.

