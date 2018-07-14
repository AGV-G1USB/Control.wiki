Para comprobar la comunicación entre la computadora y el DEMOQE128, se procedió a realizar una especie de videojuego, es decir, se realizó el manejo del carro a través del teclado, utilizando la siguiente configuración:

```Python

        key = input("Ingrese letra: ")
        bluetoothS = serial.Serial("COM5", 9600)
        remoteController(key, bluetoothS)
        bluetoothS.close()
```

Se utilizaron las siguientes letras para indicarle al robot hacia dónde dirigirse:
* a - izquierda.
* s - atrás.
* d - derecha.
* w - adelante.
Y se utilizó el espacio para indicarle que se detuviera.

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
De forma similar se realizó para los demás movimientos


[Regresar a la página anterior](https://github.com/AGV-G1USB/Control/wiki)