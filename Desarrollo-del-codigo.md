# Tabla de contenido
1. [Manejo de la tarjeta Esclavo](#manejo-de-la-tarjeta-esclavo)
1. [Manejo de la tarjeta Maestro](#manejo-de-la-tarjeta-maestro)
1. [Envío de los datos a la nube](#envío-de-los-datos-a-la-nube)

***

Dado que no contábamos con acceso a una Arduino Uno WiFi ni a un Arduino WiFi Shield, nos vimos en la necesidad de desarrollar un código en Python para ser ejecutado en el ordenador que suministraría energía a la Arduino a través del cable USB. Teniendo esto en cuenta, implementamos tres códigos distintos: uno para el dispositivo esclavo, otro para el dispositivo maestro y un tercero encargado de leer los datos del maestro y enviarlos al canal de ThingSpeak utilizando su API.

# Manejo de la tarjeta Esclavo
Para facilitar la comunicación entre los dispositivos, empleamos la biblioteca `Wire.h`, la cual gestiona las conexiones I²C. Dado que estábamos trabajando con el dispositivo esclavo, era necesario configurar el canal de comunicación en la función `setup()`. Finalmente, optamos por asignar una dirección de 8 al dispositivo esclavo.

```cpp
// Importar la biblioteca
#include <Wire.h>

// Definir el canal de comunicación
const int CANAL_COMUNICACION = 8;

// Configurar el canal de comunicación
void setup() {
  Wire.begin(CANAL_COMUNICACION);
}
```

Por otro lado, para transmitir los datos, se aguarda a que un dispositivo solicite información mediante el canal de comunicación. Dado que el momento de la solicitud es impredecible, se emplea un evento de solicitud denominado `onRequest()`. Se crea una función llamada `enviar_datos()`, que se activa cuando la tarjeta Esclavo detecta una solicitud de datos. Esta función lee el valor del sensor analógico cada vez que se solicitan los datos. Además, es esencial considerar que los datos transmitidos no pueden ser simplemente números o decimales; deben estar formateados como bytes de una longitud predefinida. Por lo tanto, todos los datos obtenidos deben pasar por la función `dtostrf()`, la cual convierte una variable decimal en una cadena de texto con una cantidad específica de caracteres, en este caso, $`7`$ bytes, para asegurar la precisión de los decimales.

Ahora bien, para entender el funcionamiento del sensor LM35 y así poder obtener con precisión los datos de temperatura, investigamos en internet y consultamos la [ficha técnica del dispositivo](https://www.ti.com/lit/ds/symlink/lm35.pdf). De esta manera descubrimos que el sensor está calibrado en grados centígrados, lo que significa que no es necesario aplicar ninguna transformación para obtener la temperatura en estas unidades. Además, encontramos información adicional en un [podcast presentado por Luis del Valle Hernández](https://programarfacil.com/podcast/48-sensor-de-temperatura-en-arduino). En el podcast se explica que los cambios de temperatura son proporcionales y lineales, con un factor de escala de $`10 mV`$ por grado centígrado. El rango completo de temperaturas que puede medir va desde $`-55 °C`$ hasta $`150 °C`$. En otras palabras, a $`-55 °C`$ corresponde $`-550 mV`$, y a $`150 °C`$ corresponde $`1500 mV`$.

Ahora bien, dado que Arduino lee valores analógicos en un rango de $`0`$ a $`1023`$, donde $`0`$ representa $`0V`$ y $`1023`$ representa el voltaje de referencia, que en nuestro caso son $`5V`$, podemos determinar el voltaje en la entrada analógica multiplicando el valor leído por $`\frac{5}{1024}`$, o sea, 0.0048V de precisión. Este valor de voltaje se convierte luego a grados centígrados. Ya sabemos que $`1 °C`$ equivale a $`10 mV`$ o $`0.01V`$, por lo que dividimos el voltaje obtenido entre $`0.01`$ para obtener la temperatura en grados Celsius. Por lo tanto, la fórmula para obtener la temperatura en grados Celsius a partir de la salida analógica es:

$$t=\frac{\left(\frac{5x}{1024}\right)}{0.01}$$

Lo cual resulta equivalente a:

$$t=\frac{\left(5x\cdot 100\right)}{1024}$$

Por lo que nuestro código se vería de la siguiente forma:
```cpp
// Constantes
const int CANAL_COMUNICACION = 8;
const int CANTIDAD_DECIMALES = 2;
const int CANTIDAD_BYTES = 7;
const int PIN_SENSOR = A0;

// Variables
char valor_bytes[CANTIDAD_BYTES];

// Configurar el canal de comunicación
void setup() {
  Wire.begin(CANAL_COMUNICACION);
  Wire.onRequest(enviar_datos);
}

// Función para manejar cuando se solicitan datos
void enviar_datos() {
  // Leer el valor del sensor analógico y convertirlo a temperatura
  int valor_analogico = analogRead(PIN_SENSOR);
  float temperatura = (5 * valor_analogico  * 100) / 1024;

  // Convertir la temperatura a formato de bytes y enviarla por I2C
  dtostrf(temperatura, CANTIDAD_BYTES, CANTIDAD_DECIMALES, valor_bytes);
  Wire.write(valor_bytes);
}
```

Finalmente, solo necesitamos agregar un retraso al programa para asegurar el envío controlado de datos a través de I²C, evitando sobrecargar el bus o el dispositivo receptor con una transmisión demasiado rápida. Además, este retraso proporciona tiempo para la estabilización del sensor antes de realizar una nueva lectura.

```cpp
// El tiempo de espera se definirá en milisegundos
const int TIEMPO_ESPERA = 1000;

// Función para manejar el bucle principal
void loop() {
  delay(TIEMPO_ESPERA);
}
```

# Manejo de la tarjeta Maestro
Para la tarjeta Maestro, la lógica del código mencionada anteriormente también se aplica. Comenzamos importando la librería `Wire.h` y configurando el canal de comunicación para que coincida con el del esclavo. Además, dado que queremos enviar los datos de la tarjeta Maestro a otro ordenador a través del puerto serial, configuramos la comunicación serial. Esto permitirá imprimir cada dato que llegue a la tarjeta Maestro en una nueva línea del puerto serial. Finalmente, configuramos el pin donde estará nuestro LED como una salida digital.

```cpp
// Importar la biblioteca
#include <Wire.h>

// Constantes
const int CANAL_COMUNICACION = 8;
const int CANTIDAD_BYTES = 7;
const int PIN_LED = 13;

// Función de inicialización
void setup() {
  Serial.begin(9600);
  pinMode(PIN_LED, OUTPUT); 
  Wire.begin(CANAL_COMUNICACION);
}
```

En contraste con la tarjeta Esclavo, nuestro código en la tarjeta Maestro debe trabajar dentro del bucle `loop()`, ya que se utilizan las funciones `requestFrom()`, donde definimos el canal de comunicación y la cantidad de bytes esperados para la comunicación, y `available()`, que indica si hay datos transmitiéndose o no. Por lo tanto, ejecutamos un bucle `while` que, mientras se estén recibiendo datos, agrupa los bytes que llegan por el canal de comunicación en una variable de texto. Una vez que todos los datos del valor de temperatura han llegado, verificamos si este valor cumple con el límite de temperatura. Si la temperatura supera los $`30 °C`$, encendemos el LED; de lo contrario, lo apagamos. Finalmente, imprimimos este valor en el puerto serial para su envío posterior a ThingSpeak.

```cpp
// Constantes
const int TIEMPO_ESPERA = 1000;
const int LIMITE_TEMPERATURA = 30;

// Función principal
void loop() {
  // Solicitar los datos al dispositivo esclavo
  Wire.requestFrom(CANAL_COMUNICACION, CANTIDAD_BYTES);

  // Recolectar los datos recibidos
  String temperatura = "";
  while (Wire.available()) {
    char byte = Wire.read();
    temperatura += byte;
  }
  
  // Comprobar si la temperatura es alta
  if (temperatura.toInt() > LIMITE_TEMPERATURA) {
    digitalWrite(PIN_LED , HIGH);
  } else {
    digitalWrite(PIN_LED , LOW);
  }

  // Enviar los datos al puerto serial
  Serial.println(temperatura);
  delay(TIEMPO_ESPERA);
}
```

# Envío de los datos a la nube
Para el código de Python, necesitamos varias bibliotecas, incluidas PySerial para la comunicación a través del puerto serial, Python Decouple para gestionar las credenciales de la API de forma que podamos subir el código a GitHub sin comprometer su confidencialidad al almacenarlas en un archivo _.env_, y finalmente la biblioteca ThingSpeak para gestionar la comunicación con la API de manera sencilla y rápida. Se pueden encontrar estas bibliotecas y sus versiones en el archivo [requisitos.txt](https://github.com/lsofia20/auto-workshop-6/blob/4fae4be4f7bcd14bfb04b33c513503f208f0e237/python/requisitos.txt).

```python
import serial
import decouple
import thingspeak
```

Con estas librerías instaladas, configuramos inicialmente la conexión con la API. Utilizamos Python Decouple para leer el archivo _.env_ y almacenar las variables como variables de entorno, donde incluimos el ID del canal creado en ThingSpeak y la llave para permitir la escritura de datos en dicho canal. Estas variables serán accedidas por la librería.

```python
ID_CANAL = decouple.config("ID_CANAL")
API_ESCRITURA = decouple.config("API_ESCRITURA")
canal_thingspeak = thingspeak.Channel(id=ID_CANAL, api_key=API_ESCRITURA)
```

Ahora procedemos a configurar la comunicación serial. Especificamos el puerto al que está conectada la tarjeta Maestro, en este caso, el puerto COM5. Acto seguido, establecemos la misma velocidad que se utiliza por defecto en Arduino y definimos un tiempo de espera de 1 segundo para la comunicación serial.

```python
PUERTO = "COM5"
VELOCIDAD = 9600
TIMEOUT = 1
puerto_serial = serial.Serial(PUERTO, VELOCIDAD, timeout=TIMEOUT)
```

Vamos a emplear un bucle `while` para leer continuamente los datos. Cada línea recibida por la comunicación del puerto serial se decodificará y limpiará para conservar únicamente el valor numérico correspondiente a la temperatura. Es importante validar la integridad de estos datos, ya que a veces la línea puede estar vacía. En Python, una línea vacía se representa como `None`, lo cual evaluado como un booleano es `False`. Por lo tanto, si los datos no están vacíos, se enviarán al canal de ThingSpeak utilizando la función `update()`, la cual incluye el ID de los datos definidos para el canal (en este caso, el primer y unico valor definido) y los datos que queremos enviar al panel de control.

```python
while True:
    # Leer los datos del puerto serial
    datos = puerto_serial.readline().decode().strip()

    # Verificar si se recibieron datos válidos
    if datos:
        # Enviar los datos al canal de ThingSpeak
        canal_thingspeak.update({1: datos})
```

Por último, al finalizar el programa, es crucial cerrar correctamente la comunicación serial para prevenir posibles inconvenientes futuros.

```python
puerto_serial.close()
```