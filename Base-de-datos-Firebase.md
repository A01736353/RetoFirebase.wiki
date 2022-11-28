# CONTENIDOS

* [Creación de una Base de Datos](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#creaci%C3%B3n-de-una-base-de-datos)
* [Proceso de Creación](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#proceso-de-creaci%C3%B3n)
* [Configuración de Firebase](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#configuraci%C3%B3n-de-firebase)
* [Creación de Realtime Database](https://github.com/A01736353/RetoFirebase/wiki/Base-de-datos-Firebase#creaci%C3%B3n-de-realtime-database)

# Creación de una Base de Datos

Como primer paso de este proyecto final (o reto), se tuvo que llevar a cabo la creación de una base de datos en una plataforma que permitiese almacenar estos datos, hacer pruebas con ellos, y que tuviera compatibilidad con los sistemas que se utilizarían más adelante en las pruebas.

En este caso en específico, se optó por usar Firebase, la cual es un conjunto de herramientas para la creación de bases de datos y almacenamiento de datos por parte de Google. Se decidió tomar esta opción gracias a que:

- Es una plataforma **gratuita**, por lo que no es necesario pagar para acceder a sus servicios.
- Es una plataforma **compatible** con las herramientas posteriores (**Python, Arduino y AppInventor**)
- Tiene las **herramientas necesarias** para administrar la base de datos, su autenticación y transferencia de datos.

# Proceso de Creación

- Como primer paso se accedió a [**Firebase**](https://firebase.google.com/?hl=es) y se inició sesión con la cuenta institucional
- Una vez realizado este paso, se hizo clic en "Comenzar" y "Crear un proyecto" respectivamente

<img src="https://user-images.githubusercontent.com/118225979/203665001-c9645b0d-7743-48a0-8811-7819c7d938e9.png" width=70% height=70%>

- Aquí se asignó un nombre del proyecto, un identificador único y se seleccionó como organización de Google Cloud a itesm.mx

<img src="https://user-images.githubusercontent.com/118225979/203665072-1c32f8d7-a38e-4852-a67b-a3225c0c1ec7.png" width=70% height=70%>

- Se desactivó la opción de Google Analytics así como las funciones experimentales.

<img src="https://user-images.githubusercontent.com/118225979/203666713-840e1645-968d-47bb-8bbc-ede8ce9be29b.png" width=70% height=70%>


# Configuración de Firebase

Una vez dentro de la consola de Firebase, se accede a la tuerca de configuración y se selecciona la pestaña de "Configuración del Proyecto". Aquí, es posible encontrar la configuración del SDK, la cual será utilizada en los códigos para ligarlos a la base de datos.

<img src="https://user-images.githubusercontent.com/118225979/203665901-58169b17-385c-4556-9f32-276772eae040.png" width=70% height=70%>

La configuración SDK del proyecto actual es la siguiente:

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

Ahora, en la pestaña de Autenticación, y en Sign Method, se habilitan los proveedores de acceso mediante correo electrónico y de forma anónima.

<img src="https://user-images.githubusercontent.com/118225979/203664568-363d37bc-7cb3-4d34-868e-b0b469660f55.png" width=70% height=70%>

# Creación de Realtime Database

Ya configurado el Firebase, se procede a acceder al apartado _Realtime Database_, desde la sección _Compilación_.

<img src="https://user-images.githubusercontent.com/93628856/204352302-10d99a3e-1bb5-4d92-afa0-48f3c78860ba.png" width=70% height=70%>

Estando en este espacio, se selecciona _Crear una base de datos_ y se selecciona a _Estados Unidos (us-central1)_ como la ubicación de la base de datos.

<img src ="https://user-images.githubusercontent.com/93628856/204352939-d0c37962-51fd-4c55-ada7-bd1ba5f2a1d0.png" width=70% height=70%>

De aquí seleccionamos _Comenzar en modo bloquedo_ para tener reglas inciales en nuestra base de datos.

<img src ="https://user-images.githubusercontent.com/93628856/204353983-d5448053-de91-47b0-b87a-3f3aec9b8bc3.png" width=70% height=70%>

Finalmente, ya habiendo creado la base de datos, entramos a la sección de _Reglas_ y modificamos los apartados _write_ y _read_ a _true_; esto para permitir a todos los usuarios que entren a nuestra base de datos la escritura y lectura de los datos almacenados.

<img src="https://user-images.githubusercontent.com/93628856/204354517-021b9bcf-9989-40d7-927e-133efe9981a6.png" width=70% height=70%>
