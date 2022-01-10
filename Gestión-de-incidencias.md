# Creación de issues:
Para el repositorio de egc-sierrezuela-2/decide, el proceso de creación será el siguiente:
* El equipo de trabajo se reunirá de forma telemática para acordar qué incidencias se crearán.
* El título de cada incidencia tendrá el siguiente esquema:
    * [nombre del módulo]-[número issue]: [título de la issue] siendo número de issue el número de incidencias del módulo, pudiendo ser igual entre módulos distintos.
Además, cada issue tendrá una descripción explicándola más en profundidad. 
# Tablero Kanban:
* Las incidencias serán creadas inicialmente dentro de la columna “To do” (es un tablero Kanban clásico con To Do, In Progress, In Review, Done). Se pasarán a “In Progress” cuando empiecen a realizarse, y cuando estén terminadas, se pasarán a “In Review” para que otra persona que no sea el que ha realizado la issue la revise. Una vez revisada, se pasará a “Done” y se cerrará la issue. 
* Cada issue, irá asignada a 1 o más personas (dependiendo de quién/quienes se encarguen) y tendrá unas etiquetas específicas. 
# Etiquetas:
* "type”: Puede tomar los valores “internal” o “external”. Si es internal, la tarea proviene del equipo de trabajo que está desarrollando el proyecto en este repositorio. Si es external, la tarea surge de la necesidad de otro grupo de trabajo de que este equipo desarrolle código que complete una funcionalidad que ha sido desarrollada parcialmente en un repositorio externo.
* “functionality”: Indica si la tarea trata de añadir una funcionalidad al proyecto. Al terminar la tarea, la web contará con contenido nuevo funcional.

* ”bug”: Indica que la tarea es de arreglo de errores. Al terminar la tarea, el sistema no tendrá los bugs que causaron la creación de la misma.

* ”documentation”: Indica que la tarea es redactar documentación. Al terminar la tarea, habrá al menos un nuevo documento creado que recoja la metodología a seguir o el progreso del proyecto.

* “location”: Puede tomar los valores “backend” o “frontend”. 

* ”priority”:  Indica el nivel de urgencia que hay para completar la tarea (urgent, medium o low). Una mayor urgencia indica que debe ser completada lo antes posible.

* “test”: Indica que la tarea es de implementar tests.
# Otros detalles:
* En caso de que una tarea sea abandonada por uno de los miembros, este deberá notificarlo al grupo. Si ningún otro miembro decide abordar esa tarea, ésta se eliminará de la columna en la que se encuentre. En caso de que otro miembro decida terminar la tarea, se cambiará la asignación en la Incidencia a ese nuevo miembro.
* Al crear una pull request, no se mergeará inmediatamente. Se revisará por mínimo una persona más que no es la que ha abierto la pull request. La pull request llevará un título y una descripción a libre escritura (siempre y cuando detalle correctamente lo que contiene esa pull request).