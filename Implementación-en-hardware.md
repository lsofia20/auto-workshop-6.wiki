# Tabla de contenido
1. [Implementación en hardware](#implementación-en-hardware)

***

# Implementación en hardware
La siguiente imagen presenta las dos tarjetas Arduino Uno, cada una ejecutando su respectivo código de manera exitosa. Además, se observa una protoboard donde se ha realizado la conexión de un sensor LM35 y un LED.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/7adc8eb1f01d89b6fdbf4032263d12434d58bc94/media/hardware%201.png" width="550"/>
  <p>Figura 1. Hardware real.</p>
</div>

El sensor LM35 fue conectado al pin A0 de la tarjeta Arduino designada como esclava, mientras que el LED fue conectado al pin 13 de la tarjeta Arduino designada como maestro. En este caso, no fue posible hallar un método confiable para incrementar la temperatura del sensor. Por lo tanto, con el fin de demostrar el funcionamiento del LED, se ajustó el código para que este se active al recibir lecturas superiores a 25°C.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/7adc8eb1f01d89b6fdbf4032263d12434d58bc94/media/hardware%202.png" width="550"/>
  <p>Figura 2. Hardware real - LED encendido.</p>
</div>