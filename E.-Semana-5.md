### Martes 20
Se realizó una actividad en parejas para ver y analizar código de punteros, además de un pequeño resumen de la materia vista en la clase anterior.

***
**Referencias**
***
Es un concepto muy similar al de punteros, solo que se dereferencia por si mismo sin tener que utilizar el operador *, además sabe que lo que tiene que obtener es el espacio de memoria sin utilizar el operador & explicítamente. Aplica los conceptos de paso por valor y paso por referencia que son análogos a Deep Copy y Shallow Copy respectivamente.

### Jueves 22
Se realizó una actividad en parejas que consistía en definir las características necesarias para un algoritmo. Hicimos el segundo quiz del curso

**Resumen de conceptos**

***
**Algoritmo**
***
Es una serie de pasos a seguir para solucionar un problema. Debe ser:
* Finito
* Preciso
* Ordenado
* Deterministico
* I/O
* Efectivo

Se puede representar mediante:
* Lenguaje formal (Muy técnico, pocos lo entienden)
* Pseudocodigo (No cualquier persona lo entiende)
* Diagramas de flujo (Es el más apto para este fin si se va a usar para personas no conocedoras)
* Lenguaje natural (Genera ambigüedades)

***
**Análisis de algoritmos**
***
Es una metodología para estimar el uso de recursos de un algoritmo. Con esto se puede:
* Evaluar si el algoritmo es apto para lo que necesito realizar
* Comparar algoritmos con respecto a otros para buscar mejoras
* Clasificar problemas por dificultad
* Predecir el rendimiento del algoritmo
* Mejor entendimiento

Existen factores que afectan el rendimiento de un algoritmo como por ejemplo:
* CPU
* Memoria
* Disco
* Compilador
* Lenguaje de programación
* SO
* Programador
* Tamaño del dato de entrada
* Cantidad de aplicaciones corriendo en la computadora
* ETC

¿Como se si un algoritmo es bueno?
Depende del uso o cantidad que necesite de :
* Tiempo(CPU)
* Espacio(Memoria)
* Ancho de banda
* Tarjeta grafica
* ETC

Existen 3 modelos para tratar de determinar cuando un algoritmo es mejor que otro:
* Empírico: Ejecutar ambos en espacios de trabajo similares (Benchmark)
* Simulacional: Simula datos distintos y trata de probar ambos algoritmos con todos los tipos de data posibles.
* Analítico: Es un modelo matemático que toma en cuenta el tiempo y el espacio consumidos por el algoritmo.
No hay uno mejor que otro, siempre dependerá del contexto en el que se este trabajando.

***
**Complejidad computacional**
***
Existen dos maneras de saber analíticamente que tan complejo es un algoritmo:
* Complejidad en tiempo
* Complejidad en espacio

****
**Complejidad en tiempo**
***
* Toma en cuenta cuanto tiempo toma en realizarse.
* Representa el algoritmo como función del dato de entrada
* Se centra en operaciones dominantes.
* Estima la cantidad de instrucciones elementarias