### Martes 17

**Resumen de temas vistos.**

***

Calidad en el software

***

#### QA

Busca la calidad en el proceso de producción, para procurar que el producto final sea lo esperado, y cumpla con ciertos estandares.

#### QC
Evalua la calidad de un producto acabado para saber si cumple con lo establecido.

#### Testing

Acción de evaluar el producto con pruebas para saber que cumple con lo requerido, es una manera de hacer QC.


La calidad de un producto se mide se cumple con algún estandar, el más usado actualmente es ISO.

**Requerimiento funcional**

Características que debe tener nuestro producto final.

**Requerimiento no funcional**

Archivos de calidad, atributos de calidad. 


ISO

Se divide en:
 * Metricas extremas.
*  Metricas internas.
*  Modelo calidad
*  Calidad de las métricas.

Esta enfocado en el producto no en el proceso.

El modelo define atributos internos y externos de calidad .



Atributos relacionados con funcionalidad:
* Confiabilidad: Como el software mantiene cierto comportamiento aun sin condiciones adecuadas.
* Usabilidad:  Que tan difícil es entender un sistema.
* Eficiencia: Cuantos recursos utiliza.
* Mantenibilidad: Que tan facil es darle mantenimiento al programa sin que se dañe.
* Portabilidad: Como el sistema se traslada de ambiente o SO.

Si el software no tiene estos atributos  se vuelve complejo, los cambios son riesgosos y lentos.

#### Pruebas de caja negra

No se ve lo que hay dentro del sistema, solo se analiza la salida ante un conjunto de entradas.


#### Pruebas de caja blanca

Se prueba el sistema con la mayor cantidad de entradas posible.
Tipos de pruebas:
* Pruebas unitarias
* Pruebas de integración
* Pruebas del sistema.

#### Pruebas unitarias

Son unas cuantas líneas de codigo utilizadas para verificar errores en un programa, debe ser automatizada y repetible. Debe ser fácil de implementar y ejecutar, tan fácil como darle clic a un botón.

Indicadores de que el software empieza a "apestar ":

* Fragilidad : Tiende a dañarse con solo un cambio.
* Inmovilidad : Parte de un sistema podría ser reutilizado pero puede ser riesgoso y complicado.
* Viscosidad : Hacer las cosas correctas es más dificil.
* Complejidad ineccesaria : Contiene elementos que no son necesarios.
* Repetición ineccesaria : Montón de código que se puede centralizar en un solo lugar.
* Opacidad: El código es dificil de entender y no expresa su intención real.


## Jueves 19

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



