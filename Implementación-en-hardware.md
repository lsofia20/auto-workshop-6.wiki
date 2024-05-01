# Tabla de contenido
1. [Implementación en hardware](#implementación-en-hardware)

***

# Implementación en hardware
La siguiente imagen presenta las dos tarjetas Arduino Uno, cada una ejecutando su respectivo código de manera exitosa. Además, se observa una protoboard donde se ha realizado la conexión de un sensor LM35 y un LED.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/7adc8eb1f01d89b6fdbf4032263d12434d58bc94/media/hardware%201.png" width="550"/>
  <p>Figura 3. Funcionamiento en hardware real.</p>
</div>

El sensor LM35 se ha conectado al pin A0 de la tarjeta Arduino designada como esclava, mientras que el LED se ha conectado al pin 13 de la tarjeta Arduino designada como maestra. Lamentablemente, no hemos podido encontrar un método confiable para aumentar la temperatura del sensor. Sospechamos que los sensores que compramos podrían estar defectuosos, ya que varios compañeros que adquirieron sensores en el mismo lugar experimentaron problemas similares. Los sensores oscilan solo en un rango de $`15 °C`$ a $`20 °C`$ y, sin importar lo que intenten, la temperatura nunca supera los $`25 °C`$. En algunos casos, incluso el sensor da lecturas de $`0 °C`$. Por lo tanto, para demostrar el funcionamiento del LED, hemos ajustado el código para que se active cuando se reciban lecturas superiores a $`24 °C`$.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/7adc8eb1f01d89b6fdbf4032263d12434d58bc94/media/hardware%202.png" width="550"/>
  <p>Figura 4. Hardware real al momento de detectarse una temperatura superior a 24 °C.</p>
</div>