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

Una vez instaladas las librerías, se necesitó de un código para transmitir los datos por medio del IoT a la base de datos de Firebase. El código completo puede ser consultado haciendo clic aquí.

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

```
// Insert Firebase project API Key
#define API_KEY "AIzaSyCkZtABLrWDkAvyqf8IRr5s3kIwp724vXo"//AIzaSyCush_8W74MW4SfN3NgmAFBr7GGDfwnjkA

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://corintios-5023e-default-rtdb.firebaseio.com"

//Define Firebase Data object
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;
```
_En esta sección del código se define la API del proyecto, la dirección de la base de datos y el código se autentifica el usuario._

```
unsigned long sendDataPrevMillis = 0;
int intValue;
float floatValue;
const int PIN_TO_SENSOR = 19; // GIOP19 pin connected to OUTPUT pin of sensor
int pinStateCurrent   = LOW;  // current state of pin
int pinStatePrevious  = LOW;  // previous state of pin

bool signupOK = false;
int count = 0;
DHT dht(DHTPIN, DHTTYPE);
```
_Aquí se declaran las variables utilizadas._

```
void setup() {
    Serial.begin(115200);
    delay(1);
    Serial.println(F("DHTxx test!"));
    pinMode(PIN_TO_SENSOR, INPUT); // set ESP32 pin to input mode to read value from OUTPUT pin of sensor
    dht.begin();

    Serial.println();
    Serial.print("Connecting to ");
    Serial.println(ssid);

    // WPA2 enterprise magic starts here
    WiFi.disconnect(true);
    WiFi.mode(WIFI_STA);   //init wifi mode
    //esp_wifi_set_mac(ESP_IF_WIFI_STA, &masterCustomMac[0]);
    Serial.print("MAC >> ");
    Serial.println(WiFi.macAddress());
    Serial.printf("Connecting to WiFi: %s ", ssid);
    
    esp_wifi_sta_wpa2_ent_set_identity((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
    esp_wifi_sta_wpa2_ent_set_username((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
    esp_wifi_sta_wpa2_ent_set_password((uint8_t *)EAP_PASSWORD, strlen(EAP_PASSWORD));
    esp_wifi_sta_wpa2_ent_enable();
    // WPA2 enterprise magic ends here


    WiFi.begin(ssid);

    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }

    Serial.println("");
    Serial.println("WiFi connected");
    Serial.println("IP address: ");
    Serial.println(WiFi.localIP());

///* Assign the api key (required) */
  config.api_key = API_KEY;

  /* Assign the RTDB URL (required) */
  config.database_url = DATABASE_URL;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
}
```
_En la sección `void setup()` se configuran las instrucciones iniciales ejecutadas al iniciar el programa. En este caso esto es el encendido del WiFi, la conexión de la dirección IP y MAC, la asignación de la llave API y la URL de la base de datos. Finalmente se inicia sesión a la base de datos con los datos colocados en secciones anteriores._


```
void loop() {

    pinStatePrevious = pinStateCurrent; // store old state
    pinStateCurrent = digitalRead(PIN_TO_SENSOR);   // read new state
  
    int analogValue = analogRead(LIGHT_SENSOR_PIN);
    int analogReading = analogRead(FORCE_SENSOR_PIN);
   
    float h = dht.readHumidity();
    // Read temperature as Celsius (the default)
    float t = dht.readTemperature();
    // Read temperature as Fahrenheit (isFahrenheit = true)
    float f = dht.readTemperature(true);
  
    // Compute heat index in Fahrenheit (the default)
    float hif = dht.computeHeatIndex(f, h);
    // Compute heat index in Celsius (isFahreheit = false)
    float hic = dht.computeHeatIndex(t, h, false);
  
    if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 15000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();
    // Write an Int number on the database path test/int
    if (Firebase.RTDB.setInt(&fbdo, "app_inventor/Luz", analogValue)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());

    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    //count++;
    if (Firebase.RTDB.setFloat(&fbdo, "app_inventor/Humedad", h)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    // Write an Float number on the database path test/float
    if (Firebase.RTDB.setFloat(&fbdo, "app_inventor/Temperatura",hic )){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }

   // Write an Int number on the database path test/int
    if (Firebase.RTDB.setInt(&fbdo, "app_inventor/Fuerza", analogReading)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
      //delay(10);
      //Firebase.RTDB.setInt(&fbdo, "ti/mov", pinStateP);
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }

   // Write an Int number on the database path test/int
    if (Firebase.RTDB.setInt(&fbdo, "app_inventor/Movimiento", pinStateCurrent)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
      delay(1);{
       Firebase.RTDB.setInt(&fbdo, "app_inventor/Movimiento", 0);
      }
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
  }
}
```

