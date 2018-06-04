El movimiento del vehículo depende de dos motores, si a estos se les aplica un voltaje de entrada equivalente, la respuesta de cada uno de ellos es diferente. 

Para que el vehículo se comporte de la manera deseada, se debe controlar este comportamiento. Por lo que, se debe realizar un modelo de control que sigue el siguiente esquema

![](https://github.com/AGV-G1USB/Control/blob/master/Modelo%20del%20motor%20DC.png)

La función de transferencia correspondiente viene dada como:

![](https://github.com/AGV-G1USB/Control/blob/master/Funcion%20de%20transferencia.png)

## **Modelo de cada uno de los parámetros**:

### Resistencia de armadura:
Para obtener el valor de la resistencia de armadura, se hizo uso de la fuente de voltaje directo del laboratorio que cuenta con un medidor de corriente. Tomando en cuenta que la inductancia del motor se comporta como un corto circuito después de un tiempo de operación, se aplicó una serie de voltajes con valor bajo para que el motor no se moviera y se midió la corriente consumida. Por ley de ohm se obtuvo la resistencia de armadura. 

![](https://github.com/AGV-G1USB/Control/blob/master/medidas%20para%20la%20resistencia%20de%20armadura%20del%20motor%201.png)

**_Tabla 1. Mediciones para calcular la resistencia de armadura del motor 1_**


![](https://github.com/AGV-G1USB/Control/blob/master/medidas%20para%20la%20resistencia%20de%20armadura%20del%20motor%202.png)

**_Tabla 2. Mediciones para calcular la resistencia de armadura del motor 2_**

![](https://github.com/AGV-G1USB/Control/blob/master/grafico%20aproximaci%C3%B3n%20lineal%20de%20la%20resistencia%20de%20armadura%20(Motor%201).png)

![](https://github.com/AGV-G1USB/Control/blob/master/grafico%20aproximaci%C3%B3n%20lineal%20de%20la%20resistencia%20de%20armadura%20(Motor%202).png)

El valor de la resistencia de armadura para ambos motores está dado por la pendiente de las rectas que se muestran en la **_Figura 2_** y **_Figura 3_**.

R1=1.617Ω     y      R2=1.619Ω  

### Inductancia de acople:
El valor de la inductancia de acople se obtuvo con una medición directa con instrumentos de medición cedidos por el laboratorio.

L1=249µH     y      L2=243µH 

### Constante de proporcionalidad Kv=Ki:
Realizando el recorrido de la malla en el circuito planteado en la **_Figura 1_**, asumiendo la inductancia de acople como un corto circuito, se obtiene que:

_fem=Vm-(Im∙Ra)_

Y se conoce que la _fem_ es proporcional a la velocidad angular.

Por su parte, la velocidad angular se obtuvo aplicando voltajes al motor y contando las vueltas de la rueda por minuto, esto es un valor de frecuencia en [Rpm]. Por lo tanto, se realizó la conversión de unidades correspondientes para tener el valor de dicha frecuencia en [rad/s].

A partir de la ecuación anterior se construyeron las siguientes tablas para cada uno de los motores


![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Par%C3%A1metros%20para%20calcular%20Kv%20del%20motor%201.png)

**_Tabla 3. Parámetros para calcular Kv del motor 1_**

![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Par%C3%A1metros%20para%20calcular%20Kv%20del%20motor%202.png)

**_Tabla 4. Parámetros para calcular Kv del motor 2_**

Se realizó una aproximación lineal entre la fem y la velocidad angular se obtuvieron las siguientes gráficas.



La pendiente de ambas rectas es el valor de la constante de proporción Kv de cada motor.

Kv1=0.2121    y      Kv2=0.2304

### Inercia total del sistema:
De los datos del fabricante de los motores, se obtuvo el valor de la inercia nominal. El valor total de la inercia es:


Se puede observar que es este valor es despreciable comparado con otros parámetros de la función de transferencia.


### Fricción viscosa:
Despreciando la inercia y despejando la fricción viscosa de la función de transferencia se tiene que:


Con esta ecuación se realizaron cálculos para cada voltaje de entrada y se realizó el promedio de los resultados para obtener así el valor de Bm.

