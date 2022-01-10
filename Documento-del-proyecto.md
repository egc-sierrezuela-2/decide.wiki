El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[González García, Fernando](https://github.com/fergongar1) | 75 | 08 | 346 | 14 | 06 | Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación por email, Autenticación mediante redes sociales, Validación email único en registro
[León Gómez, Adriana](https://github.com/adrleogom) | 70 | 28 | 488 | 09 | 08 | Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación mediante redes sociales 
[Romero Costa, Iván](https://github.com/ivaromcos-us) | 70 | 04 | 157 | 13 | 06 | Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación por email 
[Ruiz-Henestrosa Ruiz, Jorge Luis](https://github.com/jorruirui1) | 70 | 07 | 355 | 15 | 08 | Página de inicio, Validación email único en registro, Registro de usuarios. Formulario de registro que crea nuevos usuarios
[Sanabria Cabeza, Alejandro](https://github.com/alesancab1) | 70 | 14 | 419 | 15 | 09 | Validación email único en registro, Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios
**TOTAL** | 355  | 61 | 1765 | 49 | 16 | Página de inicio, Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación mediante redes sociales, Autenticación por email, Validación email único en registro,  

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
* [decide-part-sierrezuela-1](https://github.com/egc-sierrezuela1/decide): breve descripción de la integración 
* [decide-part-sierrezuela-3](https://github.com/egc-sierrezuela-3/decide): breve descripción de la integración 

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Descripción del sistema (1.500 palabras aproximadamente)

Tal y como se menciona en dicho repositorio, Decide “se trata de un proyecto educativo, pensado para el estudio de sistemas de votación, por lo que prima la simplicidad por encima de la eficiencia cuando sea posible”.
### 1.Descripción a nivel arquitectónico
Decide es una aplicación desarrollada en Python mediante el framework Django, siguiendo una estructura arquitectónica muy similar al patrón Modelo-Vista-Controlador (MVC). En el caso de Decide se sigue un patrón basado en Model-Template-View (MTV), en el que los modelos sirven para acceder a la información, las Views almacenan la lógica y tratan la información de los modelos y las Templates se utilizan para mostrar la información al usuario. Los modelos se encuentran en el archivo models.py, las views en el archivo views.py y las templates en la carpeta templates.

Tal y como se ha mencionado anteriormente, la aplicación ha sido desarrollada mediante el framework de Django. El flujo de ejecución de las aplicaciones que hacen uso de este framework suele ser el siguiente:

1.      El usuario realiza una petición HTTP a través de una url ubicada en el archivo urls.py
2.	Esta url está asociada a una vista (view), la cual se encarga de procesar la petición. Para ello, utiliza el modelo para leer/escribir datos y después produce una respuesta HTTP, enviando los datos pertinentes a una template (view).
3.	La plantilla recibe los datos de la vista y muestra el resultado producido por la vista.

### 2. Componentes del sistema
El sistema Decide se divide en varios módulos, tal y como define Wadobo en este documento:

•	Autenticación. Módulo que permite iniciar sesión a los votantes a la hora de votar.

•	Censo. Módulo que registra las personas que pueden votar en una votación.

•	Votaciones. Este módulo se encarga de crear las votaciones y sus características.

•	Cabina de votación. La cabina de votación muestra la interfaz para votar.

•	Almacenamiento de votos cifrados. El almacenamiento de votos se encarga de guardar los votos cifrados en una base de datos.

•	Recuento / MixNet. El módulo de MixNet también está bastante relacionado con el cifrado de votos. Tal y como menciona Wadobo, una mixnet es “una red de ordenadores que generarán una clave compartida para cifrar los votos”. Por tanto, un voto será descifrado para recuento cuando todos los componentes de la mixnet se pongan de acuerdo.

•	Post-procesado. El post-procesado recoge los valores calculados por el módulo de recuento y los transforma en un resultado.

•	Visualizaciones de resultados. Por último, el módulo de visualización se encarga de representar los resultados del post-procesado.
 
A continuación se resume brevemente las relaciones entre los distintos módulos:

* 	El eje central del sistema decide es el módulo de votaciones. Todos los módulos dependen de él en algún aspecto.
* 	El módulo de autenticación está relacionado con cabina y censo, los cuales también están estrechamente relacionados con el módulo de votación. Se debe comprobar que la persona que va a votar mediante la cabina ha iniciado sesión en la aplicación y que, además, se encuentra censada en la votación correspondiente.
* 	El módulo de cabina, a su vez, depende del módulo de almacenamiento. El almacenamiento, como se ha explicado previamente, guarda el resultado votado en la cabina de votación de manera cifrada. El módulo MixNet recoge los votos del almacenamiento y los descifra de manera que no se sepa las opciones que han votado las personas.
* 	Por último, el post-procesado recoge los recuentos realizados sobre la votación pertinente y utiliza un método determinado para producir el resultado final. Gracias al post-procesado, el módulo de visualizer muestra los resultados de la votación de alguna manera (gráfica, tablas, estadísticas…).

El equipo egc-sierrezuela-2 se ha encargado de realizar incrementos funcionales sobre los módulos de autenticación y almacenamiento, tal y como se detalla en el siguiente apartado.

###3. Incrementos Funcionales



### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega