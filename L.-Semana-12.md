### Martes 8

Se hizo una actividad en parejas para investigar diferentes tipos de raid y luego explicarlos al grupo con una actividad.

**Resumen de los conceptos vistos**

***

RAID

***

RAID: redundant array of independent disks.
Stripping: Dividir logicamente un programa.
Mirroring: Replicar la misma data en distintos discos.
Redundancia: Capacidad de un sistema para reponer errores.



#### RAID 0
* Tiene Stripping a nivel de bloques.
* No tiene paridad.
* No tiene mirroring.
* No tiene redundancia.
* Permite acceso en paralelo.
* Necesita minimo 2 discos.

#### RAID 1
* Si tiene mirroring.
* Se pueden desactivar y activar discos, pero aunque esten desactivos igual guardan información.
* Deben tener el mismo tamaño, para no desperdiciar espacio del disco más grande.

#### RAID 3

* Divide los datos en bytes en vez de bloques.
* Se usa para transferencia de videos o imagenes.
* Casi no se usa.
* Necesita al menos 3 discos.

#### RAID 4
* Se divide en bloques.
* Tiene un disco para la paridad.
* Su acceso es independiente.
* Necesita al menos 3 discos.
* Tiene volumenes dinamicos.
* Los procesos de escritura es lenta.
* Se usa cuando se guardan archivos muy grandes.

#### RAID 5
* Divide las paridades entre todos los discos
* Es el más usado.
* Se necesitan al menos 3 discos



### Jueves 10
Realizamos el quiz correspondiente.
Trabajamos en grupo para comparar los tipos de RAID.

<table>
  <tr>
    <td>Nombre</td>
    <td>Redundancia</td>
    <td>Stripping</td>
    <td>Paridad</td>
    <td>Mirroring</td>
    <td>Cantidad minima de discos</td>
  </tr>
  <tr>
    <td>RAID 0</td>
    <td>No</td>
    <td>Si</td>
    <td>No</td>
    <td>No</td>
    <td>2</td>
  </tr>
 <tr>
    <td>RAID 1</td>
    <td>Si</td>
    <td>No</td>
    <td>No</td>
    <td>Si</td>
<td>2</td>
  </tr>
<tr>
    <td>RAID 2</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
    <td>No</td>
    <td>3</td>
  </tr>
 <tr>
    <td>RAID 3</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
    <td>No</td>
    <td>3</td>
  </tr>
 <tr>
    <td>RAID 4</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
<td>3</td>
  </tr>
 <tr>
    <td>RAID 5</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
    <td>Si</td>
<td>2</td>
  </tr>
</table>

**RAID 2**

* No es muy común.
* Los discos deben girar de forma sincronizada.
* Se empieza a utilizar el bit de paridad.
* Tiene discos para datos y discos para paridad.

**RAID 5**
* Stripping a nivel de bloque.
* Paridad distribuidad.
* Datos se distribuyen en los discos.
* Tolerancia a fallas.
* Buen rendimiento.
* Buena redundancia.
* Rapida lectura.
* Escritura lenta.
* Espacio disponible es igual a la cantidad de discos menos uno.
* Entre más discos se usen, más eficiente sera el sistema de almacenamiento sin perdida de información.
* Es más lento  si hay errorpor que se debe reconstruir la información.
* XOR es la técnica usada para recontruir datos.

<table>
 <tr>
    <td>Input 1</td>
    <td>Input 2</td>
    <td>Output</td>
     </tr>
  <tr>
    <td>0</td>
    <td>0</td>
    <td>0</td>
     </tr>
 <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
<tr>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
 <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
  </tr>
 
</table>

**RAID 6**

* Paridad
* Resistencia a fallos
* Stripping en bloques
* Doble paridad