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

Ahora bien, tal como se menciono previamente, para poder transmitir los datos, primero se dbee esperar a que un dispositivo solicite datos por el canal, pero dado a que no se sabe cuando puede suceder esto, se debe hacer por medio de un evento request, por lo que creamos una funcion enviar_datos la cual sera llamada en el momebnto en el que la tarjeta Esclavo encuientre que se solicito un requets de los datos, y sera esta funcion la que, cada vez que se soliciten los datos, se leera el valor del sensor analogico.

Pero hay que tener en cuenta como funciona nuestro sensor LM35, por lo que decidimos investigar en internet y en el ficha tecnica de este sensor para comprender los valores que arroja. En esto encontramos el [podcast](https://programarfacil.com/podcast/48-sensor-de-temperatura-en-arduino/) realizado por Luis del Valle Hernández, en donde se habla de los Sensores de temperatura en Arduino, el cual nos indica que el sensor está calibrado en grados centígrados con lo cual no hará falta realizar ninguna transformación si queremos saber la temperatura en estas unidades. La segunda línea nos viene a decir que los cambios de temperatura son lineales con un factor de escala de 10mV por grado centígrado es decir, para 1 ºC tendremos una tensión de 10 mV. Ademas, dice que el rango completo de temperaturas de -55 ºC a 150 ºC. Esto quiere decir que a -55 ºC tendremos -550 mV y a 150 ºC tendremos 1.500 mV. Ademas, teniendo en cuenta que Arduino al leer un valor analogo de uno de sus pines puede arrojar cualquier valro de 0 a 1023, donde 0 indica que se estan leyendo 0V y si tenemos 5V o 3.3V nos dará 1023. Por lo tanto si queremos saber que voltaje tenemos en la entrada analógica solo debemos de multiplicar por 5/1024 (0.0048V de precisión). Esto nos da el voltaje de nuestro sensor, ahora hay que transformar los voltios en grados. Ya hemos averiguado, gracias a la ficha técnica, que 1ºC equivale a 10mV (0.01V) por lo tanto solo debemos de dividir el valor de voltaje obtenido antes entre 0.01 y nos dará la temperatura. Teniendo eso en cuenta, la formula para poder ovbtener una temperatura en grados celsius desde la salida analogica resulta como:

Temperatura = $`\frac{\left(\frac{x\cdot \:5}{1024}\right)}{0.01}`$
Temperatura = $`x\cdot \:5\cdot \frac{100}{1024}`$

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