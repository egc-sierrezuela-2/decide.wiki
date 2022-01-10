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

## Nombre del proyecto: decide-part-sierrezuela-2
* Grupo de clase: 2
* Curso: 4º Ingeniería de Software
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración


Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[González García, Fernando](https://github.com/fergongar1) | 75 | [08](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [346](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [14](https://github.com/egc-sierrezuela-2/decide/projects) | [06](https://github.com/egc-sierrezuela-2/decide/projects) | Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación por email, Autenticación mediante redes sociales, Validación email único en registro
[León Gómez, Adriana](https://github.com/adrleogom) | 70 | [28](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [488](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [09](https://github.com/egc-sierrezuela-2/decide/projects) | [08](https://github.com/egc-sierrezuela-2/decide/projects) | Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación mediante redes sociales 
[Romero Costa, Iván](https://github.com/ivaromcos-us) | 70 | [04](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [157](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [13](https://github.com/egc-sierrezuela-2/decide/projects) | [06](https://github.com/egc-sierrezuela-2/decide/projects) | Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación por email 
[Ruiz-Henestrosa Ruiz, Jorge Luis](https://github.com/jorruirui1) | 70 | [07](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [355](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [15](https://github.com/egc-sierrezuela-2/decide/projects) | [08](https://github.com/egc-sierrezuela-2/decide/projects) | Página de inicio, Validación email único en registro, Registro de usuarios. Formulario de registro que crea nuevos usuarios
[Sanabria Cabeza, Alejandro](https://github.com/alesancab1) | 70 | [14](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [419](https://github.com/egc-sierrezuela/decide/graphs/contributors) | [15](https://github.com/egc-sierrezuela-2/decide/projects) | [09](https://github.com/egc-sierrezuela-2/decide/projects) | Validación email único en registro, Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios
**TOTAL** | 355  | 61 | 1765 | 49 | 16 | Página de inicio, Panel de control general con información en tiempo real por sexo y por IP/región, Registro de usuarios. Formulario de registro que crea nuevos usuarios, Autenticación mediante redes sociales, Autenticación por email, Validación email único en registro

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
#### 1.Descripción a nivel arquitectónico
Decide es una aplicación desarrollada en Python mediante el framework Django, siguiendo una estructura arquitectónica muy similar al patrón Modelo-Vista-Controlador (MVC). En el caso de Decide se sigue un patrón basado en Model-Template-View (MTV), en el que los modelos sirven para acceder a la información, las Views almacenan la lógica y tratan la información de los modelos y las Templates se utilizan para mostrar la información al usuario. Los modelos se encuentran en el archivo models.py, las views en el archivo views.py y las templates en la carpeta templates.

Tal y como se ha mencionado anteriormente, la aplicación ha sido desarrollada mediante el framework de Django. El flujo de ejecución de las aplicaciones que hacen uso de este framework suele ser el siguiente:

1.      El usuario realiza una petición HTTP a través de una url ubicada en el archivo urls.py
2.	Esta url está asociada a una vista (view), la cual se encarga de procesar la petición. Para ello, utiliza el modelo para leer/escribir datos y después produce una respuesta HTTP, enviando los datos pertinentes a una template (view).
3.	La plantilla recibe los datos de la vista y muestra el resultado producido por la vista.

#### 2. Componentes del sistema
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

#### 3. Incrementos Funcionales

Como se ha mencionado anteriormente nuestro grupo se ha encargado de los módulos de autenticación y de almacenamiento, para facilitar la descripcion realizaremos una separación entre ambos modulos.

##### Descripción de Autenticación

Entre las funcionalidades de almacenamiento se ha implementado un nuevo registro que cuenta con los atributos: Nombre de Usuario, Correo, Contraseña, Edad y Sexo. Estos campos permitiran luego que podamos hacer diferentes filtraciones de los usuarios, además, existe otro atributo que se genera de forma automática llamado Ip que localiza la dirección IP del dispositivo y localizarla asi en una región especifica.

Código de Login:

```class LoginView(View):
    def get(get, request):
        if(request.user.is_authenticated):
            return HttpResponse('Debe ingresar como usuario anonimo',status=403)
        form = AuthenticationForm()
        params = {'form':form}
        return render(request,'login.html',params)

    def post(self, request):
        form = AuthenticationForm(request.POST)
        usuario = request.POST['username']
        pwd = request.POST['password']
        acceso = authenticate(username=usuario,password=pwd)
        if acceso is None:
            params = {'form':form, 'message':'Usuario o contraseña incorrectas.'}
            return render(request,'login.html',params)
        if not acceso.is_active:
            params = {'form':form, 'message':'Usuario no activo.'}
            return render(request,'login.html',params)
        login(request,acceso)
        return redirect('/authentication/login-success')
```

Para el registro hemos usado este método:

```class RegisterView(View):
    def get(get, request):
        if(request.user.is_authenticated):
            return HttpResponse('Debe ingresar como usuario anonimo',status=403)
        form = RegisterForm()
        params = {'form':form}
        return render(request,'register.html',params)

    def post(self, request):
        form = RegisterForm(request.POST)
        if not form.is_valid():
            params = {'form':form}
            return render(request,'register.html',params)
        username = form.cleaned_data['username']
        email = form.cleaned_data['email']
        pwd = form.cleaned_data['password']
        sex= form.cleaned_data['sexo']
        edad= form.cleaned_data['edad']
        
        ip, is_routable = get_client_ip(request)
        if ip is None:
            ip = "0.0.0.0"   
        try:
            response = DbIpCity.get(ip,api_key='free')
            region = response.country #response.city
        except:
            region = "Desconocida"
        try:
            user = User(username=username)
            user.email = email
            user.set_password(pwd)
            user.save()
            persona = Persona(usuario = user, sexo=sex, ip=ip, edad=edad, region=region)
            persona.save()
            login(request,user, backend='authentication.backends.EmailOrUsernameModelBackend')
        except IntegrityError:
            params = {'form':form, 'message':'Usuario ya existente.'}
            return render(request,'register.html',params)
        return redirect('/authentication/login-success')
```



Como método alternativo hemos implementado la posibilidad de iniciar sesión mediante distintas redes sociales, específicamente podremos acceder a la web de decide usando nuestra cuenta de GitHub, con nuestra cuenta de Linkedin o con la cuenta de Facebook.



Puedes iniciar sesión tanto con tu nombre de usuario como con el e-mail asociado a ese usuario además de la aplicación de varias restricciones como no repetir e-mail, forzar a contraseñas fuertes o no repetir nombres de usuario

```class RegisterForm(forms.Form):
    username = forms.CharField(label='Usuario',widget=forms.TextInput,required=True)
    email = forms.CharField(label='Email',widget=forms.EmailInput,required=True)
    password = forms.CharField(label='Contraseña',widget=forms.PasswordInput,required=True)
    sexo = forms.ChoiceField(choices=sexos, required=True, label="Seleccione su sexo")
    edad = forms.IntegerField(required=True)
    
    
    
    def clean(self):
       email = self.cleaned_data.get('email')
       if User.objects.filter(email=email).exists():
            raise ValidationError("Email exists")
       return self.cleaned_data
```


##### Descripción de Almacenamiento

Para el módulo de almacenamiento de votos cifrados hemos implementado un Panel de control general con información en tiempo real por sexo y por IP/región. Se ha realizado de esta manera :

```class PanelView(TemplateView):
    template_name='panel.html'
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        if(not self.request.user.is_superuser):
            # return HttpResponse('Debe iniciar sesion como admin',status=403)
            context['message']='Debe iniciar sesion como admin'
            return context
        vid = kwargs.get('voting_id', 0)
        cens = Census.objects.filter(voting_id=vid)
        lista = []
        for i in cens:
            lista.append(User.objects.get(id=i.voter_id))
        personas = []
        for i in lista:
              personas.append(Persona.objects.get(usuario=i))#funcionara cuando se cree una nueva
    

        n_hombres = 0
        n_mujeres = 0
        n_otros = 0

        for p in personas:
            if p.sexo == "hombre" or p.sexo == "Hombre":
                n_hombres+=1
            elif p.sexo == "mujer" or p.sexo == "Mujer":
                n_mujeres+=1
            else:
                n_otros+=1

        menores = 0
        jovenes = 0
        veteranos = 0
        ancianos = 0

        for p in personas:
            if p.edad < 18:
                menores+=1
            elif p.edad>18 and p.edad<=30:
                jovenes+=1
            elif p.edad>30 and p.edad<=70:
                veteranos+=1
            elif p.edad>70:
                ancianos+=1

        pais_europa = ["AD","AL","AT","AX","BA","BE","BG","BY","CH","CZ","DK","DE","EE","ES","FI","FO","FR","GB","GG","GI","GR","HR","HU","IE","IM","IS","IT","JE","LI","LT","LU","LV","MC","MD","ME","MK","MT","NL","NO","PL","PT","RO","RS","RU","SE","SI","SJ","SK","SM","TR","UA","VA"]
        pais_asia = ["AE","AF","AM","AZ","BD","BH","BN","BT","CC","CN","CX","CY","GE","HK","ID","IL","IN","IO","IQ","IR","JO","JP","KG","KH","KP","KR","KW","KZ","LA","LB","LK","MM","MN","MO","MV","MY","NP","OM","PH","PK","PS","PS","QA","SA","SG","SY","TH","TJ","TL","TM","TW","UZ","VN","YE"]
        pais_africa = ["AO","BF","BI","BJ","BW","CD","CF","CG","CI","CM","CV","DJ","DZ","EG","EH","ER","ET","GA","GH","GM","GN","GQ","GW","KE","KM","LR","LS","LY","MA","MG","ML","MR","MU","MW","MZ","NA","NE","NG","RE","RW","SC","SD","SH","SL","SN","SO","SS","ST","SZ","TD","TG","TN","TZ","UG","YT","ZA","ZM","ZW"]
        pais_latam = ["AR","BO","BR","CL","CO","EC","FK","GF","GY","PE","PY","SR","UY","VE"]
        pais_norteAmerica = ["AG","AI","AW","BB","BL","BM","BQ","BS","BZ","CA","CR","CW","DM","DO","GD","GL","GP","GT","HN","HT","JM","KN","KY","LC","MF","MQ","MS","MX","NI","PA","PM","PR","SV","SX","TC","TT","US","VC","VG","VI"]

        europeos = 0
        africanos = 0
        asiaticos = 0
        latinoamericanos = 0
        norteamericanos = 0

        for p in personas:
            if p.region in pais_europa:
                europeos+=1
            elif p.region in pais_asia:
                asiaticos+=1
            elif p.region in pais_africa:
                africanos+=1
            elif p.region in pais_latam:
                latinoamericanos+=1
            elif p.region in pais_norteAmerica:
                norteamericanos+=1
        

        context['id']=vid
        context['vot']=lista
        context['pers']= personas
        
        context['n_hombres']=n_hombres
        context['n_mujeres']=n_mujeres
        context['n_otros']=n_otros

        context['menores']=menores
        context['jovenes']=jovenes
        context['veteranos']=veteranos
        context['ancianos']=ancianos

        context['europeos']=europeos 
        context['africanos']=africanos 
        context['asiaticos']=asiaticos 
        context['latinoamericanos']=latinoamericanos 
        context['norteamericanos']=norteamericanos 

        return context
```
##### Descripción de Diseño

Además como complemento extra fuera de los módulos se ha realizado un rediseño de la página de inicio con botones que facilitan la navegación entre las distintas funcionalidades implementadas de varios módulos, además se ha implementado una barra de navegación para facilitar el inicio de sesión, registro, acceso a la API y acceso al panel de administración.




## Visión global del proceso de desarrollo

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

Para la gestión de este proyecto hemos hecho uso de la herramienta GitHub con la cual hemos creado un repositorio central del cual se han creado los repositorios remotos en los que trabajar de manera mas cómoda y simple.

Dentro del repositorio de nuestro subgrupo el desarrollo ha estado condicionado según las normas que estipulamos para las distintas etapas del proyecto, estas son:

#### Creación de incidencias

La primera fase de la organización del proyecto ha sido la creación de issues de GitHub mediante un tablero Kanban clásico que consta de 4 columnas.
La primera es donde creamos inicialmente las tareas llamada ToDo, una vez que estas tareas hayan comenzado a realizarse se pasarán a la columna In Progress, hecho el commit de esa tarea, en principio finalizada, pasara al estado in Review donde otro compañero del grupo deberá revisar el commit y validarlo tal y como explicaremos más adelante. Tras todo esto si la issue ha sido correctamente validada podremos cerrarla y moverla finalmente a la columna de Done donde cerraremos la issue y la daremos por finalizada.

Además las issues estarán correctamente etiquetadas que nos ayudara a tener una pauta mas visual de algunas de las características de las incidencias como ejemplos de etiquetas tenemos las de "type" que nos indican si la issue es interna o extern, "functionality","bug","documentation" o "test" que nos indican la naturaleza de la issue o "priority" que nos muestra la urgencia de resolver la issue.

#### Desarrollo

Tras haber creado una incidencia esta se asignara a un miembro del equipo o a varios de ellos para que estos la realicen, para realizar la issue lo primero que haremos será crear una nueva rama con un nombre adecuado según la nomenclatura acordada que se componga de la naturaleza de la issue, el módulo al que pertenece y el número de issue al que se asocia. Tras crear la rama comenzará el desarrollo, para las tareas más complicadas asociadas a varios miembros hemos usado técnicas de Pair Programming que nos han facilitado la realización de las tareas más complicadas.
Una vez terminado el desarrollo y se haya comprobado la inexistencia de errores se realizará un commit cuyo nombre y contenido se adecuara a la plantilla descrita en el documento de Gestión de Commits, una vez realizado el commit este debe ser revisado por otro miembro del equipo dando paso a la fase de testeo.

#### Testeo

En la fase de testeo un integrante del grupo probará el commit implementado y se asegurará de que no se encuentren fallos en la web o en caso de que sea un test que los test se ejecuten correctamente y la salida sea la esperada. Una vez testeado y comprobado el usuario a cargo de la revisión del commit podrá aceptarlo o rechazarlo, en ambos casos la issue se moverá de fase bien a In Progress si se rechaza el commit, o si por el contrario se acepta la revisión podremos cerrar la issue para colocarla en Done y darla por finalizada.

#### Integración

Como última fase del desarrollo realizamos integración, esta es la fase más complicada y la que más conflictos genera para realizarla hemos contactado mediante la herramienta de comunicación Discord y hemos resuelto los conflictos originados en una reunión con miembros de ambos subgrupos estas tareas de integración se trataran de igual forma que las issues corrientes y pasaran por los mismos procesos de desarrollo y testeo para poder darlas por finalizadas.
 


#### Entorno de desarrollo
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 


Todos los miembros del grupo han seguido las instrucciones dadas en las clases practicas para la configuración del entorno, todos los integrantes han trabajado en el sistema operativo de Linux, en un principio se intentó hacer uso de maquinas virtuales como VirtualBox pero escuchando las sugerencias de los profesores se descartó rápidamente esta idea, la instalación del sistema operativo se llevo a cabo de forma rapida y sencilla superando las expectativas del equipo de desarrollo.
La mayoria de los miembros han optado por una partición del disco duro en la que han instalado el nuevo sistema operativo, sin embargo, existen dos excepciones en las que en un caso se ha optado por instalar el sistema en un USB preparado para el arranque con un programa externo, como Rufus. La segunda excepción consiste en un miebro del equipo cuyo sistema esta instalado en un ordenador de sobremesa, al cual accede mediante TeamViewer una herramienta de control remoto para usarlo durante las practicas o en periodos en los que debía estar lejos del ordenador principal.

WSL, o Windows Subsystem for Linux, es un subsistema de Windows que aporta una interfaz que simula un Kernel de Linux, y permite correr aplicaciones propias de Ubuntu dentro del propio sistema Windows. Un miembro del equipo decidió utilizar esta vía hasta la aparición de la necesidad del uso de contenedores. Dado que no se trata de un kernel de Linux real, no se permiten realizar operaciones que involucren a su núcleo, como la construcción de controladores o cualquier otro movimiento que lo involucre y dependan de él, como es el caso de Docker

**Herramientas de desarrollo**

Para el desarrollo del código todos los miembros del equipo han usado Visual Studio Code siguiendo la recomendación de los profesores, en esta herramienta hemos podido instalar distintas extensiones para el desarrollo de las funcionalidades como compatibilidad con GitHub o distintos plugins de Python.
Tras esto hemos configurado el entorno virtual según las indicaciones dadas en las clases practicas además de la creación de base de datos mediante postgres.
Por último para realizar los test de navegación hemos hecho uso del framework de Selenium para simular los movimientos que harían usuarios reales en nuestra aplicación.

#### Ejercicio de propuesta de cambio

El ejercicio de propuesta de cambio que vamos a presentar es modificar el módulo autenticación para tener un login y un register personalizado y prescindir del login y register que venian por defecto en decide y que utiliza una API.
El equipo sierrezuela 1 deberá integrarse con este login para las funcionalidades de cabina y posteriormente que estos se integren a su vez con el grupo 2 para las funcionalidades de voting. La implementación de esta funcionalidad se realizaria de esta forma:

```class RegisterView(View):
    def get(get, request):
        if(request.user.is_authenticated):
            return HttpResponse('Debe ingresar como usuario anonimo',status=403)
        form = RegisterForm()
        params = {'form':form}
        return render(request,'register.html',params)

    def post(self, request):
        form = RegisterForm(request.POST)
        if not form.is_valid():
            params = {'form':form}
            return render(request,'register.html',params)
        username = form.cleaned_data['username']
        email = form.cleaned_data['email']
        pwd = form.cleaned_data['password']
        sex= form.cleaned_data['sexo']
        edad= form.cleaned_data['edad']
        
        ip, is_routable = get_client_ip(request)
        if ip is None:
            ip = "0.0.0.0"   
        try:
            response = DbIpCity.get(ip,api_key='free')
            region = response.country #response.city
        except:
            region = "Desconocida"
        try:
            user = User(username=username)
            user.email = email
            user.set_password(pwd)
            user.save()
            persona = Persona(usuario = user, sexo=sex, ip=ip, edad=edad, region=region)
            persona.save()
            login(request,user, backend='authentication.backends.EmailOrUsernameModelBackend')
        except IntegrityError:
            params = {'form':form, 'message':'Usuario ya existente.'}
            return render(request,'register.html',params)
        return redirect('/authentication/login-success')
```

```class LoginView(View):

    def get(get, request):
        print(request.user)
        if(request.user.is_authenticated):
            return HttpResponse('Debe ingresar como usuario anonimo',status=403)
        form = AuthenticationForm()
        params = {'form':form}
        return render(request,'login.html',params)

    def post(self, request):
        form = AuthenticationForm(request.POST)
        usuario = request.POST['username']
        pwd = request.POST['password']
        acceso = autenticacion(request,username=usuario,password=pwd)
        params = {'form':form, 'message':'Usuario o contraseña incorrectas.'}
        '''if acceso[1] is None:
            params = {'form':form, 'message':'Usuario o contraseña incorrectas.'}
            return render(request,'login.html',params)
        if not acceso[1].is_active:
            params = {'form':form, 'message':'Usuario no activo.'}
            return render(request,'login.html',params)
        login(request,acceso[1])'''
        if acceso[1] is not None:
            usuario = User.objects.all().filter(id=acceso[1])[0]
            if acceso[0]:
                login(request, usuario,backend='django.contrib.auth.backends.ModelBackend')
                print(request.user)
                return render(request,'successful_login.html')
        return render(request,'login.html',params)
```
```
from django.urls import include, path
from rest_framework.authtoken.views import obtain_auth_token
from django.contrib.auth import views as auth_views

from .views import GetUserViewAPI, LogoutViewAPI, RegisterViewAPI, RegisterView, LoginView, SuccessView


urlpatterns = [
    path('login/', obtain_auth_token),
    path('logout/', LogoutViewAPI.as_view()),
    path('getuser/', GetUserViewAPI.as_view()),
    path('register/', RegisterViewAPI.as_view()),
    path('register-alt/', RegisterView.as_view()),
    path('login-alt/', LoginView.as_view(),name="login"),
    path("logout-alt/", auth_views.LogoutView.as_view(), name="logout"),
    path('login-success/', SuccessView.as_view(),name="login-success"),
```
Como podemos observar, el login y register a secas se refieren a los de la api, en nuestro caso como cambio hemos metido los de login-alt, logout-alt y register-alt para que ahora esos sean nuestras formas de autenticarse (ahí vendrá la autenticación con email y redes sociales también)

De esta forma unificaríamos todas las funcionalidades con un solo inicio de sesión que ofreceria todos los parámetros que solicitan las funcionalidades de la página como el token requerido por el grupo 1 para realizar un tally o los datos de usuario necesarios para la filtración de usuarios.

#### Conclusiones y trabajo futuro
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