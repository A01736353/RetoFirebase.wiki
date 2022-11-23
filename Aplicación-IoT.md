# CONTENIDOS 

* [ESP32](https://github.com/A01736353/RetoFirebase/wiki/Aplicaci%C3%B3n-IoT#esp32)
* [Arduino](https://github.com/A01736353/RetoFirebase/wiki/Aplicaci%C3%B3n-IoT#arduino)
* [Lectura de sensores](https://github.com/A01736353/RetoFirebase/wiki/Aplicaci%C3%B3n-IoT#lectura-de-sensores)
* [Python](https://github.com/A01736353/RetoFirebase/wiki/Aplicaci%C3%B3n-IoT#python)


# ESP32

## ¿Qué es?

Un ESP32 es un conjunto de chips de baja gama que pueden ser utilizados como sistemas individuales o como componentes en la realización de proyectos sencillos. Puede ser considerado como un System on a Chip debido a que posee todos los elementos necesarios para acercarse al concepto de un computador. Al tener la capacidad de utilizar WiFi y Bluetooth, es en nuestro caso personal una muy buena opción para el desarrollo del proyecto final para la transmisión de datos. De la misma manera, es un sucesor del modelo ESP8266, placa ampliamente utilizada, lo que supone que mantendrá una buena compatibilidad con los sistemas utilizados para la realización del proyecto, como Arduino.

# Arduino

Como primer entorno de desarrollo integrado se encuentra Arduino, con el que se buscaba transmitir un _ a la base de datos de Firebase. Para ello, se hizo uso de un ESP32, desarrollado por Unit Electronics, que sería conectado a un puerto USB de la computadora. A continuación se elistan los pasos realizados para llevar a cabo este proceso.

## Instalación del IDE de Arduino

Para subir una aplicación (o código de transferencia de datos en nuestro caso) se requería primero de instalar Arduino IDE. 
Para ello, nos dirigimos a la página oficial de [**Arduino**](https://www.arduino.cc/en/software) en su apartado de software, y descargamos el instalador correspondiente a 
nuestro sistema operativo, en este caso Windows 10. En este apartado, se pregunta además si deseamos donar para la contribución de Arduino.

Se ejecuta el archivo .exe, sin modificar los parámetros de instalación predeterminados. Se da clic en el botón de "Siguiente" en cada paso, hasta llegar la finalización de la instalación. Una vez terminada esta, se ejecuta el programa de Arduino IDE.

## Configuración del Arduino

Una vez dentro de la aplicación de Arduino IDE, nos dirigimos a la pestaña de Preferencias. En la casilla "Gestor de URLs Adicionales de Tarjetas", es necesario colocar la dirección URL de la tarjeta ESP32, en nuestro caso la desarrollada por Electronic Units. Por ello, colocamos la siguiente dirección: https://dl.espressif.com/dl/package_esp32_index.json. 

Siguiente a esto, instalamos las librerías correspondientes al ESP32. Para la situación actual, instaló la librería _, por _.

## Código utilizado

Una vez instaladas las librerías, se necesitó de un código para transmitir los datos por medio del IoT a la base de datos de Firebase. El código completo puede ser consultado aquí.

A continuación se explica el funcionamiento de este:

```
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"

#include "DHT.h"
#define DHTPIN 4
#define DHTTYPE DHT11   // DHT 11
#define LIGHT_SENSOR_PIN 36 // ESP32 pin GIOP36 (ADC0)
#define FORCE_SENSOR_PIN 36 // ESP32 pin GIOP36 (ADC0): the FSR and 10K pulldown are connected to A0
```

_Con el comando `include` es posible declarar las bibliotecas y archivos utilizados ._

```
const char* ssid = "Tec";
#define EAP_IDENTITY "a01234567@tec.mx"
#define EAP_PASSWORD "contraseña"
```
_Aquí se declaran los datos de inicio de sesión de la base de datos._


# Lectura de sensores

## ¿Qué es?

Para la lectura de datos, se utiliza un ESP32 en conjunto con los sensores correspondientes. Para la lectura de los sensores se hizo uso de la aplicación de [Arduino IDE](https://www.arduino.cc/en/software/), la cual nos permite conectar los sensores al ESP32 utilizado en las pruebas anteriores para el envío de datos. A continuación se listan los sensores utilizados para este proyecto:

## Sensor de Temperatura y Humedad

Este sensor permite medir los parámetros de temperatura y humedad presentes en el ambiente. Referente a la temperatura, es posible encontrar un valor de lectura en grados C° y F°.


## Sensor de Fuerza

El objetivo de este sensor es, como su nombre lo indica, sentir la fuerza aplicada a una membrana la cual cambia su resistencia interna y su presión. Puede medir así una fuerza proporcional a la presión aplicada sobre este, midiendo una presión de 100KΩ hasta 200Ω.


## Sensor de Presencia

El sensor de presencia, o pasivo infrarrojo, tiene como objetivo detectar el movimiento mediante una lectura de radiación infrarroja que emiten todos los cuerpos proporcionalmente a su temperatura. De esta forma, es posible medir el movimiento que ocurre frente al sensor si se utilizan dos medidores infrarrojos y cada uno arroja señales distintas.

## Sensor de Luminosidad

El sensor de luminosidad, o foto-resistor, se encarga de medir la cantidad de luz que recibe y transformar este valor en el de su resistencia eléctrica, lo que permite medir la iluminación que existe en un ambiente. En conjunto con el uso de resistencias, este sensor es de suma utilidad para modificar parámetros o simplemente medir la luminosidad en ambientes controlados o naturales.

## Conexión realizada

Para comprobar el funcionamiento de los sensores, fue importante llevar a cabo una conexión con la cual el ESP32 pudiera comunicarse con cada uno de los sensores. La conexión que se utilizó se presenta a continuación:

<img src="https://media.istockphoto.com/id/1147544807/vector/thumbnail-image-vector-graphic.jpg?s=612x612&w=0&k=20&c=rnCKVbdxqkjlcs3xH87-9gocETqpspHFXu5dIGB4wuM=" width=40% height=40%>


Tal y como se puede apreciar, en este sistema se logran colocar todos los sensores necesarios. De la misma forma, utilizamos cables macho-hembra, macho-macho y hembra-hembra para llevar a cabo las conexiones. La colocación de los sensores es igualmente importante, pues en conjunto con el código, de esta depende el resultado.

# Python

## ¿Qué es?

Python es un lenguaje de programación de alto nivel creado en 1991. Es conocido por su facilidad de desarrollo gracias a su sintaxis, gran biblioteca de códigos, . Es modular, de código abierto y es utilizado en múltiples áreas de desarrollo, como análisis de datos, inteligencia artificial, desarrollo web, gráficos, videojuegos, etc. Puede también ser utilizado para el envío y lectura de datos por medio de bases de datos.

En esta ocasión, utilizamos los códigos de Python para presentar una idea incial de como funciona el envío y la lectura de datos.

## Lectura de Datos

Antes de siquiera pensar en enviar información, lo primero es crear un repositorio para dichos datos, desde el cual se podrá observar toda la información recabada; para esto, se utilizaron las siguientes piezas de código:

`import paho.mqtt.client as paho`

_Donde se importó la librería "paho.mqtt.client", permitiendo así el uso de funcionalidades IoT soportadas por MQTT._

`def on_subscribe(client, userdata, mid, granted_qos):
    print("Subscribed: "+str(mid)+" "+str(granted_qos))`

_Donde se crea una función que se encarga de imprimir un mensaje indicando que se creó/suscribió a un espacio para mandar datos._

`def on_message(client, userdata, msg):
    print(msg.topic+" "+str(msg.qos)+" "+str(msg.payload))`

_Donde se crea una función que se encarga de imprimir cada uno de los datos mandados al espacio suscrito, permitiendo así la lectura de estos._

`client = paho.Client()
client.on_subscribe = on_subscribe
client.on_message = on_message
client.connect("broker.mqttdashboard.com", 1883)
client.subscribe("guerrac/velocidad", qos=1)
client.loop_forever()`

_Donde se llama a las funciones definidas anteriormente; se hace una conexión con el Broker, que permite la entrada de datos enviados; y se crea el canal "guerrac/velocidad", que servirá como el repositario de datos, permitiendo la lectura de estos en tiempo real._

## Envío de Datos

Ya teniendo un espacio en el cuál mandar datos, se puede proseguir al envío de estos, por lo que se usaron las siguientes secciones de código:

```
import paho.mqtt.client as paho
from random import randint
import time
import psutil
```

_Donde se importan todas las librerias relevantes, como "paho.mqtt.client", "randint", "time" y "psutil", siendo las últimas tres útiles para generar valores aleatorios._

```
def on_publish(client, userdata, mid):
    print("mid: "+str(mid))

```

_Donde se crea una función que imprime el valor de "mid" actual, que, en este caso, representaría la cantidad de datos que se han enviado._

```
client = paho.Client()
client.on_publish = on_publish
client.connect("broker.mqttdashboard.com", 1883)
client.loop_start()
```

_Donde se llama la función definida anteriormente; y se conecta al Broker, que permite la salida de datos creados, para así poderlos mandar al espacio deseado._

```
while True:
    temperature = randint(1,30)
    (rc, mid) = client.publish("guerrac/velocidad",
    str(temperature), qos=1)
    print(temperature)
    time.sleep(30)
```

_Donde se crea un ciclo que se repetirá indefinidamente, para mandar datos de forma continua; se crea una variable llamada "temperatura", que tendrá un valor aleatorio del 1 al 30; se indica que dicho valor será publicado en el repositorio "guerrac/velocidad", dato que podrá leerse al utilizar el código visto en la sección anterior; se imprime el valor de temperatura enviado, útil para confirmar si son nuestros datos lo que se están enviando; y, finalmente, se da un tiempo de 30 segundos entre dato y dato enviado._
