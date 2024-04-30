# Tabla de contenido
1. [Revisión del marco teórico](#revisión-del-marco-teórico)
1. [Diseño de la solución](#diseño-de-la-solución)

***

# Revisión del marco teórico
Para este proyecto, nuestra investigación se centró en la transmisión de datos entre dos tarjetas Arduino mediante la implementación de una conexión bus maestro-esclavo I²C. En nuestra investigación, hemos consultado el Video 1, el cual proporciona una exposición exhaustiva sobre la teoría, la lógica subyacente y los detalles prácticos, incluyendo las conexiones y los puertos pertinentes para llevar a cabo esta tarea.

<div align="center">
<a href="https://www.youtube.com/watch?v=PnG4fO5_vU4"><img src="https://img.youtube.com/vi/PnG4fO5_vU4/hqdefault.jpg" width="350"/></a>
<p>Video 1. I2C Part 1 - Build a I2C Sensor. Tomado de <a href="https://www.youtube.com/watch?v=PnG4fO5_vU4">DroneBot Workshop, 2019</a>.</p>
</div>

Este video nos ayudó a comprender que la transmisión de datos no es tan simple como enviar datos al puerto serial directamente desde las funciones `loop()` o `setup()`. En realidad, el proceso opera mediante eventos. Por lo tanto, es necesario configurar un evento `onRequest` para cuando el Maestro solicite datos al abrir la conexión con el Esclavo.