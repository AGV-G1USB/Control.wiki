Inicialmente, se crearon distintos vectores asociados al carro, de esta manera obtener los ángulos que necesita para orientarse.

El primer vector que se creó fue el vector director del robot, el cual tiene su origen en la parte trasera del robot y su final es en la parte delantera del robot. El segundo vector es aquel que tiene su origen, de igual manera, en la parte trasera del robot y su final es el primer punto de interés de la trayectoria que éste debe seguir.

![vCar y vPoint](https://github.com/AGV-G1USB/Control/blob/master/Vectores%20vCar%20y%20vPoint.PNG)

A partir de los vectores anteriores, se halló el ángulo existente entre ellos, valor que será la referencia para implementar el control, así compensar la alineación del carro para ir a punto del objetivo.

Para compensar la referencia, se utiliza el controlador PD, al tener el angulo calculado anteriormente, este se multiplica por una ganancia Kp, a este término de le suma la diferencia entre la referencia del ángulo obtenido para el punto en ese instante menos el ángulo obtenido en el punto anterior de la trayectoria, multiplicado por la ganancia Kd
``` Python
errorTetha*kp + abs(errorTetha-errorAnt)*kd
```
Por lo que el valor obtenido con la ecuación anterior, indicará la cantidad de PWM que debe tener el carro para dirigirse a la derecha o a la izquierda, según sea el caso.

Al tener estos valores, se procede a indicar los PWM, las direcciones y las distancias que tiene el robot para ir hacia adelante, hacia la derecha o izquierda:

### Para ir hacia adelante

Se tiene un rango de 14º, desde -7º hasta 7º, para que el carro se dirija hacia adelante

Solo llegará el PWN al COdeWarrior
Letra pwm dirección pwm dirección. 4 digitos de interés y una cabecera