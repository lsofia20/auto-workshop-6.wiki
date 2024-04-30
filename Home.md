# Tabla de contenido
1. [Resumen](#resumen)
1. [Materiales requeridos](#materiales-requeridos)

***

# Resumen
Este trabajo detalla el procedimiento seguido para la creación del Workshop 6 del curso de Automatización y Control de Procesos. El propósito principal de este taller es implementar un controlador de dos capas utilizando una configuración maestro-esclavo conectada mediante I²C, donde el esclavo envía periódicamente datos de temperatura capturados por un sensor TMP36 o similar al maestro en un intervalo de tiempo definido. El maestro activa un LED si la temperatura supera los 30°C y, además, se publica la temperatura actual y las alertas en un canal de ThingSpeak, asegurando que el tablero sea capaz de mostrar los datos históricos de la temperatura.

La elaboración de este taller estuvo a cargo de Alejandro Buelvas Garcia y Laura Sofia Nuñez Rincon.

# Materiales requeridos
Para los materiales necesarios, se requerían dos tarjetas microcontroladoras, por lo que optamos por utilizar dos placas Arduino. Sin embargo, debido a la falta de disponibilidad de una placa Arduino con módulo de WiFi integrado, se determinó que la transmisión de datos a la nube de ThingSpeak se llevaría a cabo mediante una lectura del puerto serial y un script implementado en Python 3 en un ordenador con conexión a internet, aspecto que será detallado posteriormente. Asimismo, se incorporó un sensor de temperatura tipo LM35 en el diseño del proyecto. 

Teniendo en cuenta lo anterior, la tabla de materiales sería la siguiente:

| Material | Descripción | Cantidad |
|-----------|-----------|-----------|
| Arduino Uno R3 | Tarjeta microcontroladora | 2 |
| Computador | Dispositivo conexión a internet y con capacidad para ejecutar Python 3 | 1 |
| Sensor LM35DZ | Sensor analógico de temperatura | 1 |
| LED de 5 mm | Bombillo LED para indicar la temperatura límite excedida | 1 |
| Resistencia de 180 Ω | Resistencia utilizada para limitar la corriente del LED | 1 |
| Protoboard | Placa de prototipado para realizar las conexiones del circuito | 1 |

