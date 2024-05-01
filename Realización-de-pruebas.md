# Implementación en Tinkercad

Para validar nuestra solución antes de la implementación completa, optamos por utilizar Tinkercad. Sin embargo, tuvimos que adaptar ligeramente el código de la tarjeta Esclavo debido a la ausencia de sensores LM35, utilizando en su lugar un sensor TMP36. La modificación consistió en ajustar la conversión del valor analógico a temperatura en grados Celsius. Dado que el sensor TMP36 en Tinkercad tiene valores analógicos que van desde un mínimo de 20 hasta un máximo de 358, la conversión se realizó de manera más directa. Modificamos el código de la tarjeta para utilizar la función `map()`, convirtiendo el valor analógico en un rango de -40 a 125, correspondiente al rango de grados proporcionado por este sensor en Tinkercad. El cambio se implementó de la siguiente manera:

```cpp
// Constantes
const int MIN_ANALOGICO = 20;
const int MAX_ANALOGICO = 358;
const int MIN_REAL = -40;
const int MAX_REAL = 125;

// Funcion para manejar cuando se soliciten datos
void enviar_datos() {
  // Leer los datos
  int valor_analogico = analogRead(PIN_SENSOR);
  float temperatura = map(valor_analogico, MIN_ANALOGICO, MAX_ANALOGICO, MIN_REAL, MAX_REAL);
  
  // Convertir los datos a bytes y enviarlos
  dtostrf(temperatura, CANTIDAD_BYTES, CANTIDAD_DECIMALES, valor_bytes);
  Wire.write(valor_bytes);
}
```

En la Figura 2 se muestra una imagen de nuestra solución simulada en Tinkercad.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/78382a81cdacf48938456555cbb9ae37bf87480b/media/tinkercad_a.png" width="550"/>
  <p>Figura 2. Simulación de la solución en Tinkercad.</p>
</div>

En la Figura 3 se presenta una imagen de nuestra solución al ajustar la temperatura del sensor a $`-17 °C`$. Se observa que el LED está apagado, indicando que todo está funcionando correctamente.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/78382a81cdacf48938456555cbb9ae37bf87480b/media/tinkercad_b.png" width="550"/>
  <p>Figura 3. Simulación de la solución en Tinkercad al momento de recibir una temperatura menor al limite.</p>
</div>

Finalmente, en la Figura 4 se muestra una imagen de nuestra solución al ajustar la temperatura del sensor a $`83 °C`$. En esta imagen, el LED está encendido, lo que confirma que nuestra solución estaba funcionando correctamente y nos permitía proceder a su implementación en hardware real.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/78382a81cdacf48938456555cbb9ae37bf87480b/media/tinkercad_c.png" width="550"/>
  <p>Figura 4. Simulación de la solución en Tinkercad al momento de recibir una temperatura superior al limite.</p>
</div>
