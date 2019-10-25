## Jueves 24

Se hicierón grupos la clase anterior para realizar presentaciones sobre los algoritmos de compresión. Se realizarón estas expocisiones.

**Resumen de temas vistos.**

***

LZ77

***

* Conocido como lZ1. 
* Algoritmo sin perdida.
* Se usa como base de otros algoritmos.
* Es facil de utilizar.
* Como funciona:
* Tiene 2 buffer, el de anticipacion y el de busqueda.
* Da un resultado con un diccionaio de resultados.
* Este contiene la cantidad de veces que aparece un caracter y su caracter siguiente.
* Para descomprimirlo toma el diccionario y lo traduce de nuevo a la información original.
* (x,y,z)
* x Cantidad de espacios que debe devolverse.
* y Caracteres que debe reescribir a partir del movimiento anterior.
* z Caracter nuevo a escribir.

***

LZ78

***
* Es un algoritmo de compresión sin perdida.
* Es una mejora del LZ77
* Fue la base para el LZW
* Es un diccionaroa explicíto
* Logran la compresión al reemplazar las ocurrencias repetidas de datos con referencias a un diccionario que se basa en el flujo de datos de entrada.
* Las cadenas se almacenan en el diccionario en orden inverso.

***

LZW

***

* Algoritmo de compresión sin perdida
* Versión mejorada del LZ78
* Toma todos los caracteres que aparecen en el archivo y los organiza en un diccionario que va de 0 a 255.
* Decodificar los codigos para pasarlos a los caracteres iniciales.
* Se utilizo para los gif.
* Comprime aproximadamente a la mitad del tamaño del archivo.
* Se van concatenando caracteres concecutivos si están repetidos para llenar el diccionario.

