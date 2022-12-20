# Tests de servos (Parallax 360º Feedback).

Probaremos tanto el movimiento como el feedback de estos servos, que tienen dos pines, uno para comandar posición del  servo y otro de retroalimentación o feedback.

## test de feedback.

Hemos sido capaces de leer la retroalimentación del servo con esta [librería para Arduino](https://github.com/HyodaKazuaki/Parallax-FeedBack-360-Servo-Control-Library-4-Arduino) de [Hyoda Kazuaki](https://github.com/HyodaKazuaki) gracias a los pines PWM digitales de Arduino que son capaces de leer el PWM del feeback del servo.

Pero no se puede hacer lo mismo en la raspberry debido a que los pines son GPIO, por lo que se ha intentado utilizar una técnica de medición de 1s y 0s mediante callbacks cuando el pin cambia de alto a bajo o viceversa, con la que se puede obtener el PWM sabiendo el ancho de pulso de la señal de feedback (cantidad de 1s sobre la cantidad de 0s en dicho tiempo). Para ello se ha utilizado el [módulo RPi.GPIO](https://pypi.org/project/RPi.GPIO/) de python. Se han obtenido resultados aceptables aunque a veces imprecisos, debido a que la raspberry funciona a 1.5MHz teniendo una precision de milisegundos, lo que la hace muy lenta como para tener la precisión de microsegundos necesaria.
Se ha intentado hacer lo mismo con la [libreria pigpio](https://abyz.me.uk/rpi/pigpio/pdif2.html) tanto en python como en C, pero no observamos cambios entre 0s y 1s, siempre se obtiene un valor constante de 0 con la librería pigpio en c y de 1 en python, por el motivo mencionado anteiormente.

TO-DO = modificar el programa que funcionó moderadamente para darle más precisión usando timers e interrupciones.

