# CONTENIDOS
* [¿Qué es?](https://github.com/A01736353/RetoFirebase/wiki/MIT-App-Inventor#qu%C3%A9-es)
* [Pantalla - Presentación](https://github.com/A01736353/RetoFirebase/wiki/MIT-App-Inventor#presentaci%C3%B3n)
* [Pantalla - Screen 1](https://github.com/A01736353/RetoFirebase/wiki/MIT-App-Inventor#screen-1)

# ¿Qué es?

MIT App Inventor es un entorno de desarrollo de software que tiene como finalidad la creación de aplicaciones. Desarrollada originalmente por el Instituto Tecnológico de Massachusetts, y adoptada posteriormente por Google, tiene como finalidad la creación de aplicaciones móviles para dispositivos Android mediante técnicas constructivistas y colocando un especial interés en el aspecto educativo del desarrollo de las aplicaciones. Pretende también hacer accesible la programación, lo cual se ha visto realizado con sus más de 4 millones de aplicaciones generadas.

## Interfaz de App Inventor

MIT App Inventor cuenta con una interfaz un tanto intuitiva para su desarrollo de aplicaciones. En la parte posterior, cuenta con pestañas que tienen como finalidad colocar las opciones más generales a la hora de administrar proyectos, como la creación, apertura o exportación de los mismos. Debajo de esta se encuentran los botones de administración de pantallas, así como la distinción entre los dos apartados más importantes de la aplicación:


- Designer, en donde es posible crear las interfaces y añadir los componentes con las propiedades necesarias.
- Blocks, en donde se lleva a cabo la programación mediante el uso de bloques funcionales, los cuales pueden ser añadidos, modificados o eliminados para brindar funcionalidad a los elementos del Designer.

### Designer
En la parte central e inferior de la aplicación se encuentra la interfaz del Designer si esta está seleccionada. Como secciones posee Palette, Viewer, Componentes y Properties. En el caso de la Palette, aquí es posible crear los elementos de la interfaz; en Viewer se puede añadir cada uno de estos, mover de lugar gráficamente y seleccionar elementos para modificarlos en la pestaña de Properties. En la sección de Components se tiene la distribución jerárquica de los elementos, con el fin de que estos se muevan de lugar de acuerdo a su correspondencia.

<img src="https://user-images.githubusercontent.com/93628856/203442201-a256eb6b-fa41-4f6e-88d8-a5e5efd6171f.png" width=55% height=55%>

### Blocks
En este apartado tenemos las secciones de Blocks y Viewer. En la primera, es posible generar los bloques tanto con opciones predeterminadas como en base a los elementos de la pantalla seleccionada. Estos pueden ser arrastrados al Viewer, donde se pueden colocar en conjunto.

<img src="https://user-images.githubusercontent.com/93628856/203442255-0536e122-7186-4307-a740-95b376205300.png" width=55% height=55%>


# Pantalla - Presentación

Una vez entendidos los elementos del MIT App Inventor, fue posible el diseño de la aplicación que sería utilizada para la transmisión de los datos. Haciendo uso de las herramientas, fue posible generar un diseño de la pantalla de presentación, la cual se mostraría al iniciar la aplicación, siendo su único objetivo el mostrar el nombre de la aplicación y los integrantes, sirviendo como una presentación antres de entrar al apartado funcional.

## Designer
En el apartado visual de esta pantalla, al no buscar que haya inter
acción con el usuario, lo único que se hizo fue agregar varias Labels mostrando la información relevante (nombre de la aplicación, nombre y matrícula de los integrantes, y un "logo"); siendo lo único a denotar el uso de un Clock con un intervalo de 5 segundos, que toma relevancia en la siguiente sección.

<img src="https://user-images.githubusercontent.com/93628856/203441929-ee510fb7-0c7e-43ed-8289-f21e2a81105e.png" width=55% height=55%>

## Blocks
En el apartado del código de esta pantalla, este se compone de solo dos Blocks para determinar su comprtamiento, en el primero se indicó que, cuando se inicializara la aplicación en la pantalla de presentación, el Clock que agregamos se activaría; y, en el segundo, se definió que, cuando Clock terminase su tiempo, se pasaría a la pantalla de funcionalidad Screen 1.

<img src="https://user-images.githubusercontent.com/93628856/203442079-9fbe8716-9f23-4103-bd9d-f68980004f4c.png" width=55% height=55%>

# Pantalla - Screen 1

Habiendo creado la pantalla de presentación de la aplicación, se prosiguió por la pantalla de funcionalidad, la cual tiene dos objetivos principales, mostrar los datos mandados a la base de datos de Firebase, provenientes de los sensores de humedad, temperatura, luz, fuerza y movimiento, que se instalaron; y a su vez, ser capaz de mandar dos números a la misma base de datos.

## Designer
En el apartado visual de esta pantalla, además de las Labels agragadas para mostrar la información relevante, también se agregaron dos TextBox, para que el usuario pueda introducir los dos números a enviar, y un Button, que serviría para enviar dichos números a la base de datos.

<img src="https://user-images.githubusercontent.com/93628856/203444066-4d2eea75-e1bd-4c00-8f6b-067e42ef39b2.png" width=55% height=55%>

## Blocks
En el apartado del código de esta pantalla, este se compone de solo dos Blocks para determinar su comportamiento, en el primero se indicó, si hay algún cambio en los datos en Firebase, estos se mostrarían en sus respectivas Labels; y, en el segundo, se definió que, cuando se le diera clik al Button, se tomarían los valores introducidos en ambas TextBox y, estas, se mandarían a la base de datos en un formato decimal.

<img src="https://user-images.githubusercontent.com/93628856/203444243-106338b5-3b05-43bc-b2a2-c7cadfd83892.png" width=55% height=55%>
