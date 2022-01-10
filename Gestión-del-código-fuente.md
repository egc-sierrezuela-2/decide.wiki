# Gestión del código fuente
A continuación, se explica como nuestro grupo gestionará el código fuente del proyecto:

- Se llevará a cabo haciendo uso de git, a través de la herramienta Github. 

- El repositorio donde se mantendrá el proyecto actualizado es “egc-sierrezuela-2/decide”. 

# Adición de funcionalidades 

El proceso de adición de funcionalidades será el siguiente:

- Se creará una rama develop a partir de master, la cual servirá como punto intermedio entre las ramas que tengan nuevas funcionalidades y master, de cara a poder volver a una versión anterior del proyecto en caso de que alguna actualización provoque errores o problemas.

- Las nuevas funcionalidades se implementarán siempre sobre la rama más avanzada del proyecto, la cual se intentará que siempre sea develop. En un principio, la rama master es sólo para unir todas las funcionalidades al mismo tiempo una vez estén implementadas. Siempre se intentará mergear los cambios más recientes y que funcionen correctamente a develop, y a partir de ahí crear las nuevas ramas para nuevas funcionalidades.

# Nombramiento de ramas

El proceso de nombramiento de las ramas es el siguiente:

- En primer lugar, se escribirá “feature” al principio del nombre, si se está añadiendo una funcionalidad. En caso de que se estén añadiendo tests en lugar de funcionalidades, la palabra será “test”. Luego se escribirá un carácter de barra “/” para separar la siguiente parte del nombre. A continuación, se escribirá el nombre del módulo sobre el que se está trabajando en esa rama y el número que le haya escrito nuestro equipo a esa issue. Por ejemplo, feature/auth-03 o test/auth-04

- Cuando se termine el progreso de una rama, esta se mergeará a develop para mantener a develop lo más actualizado y, en caso de querer crear nuevas ramas de nuevas funcionalidades, que se creen a partir de develop. En caso de que esto no se pueda puesto que se prefiere no mergear a develop aún, pero sí necesitasemos esos nuevos cambios para crear una nueva funcionalidad, se creará la nueva rama a partir de la rama feature.

- Una vez esté todo en develop y todos los errores y conflictos  hayan sido resueltos, deberá probarse que funciona todo correctamente tanto en local como en heroku, y el equipo hará un mergeo a master etiquetando una versión. Posteriormente se unirá la rama master de egc-sierrezuela-2/decide con la rama develop de egc-sierrezuela/decide, que es el repositorio del que ramifican los tres otros, que corresponden a los de los equipos que se están coordinando para este proyecto.