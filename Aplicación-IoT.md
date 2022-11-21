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

Una vez instaladas las librerías, se necesitó de un código para transmitir los datos por medio del IoT a la base de datos de Firebase. Para ello ocupamos el siguiente código:









# Lectura de sensores

## ¿Qué es?

Para la lectura de datos, se utiliza un ESP32 en conjunto con los sensores correspondientes. Para la lectura de los sensores se hizo uso de la aplicación de [Arduino IDE](https://www.arduino.cc/en/software/), la cual nos permite conectar los sensores al ESP32 utilizado en las pruebas anteriores para el envío de datos. A continuación se listan los sensores utilizados para este proyecto:

## Sensor de Temperatura y Humedad

Este sensor permite medir los parámetros de temperatura y humedad presentes en el ambiente. Referente a la temperatura, es posible encontrar un valor de lectura en grados C° y F°.


## Sensor de Fuerza



## Sensor de Presencia



## Sensor de Luminosidad


## Conexión realizada

Para comprobar el funcionamiento de los sensores, fue importante llevar a cabo una conexión con la cual el ESP32 pudiera comunicarse con cada uno de los sensores. La conexión que se utilizó se presenta a continuación:

<img src="https://media.istockphoto.com/id/1147544807/vector/thumbnail-image-vector-graphic.jpg?s=612x612&w=0&k=20&c=rnCKVbdxqkjlcs3xH87-9gocETqpspHFXu5dIGB4wuM=" width=40% height=40%>


Tal y como se puede apreciar, en este sistema se logran colocar todos los sensores necesarios. De la misma forma, utilizamos cables macho-hembra, macho-macho y hembra-hembra.

# Python

## ¿Qué es?

Python es un lenguaje de programación de alto nivel creado en 1991. Es conocido por su facilidad de desarrollo gracias a su sintáxis, gran biblioteca de códigos, . Es modular, de código abierto y es utilizado en múltiples áreas de desarrollo, como análisis de datos, inteligencia artificial, desarrollo web, gráficos, videojuegos, etc. Puede también ser utilizado para el envío y lectura de datos por medio de bases de datos.

En esta ocasión, utilizamos los códigos de Python para el envío de datos en conjunto con la base de datos generada en Firebase.

## Envío de Datos

Como segundo lenguaje se encuentra el uso de Python, junto con una IDE que soporte este lenguaje, para poder leer y escribir en la base de datos. En este caso en concreto utilizamos Replit como IDE, así como un código en lenguaje Python para enviar mensajes en la base de datos de Firebase. El código utilizado es el siguiente:




## Lectura de Datos

El código generado para la lectura de datos se muestra a continuación:

---------------INSERTAR CODIGO--------------