_En la sección `void loop()`, por su parte, se ejecutan las instrucciones que se llevarán a cabo indefinidamente. En esta sección se leen los sensores y se envía la información a la aplicación y al cátodo común de 7 segmentos en caso de que el código pueda conectarse satisfactoriamente a ellos. Si no se puede enviar los datos, se imprime el error que lo ocasionó._

Como notas finales del código:
- Es importante que las variables utilizadas no tengan un acento, puesto que, en caso de tenerlo, puede interferir en el funcionamiento del código, llegando a impedir la impresión (en el cátodo de 7 segmentos) de la variable ingresada en la aplicación de AppInventor, por ejemplo.

# Lectura de sensores

## ¿Qué es?

Para la lectura de datos, se utiliza un ESP32 en conjunto con los sensores correspondientes. Para la lectura de los sensores se hizo uso de la aplicación de [Arduino IDE](https://www.arduino.cc/en/software/), la cual nos permite conectar los sensores al ESP32 utilizado en las pruebas anteriores para el envío de datos. A continuación se listan los sensores utilizados para este proyecto:


## Sensor de Temperatura y Humedad

<img src="https://user-images.githubusercontent.com/118225979/203666220-a647abc1-7c21-413f-904b-01140a9bb04e.png" width=40% height=40%>

Este sensor permite medir los parámetros de temperatura y humedad presentes en el ambiente. Referente a la temperatura, es posible encontrar un valor de lectura en grados C° y F°.

## Sensor de Fuerza

<img src="https://user-images.githubusercontent.com/118225979/203666342-f7736ca5-ce91-4386-9022-f85ee2627bc5.png" width=40% height=40%>

El objetivo de este sensor es, como su nombre lo indica, sentir la fuerza aplicada a una membrana la cual cambia su resistencia interna y su presión. Puede medir así una fuerza proporcional a la presión aplicada sobre este, midiendo una presión de 100KΩ hasta 200Ω.

## Sensor de Presencia

<img src="https://user-images.githubusercontent.com/118225979/203666428-688ad79a-af30-448e-84bc-7fffa0f140cc.png" width=40% height=40%>

El sensor de presencia, o pasivo infrarrojo, tiene como objetivo detectar el movimiento mediante una lectura de radiación infrarroja que emiten todos los cuerpos proporcionalmente a su temperatura. De esta forma, es posible medir el movimiento que ocurre frente al sensor si se utilizan dos medidores infrarrojos y cada uno arroja señales distintas.

## Sensor de Luminosidad

<img src="https://user-images.githubusercontent.com/118225979/203666477-63b1dd79-baa6-4e16-bbb5-c583f55c3040.png" width=40% height=40%>

El sensor de luminosidad, o foto-resistor, se encarga de medir la cantidad de luz que recibe y transformar este valor en el de su resistencia eléctrica, lo que permite medir la iluminación que existe en un ambiente. En conjunto con el uso de resistencias, este sensor es de suma utilidad para modificar parámetros o simplemente medir la luminosidad en ambientes controlados o naturales.

## Conexión realizada

Para comprobar el funcionamiento de los sensores, fue importante llevar a cabo una conexión con la cual el ESP32 pudiera comunicarse con cada uno de los sensores. La conexión que se utilizó se presenta a continuación:

<img src="https://media.istockphoto.com/id/1147544807/vector/thumbnail-image-vector-graphic.jpg?s=612x612&w=0&k=20&c=rnCKVbdxqkjlcs3xH87-9gocETqpspHFXu5dIGB4wuM=" width=40% height=40%>


Tal y como se puede apreciar, en este sistema se logran colocar todos los sensores necesarios. De la misma forma, utilizamos cables macho-hembra, macho-macho y hembra-hembra para llevar a cabo las conexiones. La colocación de los sensores es igualmente importante, pues en conjunto con el código, de esta depende el resultado.

# Python

## ¿Qué es?

Python es un lenguaje de programación de alto nivel creado en 1991. Es conocido por su facilidad de desarrollo gracias a su sintaxis, gran biblioteca de códigos, . Es modular, de código abierto y es utilizado en múltiples áreas de desarrollo, como análisis de datos, inteligencia artificial, desarrollo web, gráficos, videojuegos, etc. Puede también ser utilizado para el envío y lectura de datos por medio de bases de datos.

En esta ocasión, utilizamos los códigos de Python para hacer lo siguiente:
* Leer la información mandada a la base de datos, más en específico la que corresponde el campo "Número"
* Evaluar dicho dato y ver si, este, es mayor a 9
* En caso de ser mayor, el código deberá ser capaz de modificar el campo "Usuario" a "Elemento mayor a 9"

## Acceder a Firebase

Antes de siquiera poder pensar en leer y enviar información, lo primero es crear un código que nos permita acceder a la base de datos. El código completo puede ser encontrado [**aquí**](https://github.com/A01736353/RetoFirebase/blob/main/leer_escribir.py). A continuación se explica el uso de las piezas de código:

`import pyrebase`
_Donde se importó la librería "pyrebase", que nos brinda las funcionalidades necesarias para interactuar con la base de datos en Firebase._

```
config = {
"apiKey": "AIzaSyCkZtABLrWDkAvyqf8IRr5s3kIwp724vXo",
"authDomain": "corintios-5023e.firebaseapp.com",
"databaseURL": "https://corintios-5023e-default-rtdb.firebaseio.com/",
"projectId": "corintios-5023e",
"storageBucket": "corintios-5023e.appspot.com",
"messagingSenderId": "65486733713",
"appId": "1:65486733713:web:cbe0776a0cf8fadefbda30",
"measurementId": "G-SBB7DD27KG"
}
```
_Donde se agregan todos lo aspectos necesarios para que se acceda a NUESTRA base de datos en Firebase, como apiKey, databaseURL, etc._

```
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
```
_Donde se inicializa el acceso a nuestra base de datos._

```
#reading some atributes of the onKey elements
all_users = db.child("app_inventor").get()
i = 0
for users in all_users.each():
    if (i == 4):
        break
    print(users.val())
    i = i + 1
num = int(users.val())
print("Valor de Número: ")
print(num)
```
_Donde se lee el número otorgado por la Aplicación de AppInventor._


```
#undating "usuario" data
if (num > 9):
    db.child("app_inventor").update({"Usuario":"Elemento mayor a 9"})
    print("Actualizado")
else:
    print("No Actualizado")
```
_Donde actualiza la información en caso de que el elemento sea mayor a 9_



### Lectura de Datos

Ya habiendo accedido a la base de datos toca leer los datos que nos conciernen; para esto, se utilizaron las siguientes piezas de código:

`all_users = db.child("app_inventor").get()`

_Donde se crea una variable llamada "all_users" que almacena todos los campos almacenados en la sección "app_inventor" de nuestra base de datos._

```
i = 0
for users in all_users.each():
    if (i == 4):
        break
    print(users.val())
    i = i + 1
```

_Donde se crea un ciclo para leer cada dato guardado en "all_users" y lo almacena en "users"; cabe mencionar que, el contador, se hizo para poder asegurar que, el ultimo dato leído, sea el correspondiente al campo "Número" para, así, asegurar que se trabaja con lo que nos concierne._

```
num = int(users.val())
print("Valor de Número: ")
print(num)
```

_Donde el valor guardado en "users", que es un string, se convierte en un int para que se pueda trabajar con él._

### Envío de Datos

Ya teniendo almacenado el valor que nos importa, solo falta analizarlo y, si es el caso, modificar la base de datos; para esto, se utilizaron la siguiente pieza de código:

```
if (num > 9):
    db.child("app_inventor").update({"Usuario":"Elemento mayor a 9"})
    print("Actualizado")
else:
    print("No Actualizado")
```

_Donde se hace un condicional que checa si, "num" es mayor a 9; si sí, se accede al campo usuario y se modifica su contenido al texto "Elemento mayor a 9"; si no, no modifica nada en la base de datos._

## Prueba de Ejecución

### Número Menor a 9

### Número Mayor a 9