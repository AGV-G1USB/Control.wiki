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