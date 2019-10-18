## Martes 15 Octubre 
Paso un compañero al frente a darnos un resumen de la materia vista hasta el momento. Además dividimos en grupos para encontrar diferencia en una imagen.

**Resumen de temas vistos**

***

RAID 10

***

Es RAID 1+0
* Es una combinación entre las funcionalidades del RAID 1 y el RAID 0.
* Tiene stripping.
* Tiene mirroring.
* Ocupa minimo 4 discos.
* Consume muchos recursos.
* Casi no se usa.
* Tolerancia a fallos.

***
File System

***
#### Archivos

* Los archivos son una abstracción de la información guardada en el disco duro.
* Son unidades logicas de información creadas por procesos(programas).
* Un disco puede tener miles o millones de archivos.
* Cada archivo es independiente de otro.
* Almacenan metadata.
* La información de los archivos debe ser persistente, que ningún otro proceso pueda afectar el archivo.
* La parte del sistema operativo que me permite interactuar con los archivos es el File System.
* Nos provee una forma de almacenar información en el disco para leerla o escribir.
* Oculta detalles de como y donde está almacenada la información y como el dico duro trabaja con estos.
* Existen 3 formas comunes para estructurar un archivo:
    1. Byte de secuencia.
    2. Records de tamaño fijo.
    3. Árbol de records.

Existen varios tipos de sistemas de archivos:
    1. Ext2, Ext3 (Linux).
    2. NTFS(Windows).
    3. FAT,FAT32(DOS, Windows).
    4. CDFS(CD Rom).
    5. Otros.

Los programadores usan un API del sistema operativo para poder accesar al sistema de archivos.

Requerimientos de un File System:

    1. Persistencia.
    2. Velocidad.
    3. Tamaño.
    4. Poder compartir información.
    5. Protección.
    6. Facil de usar.
    7. Acceso aleatorio.

***

Disco

***

 Permite almacenamiento persistente.

***

Bloque o sector

***

 La unidad más pequeña de lectura y escritura en un disco. Siempre son del mismo tamaño.

***

Partición


***
Subconjunto de bloque para almacenar memoria.

***
Volumen

***
Nombre de una colección de bloques o una partición.


***

Byte de secuencia.

***
* Archivo sin estructura.
* El sistema operativo no sabe ni le importa lo que esta en el archivo, solo ve bytes.
* Maxima flexibilidad, el sistema operativo no interviene en nada.
* Son archivos planos.
* Cualquier significado debe ser establecido por el usuario.
* Ejemplo: Unix.
* Es más antiguo y Windows en versiones viejas.

***
Records de tamaño fijo.

***
* Conjunto de records.
* Cada record debe tener el mismo tamaño.
* El conjunto de records forma un archivo.
* Se usa en mainframes.


***
Árbol de records de secuencia.

***
* Los records no deben ser del mismo tamaño pero deben tener un key.
* Permite busquedas rapidas de keys especificas.
* Sigue la estructura de un arbol B+.
* Se implemento primeramente en S-Dos.
* Mejora el rendimiento de busquedas

***

Tipos de archivos

***


#### Archivos regulares

Tienen Información del usuario.

#### Directorios

* Archivos del sistema que permite mantener una estructura en el file system.
* Sirve para determinar donde están almacenados los archivos.
* Permite accesar de forma más facil a los archivos.
* Un árbol de directorios nos permite tener varios directorios almacenados de la mejor manera, para mejorar el acceso a la información.

#### Archivos de caracteres especiales.

Se relacionan con los input y output del computador, nos permite interactuar con estos dispositivos.

#### Archivos binarios.

Son los archivos de ejecución de los programas.

***

Formas de acceder a los archivos.

***

#### Acceso secuencial.

* Se implemento en los primeros SO.
* Se deben recorrer uno en uno, en orden para poder llegar al que se necesita.
* Se usaba con cintas magneticas.

#### Acceso aleatorio

* Se incorpora al incorporar los discos duros.
* Se puede accesar a cualquier dato sin tener que ir en orden.
* Las bases de datos funcional con esta forma de acceso de archivos.

***

Layout


***
 #### Sector 0 

  Es el Master Boot Record(MBR), este guarda la información de inicio y Boot de la computadora.
 Todas las particiones deben de tener datos de Booteo.

#### Superbloque.

Tiene parametros del file system

#### I-Nodos

* Almacena la meta data de cada archivo.
* Asocia cada archivo con una estructura de datos en la cual se almacenan  los atributos y la dirección del disco donde se encuentra.
* 12 punteros a bloques de datos.
* El puntero número 13 es un puntero indirecto,contiene un puntero que apunta a un bloque de data.
* 14 es un doble puntero indirecto.
* 15 es un triple puntero indirecto.
* La principal ventaja es que el i-nodo solo necesita estar en memoria cuando el archivo correspondiente esta abierto.


#### Asignación contigua.

* Se manejan los bloques de un programa como si fuera un arreglo, todos los bloques de un programa deben estar juntos.
* El principal problema es la fragmentación.

#### Asignación como Lista Enlazada

* Mantiene los bloques del programa almacenados en una estructura como la de las listas enlazadas.
* Su principal problema es que se pierde el acceso aleatorio.

## Jueves 17

***

Compresión

***
Disminuye la cantidad de recursos para guardar o transmitir archivos.
Proceso de reducir el tamaño de un archivo de datos.

* Compresión con perdida.
La información original se pierde, no se puede regenerar a partir de los datos comprimidos.
Los algoritmos con perdida, permiten aproximaciones no exactas de la información original.
Con un buen diseño de estos algoritmos se vuelve casi imperceptible la degradación de la información.
Es más utilizada en datos multimedia.

* Compresión sin perdida.
Estos algoritmos permiten que la data original pueda ser recuperada a partir de la data comprimida.

  1. Huffman Code
* Es el componente que más prevalece en la actualidad.
* Asigna codigos binarios, lo más cortos posibles a aquellos simbolos que más se repiten en la data.
* A los simbolos que menos aparecen, se les asignan cadenas binarias más largas.
* El primer paso es para los datos que se quieren comprimir, hacer estadisticas de la cantidad de veces que aparecen.
* Se agrupan en orden en una lista de acuerdo a la probabilidad de que estos aparezcan en la data.
* Construye un árbol binario.
* Si la lista contiene solo un nodo se acaba.
* Si no se eligen los 2 nodos con la menor probabilidad de que aparezcan.
* Con estos dos nodos se crea un nuevo nodo, sumando la cantidad de apariciones de ambos nodos.
* Agrego el nuevo nodo a la lista enlazada, reemplazando los dos anteriores. 
* Asigna 0 y 1.
* 0 a la izquierda.
* 1 a la derecha.
Para la descompresión cada vez que llega a un nodo hoja verifica el codigo y lo pasa al simbolo correspondiente.


