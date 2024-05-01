# Tabla de contenido
1. [Esquemático](#esquemático)
1. [Implementación en hardware real](#implementación-en-hardware-real)
1. [Datos en ThingSpeak](#implementación-en-hardware-real)

***

# Esquemático 
La Figura 5 muestra el esquemático que se siguió para implementar nuestra solución en hardware real.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/d3f2df2292d6b31060cb976bcd9ec3a7d07a217b/media/esquematico.png" width="550"/>
  <p>Figura 5. Esquemático de la solución.</p>
</div>

# Implementación en hardware real
Ahora bien, la Figura 6 presenta las dos tarjetas Arduino Uno, cada una ejecutando su respectivo código de manera exitosa. Además, se observa una protoboard donde se ha realizado la conexión de un sensor LM35 y un LED.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/78382a81cdacf48938456555cbb9ae37bf87480b/media/hardware_a.png" width="550"/>
  <p>Figura 6. Funcionamiento en hardware real.</p>
</div>

El sensor LM35 se ha conectado al pin A0 de la tarjeta Arduino designada como esclava, mientras que el LED se ha conectado al pin 13 de la tarjeta Arduino designada como maestra. Lamentablemente, no hemos podido encontrar un método confiable para aumentar la temperatura del sensor. Sospechamos que los sensores que compramos podrían estar defectuosos, ya que varios compañeros que adquirieron sensores en el mismo lugar experimentaron problemas similares. Los sensores oscilan solo en un rango de $`15 °C`$ a $`20 °C`$ y, sin importar lo que intenten, la temperatura nunca supera los $`25 °C`$. En algunos casos, incluso el sensor da lecturas de $`0 °C`$. Por lo tanto, para demostrar el funcionamiento del LED, hemos ajustado la constante `LIMITE_TEMPERATURA` de 30 a 24, de modo que el LED se active ante lecturas superiores a $`24 °C`$, lo cual se puede apreciar en la Figura 7.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/78382a81cdacf48938456555cbb9ae37bf87480b/media/hardware_b.png" width="550"/>
  <p>Figura 7. Hardware real al momento de detectarse una temperatura superior a 24 °C.</p>
</div>

# Datos en ThingSpeak
Por último, podemos confirmar que la implementación ha sido exitosa, ya que cada dato recibido por la tarjeta Maestra se puede visualizar a través del canal de ThingSpeak. Este canal, identificado con el ID 2526054, nos proporciona acceso a todos los datos históricos generados desde el inicio de la implementación hasta el momento en que se apagó todo el sistema.

<div align="center">
<a href="https://thingspeak.com/channels/2526054/widgets/852376"><img src="https://github.com/lsofia20/auto-workshop-6/blob/df08050ecb49a2963662186a057f79160fa3fe34/media/thingspeak_b.png" width="325"/></a>
<p>Figura 8. Ultima temperatura registrada en ThingSpeak.</p>
</div>

<div align="center">
<a href="https://thingspeak.com/channels/2526054/charts/1?bgcolor=%23ffffff&color=%23d62020&dynamic=true&title=Temperatura+del+sensor&type=line&xaxis=Hora&yaxis=Temperatura&yaxismax=26&yaxismin=22"><img src="https://github.com/lsofia20/auto-workshop-6/blob/df08050ecb49a2963662186a057f79160fa3fe34/media/thingspeak_a.png" width="325"/></a>
<p>Figura 9. Datos históricos en ThingSpeak.</p>
</div>