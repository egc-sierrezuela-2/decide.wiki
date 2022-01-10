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
* [decide-part-sierrezuela-1](https://github.com/egc-sierrezuela1/decide): El grupo de sierrezuela 1 se ha encargado del modulo de cabina el cual esta ligado estrechamente con el modulo de autentificación en el que nosotros trabajamos, para la integración hemos tenido que adecuar el inicio de sesión para que integrase bien con las funcionalidades de cabina ya que esta requiere del inicio de sesión y la correcta asignación de los tokens para funcionar.
En concreto se ha adaptado el inicio de sesión de los super usuarios para que estos generen un token necesario para realizar el tally de una votación.

* [decide-part-sierrezuela-3](https://github.com/egc-sierrezuela-3/decide): El grupo de sierrezuela 3 se ha encargado de los módulos de censo y visualización, para la integración, en el caso del censo hemos añadido al registro y al modelo de los usuarios nuevos parámetros como sexo o edad que permitían funcionalidades del filtrado en el censo según esto parámetros, posteriormente se añadieron los atributos región y dirección IP para mejorar esta funcionalidad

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

Como se ha mencionado anteriormente nuestro grupo se ha encargado de los módulos de autenticación y de almacenamiento, para facilitar la descripcion realizaremos una separación entre ambos modulos.

### Almacenamiento

Entre las funcionalidades de almacenamiento se ha implementado un nuevo registro que cuenta con los atributos: Nombre de Usuario, Correo, Contraseña, Edad y Sexo. Estos campos permitiran luego que podamos hacer diferentes filtraciones de los usuarios, además, existe otro atributo que se genera de forma automática llamado Ip que localiza la dirección IP del dispositivo y localizarla asi en una región especifica.

Como método alternativo hemos implementado la posibilidad de iniciar sesión mediante distintas redes sociales, específicamente podremos acceder a la web de decide usando nuestra cuenta de GitHub, con nuestra cuenta de Linkedin o con la cuenta de Facebook.




## Visión global del proceso de desarrollo

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

Para la gestión de este proyecto hemos hecho uso de la herramienta GitHub con la cual hemos creado un repositorio central del cual se han creado los repositorios remotos en los que trabajar de manera mas cómoda y simple.

Dentro del repositorio de nuestro subgrupo el desarrollo ha estado condicionado según las normas que estipulamos para las distintas etapas del proyecto, estas son:

**Creación de incidencias**

La primera fase de la organización del proyecto ha sido la creación de issues de GitHub mediante un tablero Kanban clásico que consta de 4 columnas.
La primera es donde creamos inicialmente las tareas llamada ToDo, una vez que estas tareas hayan comenzado a realizarse se pasarán a la columna In Progress, hecho el commit de esa tarea, en principio finalizada, pasara al estado in Review donde otro compañero del grupo deberá revisar el commit y validarlo tal y como explicaremos más adelante. Tras todo esto si la issue ha sido correctamente validada podremos cerrarla y moverla finalmente a la columna de Done donde cerraremos la issue y la daremos por finalizada.

Además las issues estarán correctamente etiquetadas que nos ayudara a tener una pauta mas visual de algunas de las características de las incidencias como ejemplos de etiquetas tenemos las de "type" que nos indican si la issue es interna o extern, "functionality","bug","documentation" o "test" que nos indican la naturaleza de la issue o "priority" que nos muestra la urgencia de resolver la issue.

**Desarrollo**

Tras haber creado una incidencia esta se asignara a un miembro del equipo o a varios de ellos para que estos la realicen, para realizar la issue lo primero que haremos será crear una nueva rama con un nombre adecuado según la nomenclatura acordada que se componga de la naturaleza de la issue, el módulo al que pertenece y el número de issue al que se asocia. Tras crear la rama comenzará el desarrollo, para las tareas más complicadas asociadas a varios miembros hemos usado técnicas de Pair Programming que nos han facilitado la realización de las tareas más complicadas.
Una vez terminado el desarrollo y se haya comprobado la inexistencia de errores se realizará un commit cuyo nombre y contenido se adecuara a la plantilla descrita en el documento de Gestión de Commits, una vez realizado el commit este debe ser revisado por otro miembro del equipo dando paso a la fase de testeo.

**Testeo**

En la fase de testeo un integrante del grupo probará el commit implementado y se asegurará de que no se encuentren fallos en la web o en caso de que sea un test que los test se ejecuten correctamente y la salida sea la esperada. Una vez testeado y comprobado el usuario a cargo de la revisión del commit podrá aceptarlo o rechazarlo, en ambos casos la issue se moverá de fase bien a In Progress si se rechaza el commit, o si por el contrario se acepta la revisión podremos cerrar la issue para colocarla en Done y darla por finalizada.

**Integración**
Como última fase del desarrollo realizamos integración, esta es la fase más complicada y la que más conflictos genera para realizarla hemos contactado mediante la herramienta de comunicación Discord y hemos resuelto los conflictos originados en una reunión con miembros de ambos subgrupos estas tareas de integración se trataran de igual forma que las issues corrientes y pasaran por los mismos procesos de desarrollo y testeo para poder darlas por finalizadas.
 


### Entorno de desarrollo
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 


Todos los miembros del grupo han seguido las instrucciones dadas en las clases practicas para la configuración del entorno, todos los integrantes han trabajado en el sistema operativo de Linux, en un principio se intentó hacer uso de maquinas virtuales como VirtualBox pero escuchando las sugerencias de los profesores se descartó rápidamente esta idea, la instalación del sistema operativo se llevo a cabo de forma rapida y sencilla superando las expectativas del equipo de desarrollo.
La mayoria de los miembros han optado por una partición del disco duro en la que han instalado el nuevo sistema operativo, sin embargo, existen dos excepciones en las que en un caso se ha optado por instalar el sistema en un USB preparado para el arranque con un programa externo, como Rufus. La segunda excepción consiste en un miebro del equipo cuyo sistema esta instalado en un ordenador de sobremesa, al cual accede mediante TeamViewer una herramienta de control remoto para usarlo durante las practicas o en periodos en los que debía estar lejos del ordenador principal.

WSL, o Windows Subsystem for Linux, es un subsistema de Windows que aporta una interfaz que simula un Kernel de Linux, y permite correr aplicaciones propias de Ubuntu dentro del propio sistema Windows. Un miembro del equipo decidió utilizar esta vía hasta la aparición de la necesidad del uso de contenedores. Dado que no se trata de un kernel de Linux real, no se permiten realizar operaciones que involucren a su núcleo, como la construcción de controladores o cualquier otro movimiento que lo involucre y dependan de él, como es el caso de Docker

**Herramientas de desarrollo**

Para el desarrollo del código todos los miembros del equipo han usado Visual Studio Code siguiendo la recomendación de los profesores, en esta herramienta hemos podido instalar distintas extensiones para el desarrollo de las funcionalidades como compatibilidad con GitHub o distintos plugins de Python.
Tras esto hemos configurado el entorno virtual según las indicaciones dadas en las clases practicas además de la creación de base de datos mediante postgres.
Por último para realizar los test de navegación hemos hecho uso del framework de Selenium para simular los movimientos que harían usuarios reales en nuestra aplicación.

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Nuestro grupo ha completado correctamente los objetivos planeados para el desarrollo del proyecto y se encuentra complacido, de manera general, con el trabajo realizado y los resultados obtenidos. Nos gustaría destacar tanto el proceso de gestión de incidencias como el proceso de gestión del código fuente, ya que estos han sido claves para conseguir los objetivos propuestos.
Se ha seguido rigurosamente los planes de gestión de incidencias y de gestión de código fuente establecido lo que nos ha permitido tener una organización muy superior a la obtenida en proyectos anteriores, además la gestión correcta de commits nos ha permitido realizar reset de forma mas clara y ver los cambios dados aunque gracias a la estrategia de testeo esto no ha sido tan común como en anteriores proyectos.
Por otro lado la organización de ramas por cada tarea nos ha resultado muy ordenado y claro, nos ha simplificado como integrar cambios y nos ha dado mucho mas control en caso de error para no traspasar errores a ramas claves, en general esta estrategia ha sido clave para el desarrollo del producto.

Como caso negativo que mejorar en un futuro es la integración la cual ha sido efectuada al final del ciclo de vida del producto, esto ha dado muchos conflictos como varias funciones de inicio de sesión que no podían integrarse fácilmente al ser muy distintas.
creemos que la integración en etapas más tempranas habría facilitado la resolución de conflictos.
También pensamos que hubiera sido positivo realizar más reuniones de seguimiento, pese a que la comunicación entre grupos ha sido constante y buena creemos que aumentar el número de estas hubiera evitado algunos de los conflictos.

Quedan pendientes como futuras implementaciones una serie de ideas que por diversos motivos se ha decidido no incluir en el proyecto por el momento.

* Edición de Voto: Hubiese sido interesante que los usuarios tuviesen la posibilidad de editar un voto ya emitido, esto no se ha podido implementar por conflictos con cabina y con votación pero nos parece una funcionalidad que aportaría mucha riqueza al proyecto.

* Implementación de MongoDB: Se ha intentado integrar nuestra base de datos con una base de datos no relacional como MongoDB, sin embargo nos ha dado muchos problemas con la herramienta de desarrollo y se ha descartado la idea, no obstante, 

* Confirmación de Voto por Email: Sería muy interesante que al usuario le llegara una confirmación de voto realizado correctamente por email sin embargo no se ha podido implementar esta funcionalidad.

Para terminar, como conclusión general, estamos satisfechos con la gestión interna realizada en nuestro equipo
hemos sacado buenas lecciones aprendidas que aplicar en un futuro, y errores de los que aprender para seguir mejorando en nuestra gestión de proyectos.