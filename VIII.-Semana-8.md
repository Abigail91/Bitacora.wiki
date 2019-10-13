### Martes 10
**Resumen de temas vistos**

***

¿Planeo o programo? 

***

No se puede dedicar la mayor parte del tiempo a hacer solo una cosa, hay que llegar a un balance porque así como es importante programar, igual de importante es planear lo que se va a programar, para poder avanzar en el proyecto con orden, sabiendo que es lo que se va a realizar después de cada tarea terminada.


***
Conceptos básicos de Programación Orientada a Objetos

***

* Objeto: ente abstracto que permite separar los diferentes componentes de un programa, simplificando así su elaboración, depuración y posteriores mejoras.
* Interfaz de un objeto: metodos públicos. 
* Firma de un objeto: Nombre, Tipo de entrada y tipo de salida.
* Clase : define los atributos y la interfaz de un objeto.
* Un objeto se crea instanciando una clase.
* Herencia :crear una clase hija basándose en una padre.
* Clase abstracta : interfaz común para subclases concretas, las abstractas no se instancian,sólo las concretas.
* Override:tomar un método de la clase padre y hacerle cambios, agregarle funcionalidad.
* Overload sobrecarga: se llama igual pero con diferentes parámetros. 
* Polimorfismo : tratar clases hijas como padres. 
* Composición : rehusar funcionalidades uniendo objetos.
* Acoplamiento : grado de dependencia entre dos clases, usar métodos de otras clases.
* Cohesión :elementos de la clase relacionados entre si. 

### Jueves 12

Realizamos el Quiz número 4




#### Resumen de temas vistos

***
¿Por que se modela?

***

Porque es una técnica aceptada en ingeniería y hace que el trabajo sea más eficiente, y se pueda aprovechar mejor el tiempo. Un modelo es una simplificación de la realidad (abstracción).


***
Diagramas UML

***

**Diagrama de casos de uso**

Captura el comportamiento del sistema, subsistema, clase o componente visto por el usuario.
Particiona el sistema en pequeñas transacciones.

* **Especificación del caso de uso.**
Flujo básico del caso de uso entre los actores se puede representar mediante un diagrama.

* **Relaciones entre casos de uso.**

    1. include: un caso de uso depende de otro, uno debe ejecutarse si el que lo incluye se ejecuta
    2. extend: la dependencia no es total, a veces se puede ejecutar y en otras ocaciones no
    3. Herencia: los casos de uso también pueden tener herencia.

**Diagrama de clases**
* se conoce como vista estática.
* Incluye tanto la estructura de los datos como sus operaciones
* No contiene información del tiempo de ejecución
* Contiene el nombre,atributos y métodos.
* Relaciones entre clases:
   1. Multiplicidad: una a muchos, muchos a una, etc.
   2. Reflexión: una clase se relaciona con ella misma.
   3. Agregación: relación débil, puede existir una clase sin necesidad de que existan las otras.
   4. Composición: relación fuerte-> Si elimino al contenedor se van los contenidos.
   5. Generación -> Herencia

**Diagrama de componentes**
* Es un diagrama de modulo del sistema.
* Establece la relación entre los módulos.

**Diagrama de despliegue**

Paquetes o librerías que se deben instalar para poder correr el programa.

**Diagrama de secuencia**

Muestra la interacción de un conjunto de objetos de una aplicación a través del tiempo, en el cual se indicaran los módulos o clases que formaran parte del programa y las llamadas que se hacen cada uno de ellos para realizar una tarea determinada, por esta razón permite observar la perspectiva cronológica de las interacciones.
 
Modela la interacción entre objetos.

***

Patrones de diseño

***


* Un patrón de diseño es una solución reutilazable en un problema común con un contexto específico
* Contiene la descripción de la comunicación entre objetos y clases para solucionar un problema
* Es una solución probada para un problema.
* Son conocidos mundialmente
* Tienen nombre, problema, solución y consecuencias.
    1. Nombre: debe ser corto y describe el objetivo
    2. Problema: Describe cuando aplica el patrón.
    3. Solución:comunicación entre objetos y clases para solucionar el problema
    4. Consecuencias: pros y contras del patrón
* Tiene propósitos y alcances
  Propósitos
      1. Creacionales: como se debe crear el objeto.
      2. Estructurales: Composición entre clases o objetos.
      3. Comportamiento: Nos dicen como la interacción entre clases u objetos nos permiten agregar nuevas funcionalidades al programa.
* Algunos patrones de diseño:
    1. Builder
    2. Facade
    3. Adapter
    4. Observer
