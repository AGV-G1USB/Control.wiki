Para comprobar la comunicación entre la computadora y el DEMOQE128, se procedió a realizar una especie de videojuego, es decir, se realizó el manejo del carro a través del teclado utilizando Realterm y se utilizó el mismo control empleado en la [primera entrega](https://github.com/AGV-G1USB/Control/wiki/Modelado-de-Control-Primera-Entrega).

Se utilizaron las siguientes letras para indicarle al robot hacia dónde dirigirse:
* a - izquierda.
* s - atrás.
* d - derecha.
* w - adelante.
Y el espacio para detenerse.

``` C
 if(band == 'w' || band == 'W'){
	Bit1_PutVal(0);
	Bit2_PutVal(0);
	PWM1_SetDutyUS(650);
	PWM2_SetDutyUS(550);		
	sendComand(start, sizeof(start), 0);
}else if(band == 's' || band == 'S'){
	Bit1_PutVal(1);
	Bit2_PutVal(1);
	PWM1_SetDutyUS(450);
	PWM2_SetDutyUS(500);
	sendComand(reverse, sizeof(reverse), 0);
}else if(band == 'd' || band == 'D'){
	Bit1_PutVal(0);
	Bit2_PutVal(0);
	PWM1_SetDutyUS(400);
	PWM2_SetDutyUS(650);
	sendComand(right, sizeof(right), 0);
}else if(band == 'a' || band == 'A'){
	Bit1_PutVal(0);
	Bit2_PutVal(0);
	PWM1_SetDutyUS(650);
	PWM2_SetDutyUS(400);
	sendComand(left, sizeof(left), 0);
}else if(band == ' '){
	PWM1_Disable();
	PWM2_Disable();
	Bit3_NegVal();
	sendComand(stop, sizeof(stop), 0);
}
```

De forma similar, se realizó esta prueba de comunicación pero en lenguaje de alto nivel, _Python_
```Python

        key = input("Ingrese letra: ")
        bluetoothS = serial.Serial("COM5", 9600)
        remoteController(key, bluetoothS)
        bluetoothS.close()
```

Se utilizaron las mismas letras que en el caso anterior para dirigir al robot:
* a - izquierda.
* s - atrás.
* d - derecha.
* w - adelante.
Y se el espacio para indicarle que se detuviera.

El código implementado para que el carro se dirigiera hacia adelante y hacia la derecha fue el siguiente

```Python
   ... 
   if key == "w":
        pwm1 = 550
        pwm2 = 507
        direction1 = 0         # Se indica que la rueda derecha deben girar hacia adelante.
        direction2 = 0         # Se indica que la rueda izquierda deben girar hacia adelante.
        com = communication(pwm1, pwm2, direction1, direction2)
        print("Adelante")
        bluetoothS.write(com.encode())

    if key == "d":
        pwm1 = 500
        pwm2 = 357
        direction1 = 1         # Se indica que la rueda derecha deben girar hacia atrás.    
        direction2 = 0         # Se indica que la rueda izquierda deben girar hacia adelante.  
        com = communication(pwm1, pwm2, direction1, direction2)
        print("Derecha")
        bluetoothS.write(com.encode())
   ...
```
De forma similar se realizó para los demás movimientos.

[Código implementado en la segunda entrega](https://github.com/AGV-G1USB/Firmware/tree/master/Segunda%20entrega)

#
[Regresar a la página anterior](https://github.com/AGV-G1USB/Control/wiki)