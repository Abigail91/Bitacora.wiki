### Martes 1
El profesor nos explico la especificación del proyecto numero 2.

**Resumen de los conceptos vistos**

***
Estructuras de almacenamiento externo

***
Se clasifican en primarios, secundarios y perifericos.

#### Primarios
* Son volatiles
* Tienen poca capacidad de almacenamiento.
* Son más rapidas.
* Un ejemplo es la memoria RAM.

#### Secundarios
* Su información es persistente.
* Su capacidad de almacenamiento es mayor.
* Son mas lentos
* Algunos Ejemplos:
    1. Disquetes.
    2. Discos compactos.
    3. Discos duros.
    4. Cintas magnéticas.

***

Disco Duro


***
Es una unidad de almacenamiento externo que almacena información en platos rígidos que rotan rapidamente y tienen superficies magneticas. Es una unidad sellada que contiene cierta cantidad de platos en una pila. Además tiene cabezas de lectura y escritura electromagnéticas que están por encima y por debajo de cada plato. 

Son unidades de acceso directo, esto significa que se puede acceder a cualquier bloque de información tardando la misma cantidad de tiempo.

#### Platos

Son circulares, metalicos , estan montados en un eje fijo, generalmente son de aluminio o substracto de vidrio y cubierto con una capa de oxido ferroso.

#### Pistas

 Cada plato esta dividido en miles de centros concentricos llamados pistasy ahí se guarda la información. La pista más hacia afuera es la pista 0. 
   Cada pista puede guardar miles de bytes, hay pistas por ambos lados del plato.


#### Sectores

 Cada pista se divide en sectores , que es la unidad basica de almacenamiento, cada sector puede almacenar alrededor de 512 bytes.
 Un poco de bytes adicionales son necesarios para tener una estructura de control, para detectar errores y saber donde termina e inicia un sector.

#### Cluster
Los sectores se agrupan en clusters.

#### Cabezas

Son una interfaz entre las superficies magneticas del disco donde se almacena información y los componentes electronicos del disco.
Convierte pulsos magneticos en 1 y 0 y viceversa.

#### Cilindro

El conjunto de las pistas X de todos los discos se conoce con el cilindro X.

### Jueves 3

**Resumen de temas vistos**

***

IDE

***

IDE: Integrated Drive Electronics

Es un estándar de interfaces para la conexión de dispositivos de almacenamiento masivo de datos y unidades de discos ópticos.

Incluye la interfaz ATA, luego salio el SATA(Serial ATA), entonces ATA paso a ser PATA(Parallel ATA) para evitar confusiones.

***

SCSI

***

Conjunto de estandares para conectar un computador con un dispositivo. Las versiones más actuales son SAS, versión serial de SCSI, aún hoy en día se utilizan.


***
Arreglo de discos

***
Varios discos duros que aunque no estan físicamente en el mismo lugar trabajan en conjunto.

***
Data Stripping

***
Técnica de dividir un archivo en varios bloques logicos.


***

Mirroring

***
Replicar discos duros en espacios físicos diferentes para garantizar continuidad.


***

Bit de chequeo o paridad

***
Se agrega al final de una cadena binaria, indica si el número de bits de la cadena es par o impar, se utiliza para encontrar errores, pero es muy basico y muy facil hacer que falle.

* Bit de paridad par : es 1 si el numero de unos es impar.
* Bit de paridad impar : es 1 si el numero de 1 es par.