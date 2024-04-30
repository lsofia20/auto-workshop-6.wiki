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

Por otro lado, para transmitir los datos, se aguarda a que un dispositivo solicite información mediante el canal de comunicación. Dado que el momento de la solicitud es impredecible, se emplea un evento de solicitud denominado `onRequest()`. Se crea una función llamada `enviar_datos()`, que se activa cuando la tarjeta Esclavo detecta una solicitud de datos. Esta función lee el valor del sensor analógico cada vez que se solicitan los datos. Además, es esencial considerar que los datos transmitidos no pueden ser simplemente números o decimales; deben estar formateados como bytes de una longitud predefinida. Por lo tanto, todos los datos obtenidos deben pasar por la función `dtostrf()`, la cual convierte una variable decimal en una cadena de texto con una cantidad específica de caracteres, en este caso, 7 bytes, para asegurar la precisión de los decimales.

Ahora bien, para entender el funcionamiento del sensor LM35 y así poder obtener con precisión los datos de temperatura, investigamos en internet y consultamos la [ficha técnica del dispositivo](https://www.ti.com/lit/ds/symlink/lm35.pdf). De esta manera descubrimos que el sensor está calibrado en grados centígrados, lo que significa que no es necesario aplicar ninguna transformación para obtener la temperatura en estas unidades. Además, encontramos información adicional en un [podcast](https://programarfacil.com/podcast/48-sensor-de-temperatura-en-arduino) presentado por Luis del Valle Hernández. En el podcast se explica que los cambios de temperatura son proporcionales y lineales, con un factor de escala de 10 mV por grado centígrado. El rango completo de temperaturas que puede medir va desde -55 °C hasta 150 °C. En otras palabras, a -55 °C corresponde -550 mV, y a 150 °C corresponde 1500 mV.

Ahora bien, dado que Arduino lee valores analógicos en un rango de 0 a 1023, donde 0 representa 0V y 1023 representa el voltaje de referencia, que en nuestro caso son 5V, podemos determinar el voltaje en la entrada analógica multiplicando el valor leído por $`\frac{5}{1024}`$, o sea, 0.0048V de precisión. Este valor de voltaje se convierte luego a grados centígrados. Ya sabemos que 1 °C equivale a 10 mV (0.01V), por lo que dividimos el voltaje obtenido entre 0.01 para obtener la temperatura en grados Celsius. Por lo tanto, la fórmula para obtener la temperatura en grados Celsius a partir de la salida analógica es:

$$t=\frac{\left(\frac{5x}{1024}\right)}{0.01}$$

Lo cual resulta equivalente a:

$$t=\frac{\left(5x\cdot 100\right)}{1024}$$

Por lo que nuestro codigo se veria de la siguiente forma:
```cpp
// Constantes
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
  float temperatura = (valor_analogico * 5 * 100) / 1024;

  // Convertir la temperatura a formato de bytes y enviarla por I2C
  dtostrf(temperatura, CANTIDAD_BYTES, CANTIDAD_DECIMALES, valor_bytes);
  Wire.write(valor_bytes);
}

```

```cpp
// Librerias necesarias
#include <Wire.h>

// Constantes
const int CANAL_COMUNICACION = 8;
const int CANTIDAD_DECIMALES = 2;
const int CANTIDAD_BYTES = 7;
const int PIN_SENSOR = A0;
const int TIEMPO_ESPERA = 1000;
const int MAX_VOLTAJE = 5;
const int MAX_ANALOGICO = 1023;
const int VALOR_AJUSTE = 100;

// Variables
char valor_bytes[CANTIDAD_BYTES];

// Función de inicialización
void setup() {
  // Inicializar la comunicación I2C
  Wire.begin(CANAL_COMUNICACION);
  Wire.onRequest(enviar_datos);
  
  // Inicializar el puerto serial para mensajes de depuración
  Serial.begin(9600);
  Serial.println("Iniciando envío de datos...");
}

// Función para manejar cuando se solicitan datos
void enviar_datos() {
  // Leer el valor del sensor analógico y convertirlo a temperatura
  int valor_analogico = analogRead(PIN_SENSOR);
  float temperatura = (valor_analogico * MAX_VOLTAJE * VALOR_AJUSTE) / MAX_ANALOGICO;
    
  // Mostrar los datos enviados en el puerto serial
  Serial.println("Datos enviados: " + String(temperatura));
  
  // Convertir la temperatura a formato de bytes y enviarla por I2C
  dtostrf(temperatura, CANTIDAD_BYTES, CANTIDAD_DECIMALES, valor_bytes);
  Wire.write(valor_bytes);
}

// Función para manejar el bucle principal
void loop() {
  delay(TIEMPO_ESPERA);
}
```

# Manejo de la tarjeta Maestro
```cpp
// Librerias necesarias
#include <Wire.h>

// Definición de constantes
const int CANAL_COMUNICACION = 8;
const int CANTIDAD_BYTES = 7;
const int PIN_LED = 13;
const int TIEMPO_ESPERA = 1000;
const int LIMITE_TEMPERATURA = 30;

// Función de inicialización
void setup() {
  Wire.begin();
  Serial.begin(9600);
  pinMode(PIN_LED , OUTPUT); 
}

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
```python
# Importar las bibliotecas necesarias
import serial
import decouple
import thingspeak

# Configuración de las credenciales de ThingSpeak
ID_CANAL = decouple.config("ID_CANAL")
API_ESCRITURA = decouple.config("API_ESCRITURA")

# Configuración del puerto serial
PUERTO = "/dev/ttyACM0"
VELOCIDAD = 9600
TIMEOUT = 1

# Iniciar el programa
try:
    # Inicializar la comunicación serial y con la API
    puerto_serial = serial.Serial(PUERTO, VELOCIDAD, timeout=TIMEOUT)
    canal_thingspeak = thingspeak.Channel(id=ID_CANAL, api_key=API_ESCRITURA)
    while True:
        # Leer los datos del puerto serial
        datos = puerto_serial.readline().decode().strip()

        # Verificar si se recibieron datos válidos
        if datos:
            # Enviar los datos al canal de ThingSpeak
            canal_thingspeak.update({1: datos})
            print("Datos enviados a ThingSpeak:", datos)
except KeyboardInterrupt:
    # Manejar la finalizacion del programa
    print("Programa interrumpido por el usuario.")
except Exception as error:
    # Manejar cualquier otro error que ocurra durante la ejecución
    print(f"Se produjo un error: {error}.")
finally:
    # Cerrar la conexión con el puerto serial
    puerto_serial.close()
```