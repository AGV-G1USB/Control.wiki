Inicialmente, se crearon distintos vectores asociados al carro, de esta manera obtener los ángulos que necesita para orientarse.

El primer vector que se creó fue el vector director del robot, el cual tiene su origen en la parte trasera del robot y su final es en la parte delantera del robot. El segundo vector es aquel que tiene su origen, de igual manera, en la parte trasera del robot y su final es el primer punto de interés de la trayectoria que éste debe seguir.

![vCar y vPoint](https://github.com/AGV-G1USB/Control/blob/master/Vectores%20vCar%20y%20vPoint.PNG)

A partir de los vectores anteriores, se halló el ángulo existente entre ellos, valor que será la referencia para implementar el control, así compensar la alineación del carro para ir a punto del objetivo.

``` Python
errorTetha = vCar.angle_to(vPoint)
```

Para compensar la referencia, se utiliza el controlador PD, al tener el angulo calculado anteriormente, este se multiplica por una ganancia Kp, a este término de le suma la diferencia entre la referencia del ángulo obtenido para el punto en ese instante menos el ángulo obtenido en el punto anterior de la trayectoria, multiplicado por la ganancia Kd
``` Python
errorTetha*kp + abs(errorTetha-errorAnt)*kd
```
Por lo que el valor obtenido con la ecuación anterior, indicará la cantidad de PWM que debe tener el carro para dirigirse a la derecha o a la izquierda, según sea el caso.

Al tener estos valores, se procede a indicar los PWM, las direcciones y las distancias que tiene el robot para ir hacia adelante, hacia la derecha o izquierda:

### Para ir hacia adelante

Se tiene un rango de 14º, desde -7º hasta 7º, para que el carro se dirija hacia adelante y las direcciones de las dos ruedas se coloca en cero, es decir, el bit se asigna en cero, para que estas giren hacia adelante. Luego, se fija el estado de control que se desea para la próxima ejecución. Por último, se guardan los valores de los PWM y dirección, para mandarlos vía Bluetooth hacia el CodeWarrior.

### Para ir hacia la izquierda

El ángulo en este caso debe ser mayor o igual a 10º, por lo que al PWM de la derecha se le suma el valor obtenido por el controlador y al PWM de la izquierda se le resta dicho valor. A su vez, la dirección de la rueda derecha se debe colocar en 0 y la izquierda en 1, se colocan con valores distintos para que esta cruce hacia la dirección deseada
``` Python
            pwm1 = pwm1 + pwmDif
            pwm2 = pwm2 - pwmDif
            direction1 = 0
            direction2 = 1     
```
### Para ir hacia la derecha

El ángulo en este caso debe ser menor o igual a -10º, por lo que al PWM de la derecha se le resta el valor obtenido por el controlador y al PWM de la izquierda se le suma dicho valor. A su vez, la dirección de la rueda derecha se debe colocar en 1 y la izquierda en 0, se colocan con valores distintos para que esta cruce hacia la dirección deseada
``` Python
            pwm1 = pwm1 - pwmDif
            pwm2 = pwm2 + pwmDif
            direction1 = 1
            direction2 = 0     
```
### Uso del bit

Se tienen dos estados de control (1 y 0), uno para calcular la distancia y otro para calcular el ángulo. 

Si se desea ir hacia adelante, el control dominante en este caso sería la distancia, _bit_ en "cero", por lo que cuando el carro alcance un punto crítico en la distancia, es decir, un punto en el cual deba cambiar de dirección, este _bit_ cambie su estado a "uno" y se ejecute el control del ángulo.

![bit](https://github.com/AGV-G1USB/Control/blob/master/Descripcion%20de%20la%20variable%20Bit.PNG)

###
Los PWM no están limitados, ya que se está trabajando entre 40% y 75% de PWM y con el control implementado estos valores no se sobrepasan.

[Regresar al Control](https://github.com/AGV-G1USB/Control/wiki)

[Regresar al Motion Planning](https://github.com/AGV-G1USB/MotionPlanning/wiki)