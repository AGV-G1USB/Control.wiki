El movimiento del vehículo depende de dos motores, si a estos se les aplica un voltaje de entrada equivalente, la respuesta de cada uno de ellos es diferente. 

Para que el vehículo se comporte de la manera deseada, se debe controlar este comportamiento. Por lo que, se debe realizar un modelo de control que sigue el siguiente esquema

![](https://github.com/AGV-G1USB/Control/blob/master/Modelo%20del%20motor%20DC.png)

La función de transferencia correspondiente viene dada como:

![](https://github.com/AGV-G1USB/Control/blob/master/Funcion%20de%20transferencia.png)

## **Modelo de cada uno de los parámetros:**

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

![ecuacion fem](https://github.com/AGV-G1USB/Control/blob/master/ecuacion%20de%20fem.png)

Y se conoce que la _fem_ es proporcional a la velocidad angular.

Por su parte, la velocidad angular se obtuvo aplicando voltajes al motor y contando las vueltas de la rueda por minuto, esto es un valor de frecuencia en [Rpm]. Por lo tanto, se realizó la conversión de unidades correspondientes para tener el valor de dicha frecuencia en [rad/s].

A partir de la ecuación anterior se construyeron las siguientes tablas para cada uno de los motores


![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Par%C3%A1metros%20para%20calcular%20Kv%20del%20motor%201.png)

**_Tabla 3. Parámetros para calcular Kv del motor 1_**

![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Par%C3%A1metros%20para%20calcular%20Kv%20del%20motor%202.png)

**_Tabla 4. Parámetros para calcular Kv del motor 2_**

Se realizó una aproximación lineal entre la fem y la velocidad angular se obtuvieron las siguientes gráficas.

![constante proporción Kv Motor rojo](https://github.com/AGV-G1USB/Control/blob/master/Grafico%20Aproximaci%C3%B3n%20lineal%20de%20la%20constante%20proporci%C3%B3n%20Kv%20(Motor%201).png)

![constante proporción Kv Motor verde](https://github.com/AGV-G1USB/Control/blob/master/Grafico%20Aproximaci%C3%B3n%20lineal%20de%20la%20constante%20proporci%C3%B3n%20Kv%20(Motor%202).png)


La pendiente de ambas rectas es el valor de la constante de proporción Kv de cada motor.

![constante Kv de cada motor](https://github.com/AGV-G1USB/Control/blob/master/constante%20de%20proporci%C3%B3n%20Kv%20de%20cada%20motor.png)

### Inercia total del sistema:
De los datos del fabricante de los motores, se obtuvo el valor de la inercia nominal. El valor total de la inercia es:

![valor inercia](https://github.com/AGV-G1USB/Control/blob/master/Valor%20de%20la%20inercia.png)

Se puede observar que es este valor es despreciable comparado con otros parámetros de la función de transferencia.


### Fricción viscosa:
Despreciando la inercia y despejando la fricción viscosa de la función de transferencia se tiene que:

![friccion viscosa](https://github.com/AGV-G1USB/Control/blob/master/Friccion%20viscosa.png)

Con esta ecuación se realizaron cálculos para cada voltaje de entrada y se realizó el promedio de los resultados para obtener así el valor de Bm.

![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Fricci%C3%B3n%20viscosa%20del%20motor%201.png)

![](https://github.com/AGV-G1USB/Control/blob/master/Tabla%20Fricci%C3%B3n%20viscosa%20del%20motor%202.png)

Con todos los resultados obtenidos para cada uno de los motores, se tienen las siguientes funciones de transferencia:

Para el motor 1:

![](https://github.com/AGV-G1USB/Control/blob/master/Funcion%20de%20transferencia%20motor%201.png)

Para el motor 2:

![](https://github.com/AGV-G1USB/Control/blob/master/Funcion%20de%20transferencia%20motor%202.png)

Para cada una de estas funciones de transferencia se realizaron gráficas que permiten observar el comportamiento de los respectivos sistemas, utilizando como entrada un escalón unitario.

![](https://github.com/AGV-G1USB/Control/blob/master/Respuesta%20al%20escal%C3%B3n%20del%20sistema%20modelado%20para%20el%20motor%201.png)

![](https://github.com/AGV-G1USB/Control/blob/master/Respuesta%20al%20escal%C3%B3n%20del%20sistema%20modelado%20para%20el%20motor%202.png)

### ***Configuración de los PWM:***

Para suministrar voltaje al motor, se hizo uso del microcontrolador y del driver L293D. Este driver puede entregar hasta 5V, mientras que el ciclo de trabajo del PWM es entregado por el microcontrolador. 

El driver cuenta con un habilitador (Enable) que consta de un bit e indica cuál debe ser la dirección de giro de los motores. El estado del bit es editado dentro del microcontrolador. Por lo tanto, cuando el bit tiene un valor bajo lógico, el motor debe girar hacia adelante (La dirección se define por la posición vehículo), y si el bit tiene un valor lógico alto, el motor debe girar hacia atrás o en retroceso.

![](https://github.com/AGV-G1USB/Control/blob/master/Figura%20del%20PWM%20al%2050%25.png)

El habilitador define la referencia del PWM. Esta referencia se debe conocer para poder realizar modificaciones en el ancho de pulso (Duty).

Para trabajar de una manera óptima, se fijó el período del PWM a 1ms. A esta frecuencia [1Khz] los motores tienen un buen comportamiento.

Debido a que los motores que se utilizan en el vehículo asimilan un máximo de 3V, el ancho de pulso en estado alto no debe sobrepasar el 60% del período del PWM, ya que el voltaje que pueden suministrar los drivers es de 5V (El 60% de 5V equivale a 3V).

Para editar el porcentaje del ancho de pulso en el PWM existe una función en Processor Expert que recibe como parámetros la cantidad de micro-segundos que se desean introducir. Esta función se llama “setDutyUS()”.

Esta función, naturalmente, introduce tiempo al ancho de pulso en estado bajo, pero como se trabajó con voltajes de referencia (Habilitadores), el PWM se puede invertir. Es decir, si el motor al cual se le suministra el voltaje con el PWM tiene el habilitador en estado bajo (0), la función introduce tiempo al estado bajo del PWM. En el caso contrario, si el habilitador está en estado alto (1), la función introduce tiempo al estado alto del PWM.

Una vez entendido este proceso, se realizaron las siguientes tablas para cada motor. 

![PWM1](https://github.com/AGV-G1USB/Control/blob/master/Control%20PWM%20para%20el%20motor%201.PNG)
![PWM2](https://github.com/AGV-G1USB/Control/blob/master/Control%20PWM%20para%20el%20motor%202.PNG)

Con estas tablas se construyeron funciones para simular un control proporcional cuya entrada es la velocidad angular y su salida es el voltaje que se debe suministrar a los motores. 

![](https://github.com/AGV-G1USB/Control/blob/master/L%C3%ADnea%20de%20tendencia%20del%20control%20proporcional%20(Motor%201%20hacia%20adelante).PNG)
![](https://github.com/AGV-G1USB/Control/blob/master/L%C3%ADnea%20de%20tendencia%20del%20control%20proporcional%20(Motor%201%20hacia%20atras).PNG)
![](https://github.com/AGV-G1USB/Control/blob/master/L%C3%ADnea%20de%20tendencia%20del%20control%20proporcional%20(Motor%202%20hacia%20adelante).PNG)
![](https://github.com/AGV-G1USB/Control/blob/master/L%C3%ADnea%20de%20tendencia%20del%20control%20proporcional%20(Motor%202%20hacia%20atras).PNG)


La [implementación del control](https://github.com/AGV-G1USB/Firmware/tree/master/Primera%20entrega) se realizó en CodeWarrior, a continuación se muestra una parte del código realizado:
``` C
void control(int mx, int dist){
	
	int looking = 0, mxRef = 40, kp = 9, error = 0, front = 0; 
	int error_ANT;
	int PWM_MAX=750;
	int PWM_MIN=250;
	int PWM_init = 500, PWM = 0;
	
	error = kp*(mxRef-mx);
	PWM = PWM_init + error;
	if(front == 1){
		movSharp(dist);
		front=0;
		return;
	}
	if(mx != 0 && front == 0){
		if(error<-5 || error>5){
			if(PWM<PWM_MIN){
				PWM = PWM_MIN;
			}
			if(PWM>PWM_MAX){
				PWM = PWM_MAX;
			}
			error_ANT = error;
			Bit2_PutVal(0);	
			Bit1_PutVal(0);
			PWM1_SetDutyUS(550);
			PWM2_SetDutyUS(PWM);
			return;
		}else{
			front=1;
			return;
		}
	}else{
		if(error_ANT < 0){
			looking = 0;
		}else{
			looking = 1;
		}
		lookingMove(looking);
	}
}
```


[Regresar a la página anterior](https://github.com/AGV-G1USB/Control/wiki)
