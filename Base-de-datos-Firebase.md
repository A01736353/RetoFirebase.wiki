# CONTENIDOS

* [Creación de una Base de Datos](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#creaci%C3%B3n-de-la-base-de-datos)
* [Proceso de Creación](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#proceso-de-la-creaci%C3%B3n-de-la-base-de-datos)
* [Configuración de Firebase](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#configuraci%C3%B3n-de-firebase)

# Creación de una Base de Datos

Como primer paso de este proyecto final (o reto), se tuvo que llevar a cabo la creación de una base de datos en una plataforma que permitiese almacenar estos datos, hacer pruebas con ellos, y que tuviera compatibilidad con los sistemas que se utilizarían más adelante en las pruebas.

En este caso en específico, se optó por usar Firebase, la cual es un conjunto de herramientas para la creación de bases de datos y almacenamiento de datos 
por parte de Google. Se decidió tomar esta opción gracias a que:

- Es una plataforma **gratuita**, por lo que no es necesario pagar para acceder a sus servicios.
- Es una plataforma **compatible** con las herramientas posteriores (**Python, Arduino y AppInventor**)
- Tiene las **herramientas necesarias** para administrar la base de datos, su autenticación y transferencia de datos.

# Proceso de Creación

- Como primer paso se accedió a [**Firebase**](https://firebase.google.com/?hl=es) y se inició sesión con la cuenta institucional
- Una vez realizado este paso, se hizo clic en "Comenzar" y "Crear un proyecto" respectivamente
- Aquí se asignó un nombre del proyecto, un identificador único y se seleccionó como organización de Google Cloud a itesm.mx
- Se desactivó la opción de Google Analytics así como las funciones experimentales.

# Configuración de Firebase

Una vez en la consola de Firebase, es posible encontrar la información necesaria para la configuración de nuestra base de datos en la sección de _____. De forma específica, la configuración del proyecto actual es: 

```
config = {`
"apiKey": "AIzaSyCkZtABLrWDkAvyqf8IRr5s3kIwp724vXo",
"authDomain": "corintios-5023e.firebaseapp.com",
"databaseURL": "https://corintios-b5b06-default-rtdb.firebaseio.com",
"projectId": "corintios-5023e",
"storageBucket": "corintios-5023e.appspot.com",
"messagingSenderId": "65486733713",
"appId": "1:65486733713:web:cbe0776a0cf8fadefbda30",
"measurementId": "G-SBB7DD27KG"
}
```

_Esta se utilizará para enviar las instrucciones de los códigos a la base de datos de Firebase._