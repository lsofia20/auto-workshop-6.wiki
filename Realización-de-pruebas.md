# Implementación en Tinkercad

Para validar nuestra solución antes de la implementación completa, optamos por utilizar Tinkercad. Sin embargo, tuvimos que adaptar ligeramente el código debido a la ausencia de sensores LM35, utilizando en su lugar un sensor TMP36. La modificación consistió en ajustar la conversión del valor analógico a temperatura en grados Celsius. Dado que el sensor TMP36 en Tinkercad tiene valores analógicos que van desde un mínimo de 20 hasta un máximo de 320, la adaptación fue directa. Modificamos el código en la tarjeta Esclavo para utilizar la función `map()`, convirtiendo el valor analógico en un rango de 25 a 125, correspondiente al rango de grados proporcionado por este sensor en Tinkercad. El cambio se implementó de la siguiente manera:

```cpp
pass
```

Finalmente, en la Figura 2 se muestra una imagen de nuestra solución simulada en Tinkercad. En ella, el LED azul está encendido, lo que indica que la temperatura leída por la tarjeta Esclavo, la cual era de $`31 °C`$, superaba el límite definido en el código de la tarjeta Maestro. Esto demuestra que nuestra solución estaba funcionando correctamente, lo que nos permitía proceder a su implementación en hardware real.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/3713f11f6eefc8c4136cfaed6fafb9b3d3321f58/media/tinkercad.png" width="550"/>
  <p>Figura 2. Simulación de la solución en Tinkercad.</p>
</div>