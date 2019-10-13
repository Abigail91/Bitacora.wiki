### Martes 6
Un proceso es un programa que esta en ejecución. La forma en que está cargado depende del lenguaje de programación en el que se esta trabajando

***
**Stack**

***
Es una secciòn en la memoria para almacenar variables, se comporta de forma LIFO.
Està compuesto por un set de stack frames. Cada frame es una llamada a una función, cada vez que se llama a una funciòn se crea un stack frame y se inserta al stack. Cada vez que una función hace un return se quita el stack frame relacionado a esta.
Los stack frame deben contener al menos uno de estos:
* Variables dentro del ,método a llamar(Variables automáticas)
* Línea de la función(Donde debe hacer return)
* Parámetros de la función que esta llamando

En el stack el programador no debe gestionar la memoria de una forma directa,solo indirecta al llamar el método , el lo hace por usted. Es transparente.
 Cuando un stack frame sale del stack, todo el almacenamiento se libera automáticamente.
 Las variables en el stack tienen un límite definido para el tamaño de variables


***
**Heap**
***
Sección de la memoria para almacenar variables, no se gestiona por si mismo, el programador debe hacerlo.
Se debe interactuar directamente con el heap:
* Asignar memoria
* Liberar memoria
* Aumentar memoria

Esto lo hace mediante un api del lenguaje, por ejemplo en c :
* malloc() o calloc() para asignar 
* realloc() para reasignar o editar espacio
* free() para liberar espacio

***

Memory leak

***
Espacios de memoria  libres que se van quedando "botados"; esto hace que la memoria se fragmente

***
**¿Uso el heap o el stack?**

***
El heap se debe usar cuando:
* Se deben asignar largos bloques de memoria.
* Variables que se usarán por mucho tiempo
* Estructuras que crezcan dinamicamente

El stack se debe usar:
* Variables pequeñas
* Variables locales
* Variables que no crecen dinamicamente

***
**Ventajas y desventajas**
***
Heap:

####  + 
* El programador controla cuando se asigna memoria
* El tamaño de asignación de memoria es controlable

# _
* Más trabajo porque el programador debe gestionar la memoria
* El programador puede provocar errores

Stack:
####  +
* Las variables dependen de la ejecución del método
* Eficiente en tiempo y espacio
* Evita daños colaterales

# _
* Las variables solo existen en el scope del método
* No hay comunicación entre quien hace el llamado y el método donde se crearon las variables

***
**Punteros**
***
Cuando se crea una variable se le asigna un espacio en memoria. Un puntero es una variable que guarda el espacio en memoria de otra variable, pero no almacena su valor. Un puntero necesita la misma cantidad de memoria que un int, esta cantidad dependerá del lenguaje de programación que se este utilizando.