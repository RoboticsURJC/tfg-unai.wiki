# Tests de servos (Parallax 360º Feedback).

Probaremos tanto el movimiento como el feedback de estos servos, que tienen dos pines, uno para comandar posición del  servo y otro de retroalimentación o feedback.

## test de feedback.

Hemos sido capaces de leer la retroalimentación del servo con esta [librería para Arduino](https://github.com/HyodaKazuaki/Parallax-FeedBack-360-Servo-Control-Library-4-Arduino) de [Hyoda Kazuaki](https://github.com/HyodaKazuaki) gracias a los pines PWM digitales de Arduino que son capaces de leer el PWM del feeback del servo.

Pero no se puede hacer lo mismo en la raspberry debido a que los pines son GPIO, por lo que se ha intentado utilizar una técnica de medición de 1s y 0s mediante callbacks cuando el pin cambia de alto a bajo o viceversa, con la que se puede obtener el PWM sabiendo el ancho de pulso de la señal de feedback (cantidad de 1s sobre la cantidad de 0s en dicho tiempo). Para ello se ha utilizado el [módulo RPi.GPIO](https://pypi.org/project/RPi.GPIO/) de python. Se han obtenido resultados aceptables aunque a veces imprecisos, debido a que la raspberry funciona a 1.5MHz teniendo una precision de milisegundos, lo que la hace muy lenta como para tener la precisión de microsegundos necesaria.
Se ha intentado hacer lo mismo con la [libreria pigpio](https://abyz.me.uk/rpi/pigpio/pdif2.html) tanto en python como en C, pero no observamos cambios entre 0s y 1s, siempre se obtiene un valor constante de 0 con la librería pigpio en c y de 1 en python, por el motivo mencionado anteiormente.

Tras ver que con los pines de la raspberry parece no ser posible sacar resultados válidos, se procedió a usar los resultados conseguidos con la placa Arduino y comunicarlos a la  Raspberry Pi mediante el cable serie con el protocolo UART. Con esta solución se ha conseguido leer dichos valores a una frecuencia media de 0,15ms. Leer el valor del feedback del servo desde el Arduino tiene ventajas e inconvenientes:

 - Ventajas: alivio del cómputo de la Raspberry Pi, ya que ahora podemos usar el Arduino para comandar estos servos e incluso otros servos adicionales si fuese necesario.

 - Inconvenientes: mayor gasto de la batería y posible velocidad de lectura lenta.

Personalmente creo que leer estos valores cada 0.15ms puede ser suficiente para la autolocaclización debido a que nuestro robot no se moverá muy rápidamente, por lo que su posición no cambiará lo suficientemente rápido como para deslocalizarse, pero deberemos comprobar esto más adelante ya que puede ser necesario disminuir dicho tiempo.

También se deberá probar otros protocolos como pueden ser SPI o I2C para comparar sus velocidades y así usar el más rápido.

