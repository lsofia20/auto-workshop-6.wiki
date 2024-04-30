# Tabla de contenido
1. [Revisión del marco teórico](#revisión-del-marco-teórico)
1. [Diagrama de actividades](#diagrama-de-actividades)

***

# Revisión del marco teórico
Para este proyecto, nuestra investigación se centró en la transmisión de datos entre dos tarjetas Arduino mediante la implementación de una conexión bus maestro-esclavo I²C. En nuestra investigación, hemos consultado el Video 1, el cual proporciona una exposición exhaustiva sobre la teoría, la lógica subyacente y los detalles prácticos, incluyendo las conexiones y los puertos pertinentes para llevar a cabo esta tarea.

<div align="center">
<a href="https://www.youtube.com/watch?v=PnG4fO5_vU4"><img src="https://img.youtube.com/vi/PnG4fO5_vU4/hqdefault.jpg" width="350"/></a>
<p>Video 1. I2C Part 1 - Build a I2C Sensor. Tomado de <a href="https://www.youtube.com/watch?v=PnG4fO5_vU4">DroneBot Workshop, 2019</a>.</p>
</div>

Este video nos ayudó a entender que la transmisión de datos para este caso no es tan simple como en el caso del puerto serial, en el cual solo es necesario enviarlos directamente desde las funciones `loop()` o `setup()`. En realidad, el proceso opera mediante eventos. Por lo tanto, es necesario configurar un evento `onRequest()` para que la tarjeta Maestro solicite datos al abrir la conexión con la tarjeta Esclavo. Es en este evento donde se deben tomar los datos de temperatura.

Gracias a esta información, pudimos comprender el proceso y las actividades necesarias para tomar y enviar datos correctamente de una Arduino a otra.

# Diagrama de actividades

Para el diagrama de actividades se estableció el flujo de actividades tanto para el esclavo como para el maestro, considerando las diversas funciones necesarias para facilitar la conexión bus maestro-esclavo de las tarjetas, tal como se describe en el Video 1. Así como la verificación de la temperatura para activar el LED y el envío de datos a ThingSpeak.

<div align="center">
  <img src="https://github.com/lsofia20/auto-workshop-6/blob/73efdf4c5a5f7464c1ed2777a8901c1726604709/media/actividades.png" width="360"/>
  <p>Figura 1. Diagrama de actividades.</p>
</div>