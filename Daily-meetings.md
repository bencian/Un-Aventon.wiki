Scrum 1:

10-5: Se comenzó con la planificación del sistema, cada uno de los integrantes votamos una "nivel de dificultad" para c/u de las HU. El único "inconveniente" que surgió fue que no siempre pudimos ponernos de acuerdo en el puntaje de dificultad para alguna historia. Lo que haremos de ahora en mas es comenzar con las HU correspondientes al primer sprint.


14-5: Se comenzó con el desarrollo de algunas HU, cada integrante decidió en cual iba a trabajar. El único "inconveniente" que tuvimos fue que no somos expertos en el uso de php y tenemos que aceitar algunas cuestiones del lenguaje. Realizamos la BD.


16-5: Continuamos familiarizándonos con PHP. Ya pudimos realizar algunas vistas de varias de la HU, como por ejemplo "registrar vehículo", "iniciar sesión", "registrarse" pero aun faltan la validaciones. Mañana tenemos otra reunión, esta vez presencial en la que mostraremos el progreso.

17-5: Mostramos el progreso ante la cliente y consultamos algunas cuestiones de desarrollo (sobre todo validaciones).

21-5: Se continuó el desarrollo de las validaciones de la manera en que lo consultamos y, de esta manera, se terminaron las primeras HU. No hubo problema con el acceso a la BD. De a poco le fuimos agarrando la mano a PHP, faltan algunas cosas de diseño como la parte de "paginar". Seguiremos trabajando para llevar algunas HU mas terminadas a la reunión presencial del 24-5.

24-5: Consultamos con el cliente las HU que teníamos realizadas y recibimos las criticas en cuanto a lo tenemos realizado hasta el momento. Se prestó especial atención al diseño de la BD y nos dimos cuenta de que un posible error puntual que podía traer problemas mas adelante, continuaremos el desarrollo y veremos si esto nos afectará

25-5: Continuamos el desarrollo de lo charlado con el cliente en la jornada de ayer. Nos encontramos con problemas a la hora de hacer un paginado, investigaremos lo necesario para aprender a dominar esta técnica y utilizarla en el sistema.

28-5: Faltan solo 5 HU para terminar con lo planeado para la 1era Demo, lo bueno es que son 4, lo malo es que 1 (publicar viaje) esta calificada con el nivel mas difícil de desarrollar y 2, con el segundo mas difícil, en los próximos días intentaremos realizarlas prestando mayor atención en el "publicar viaje". 

30-5: Logramos terminar el "publicar viaje" satisfactoriamente. Queda solo un dia para la 1era demo, faltan terminar 2 HU y aun tenemos problema con realizar un paginado decente. Tuvimos que cambiar la BD, por "error" descubierto el 25-5, ya que nos dimos cuenta de alguna cosa que estaba mal diseñada y perdimos tiempo en ello. Para finalizar, confiamos en llegar con lo estimado para la demo y de no ser así, faltaran ajustar algunos detalles.

## Scrum 2:


### Jueves - 07/06/18

1) ¿En qué se trabajo ayer?

Se comenzo a refactorizar el codigo para una mejor organizacion y optimizacion del trabajo en grupo.
Se charlo en cuanto a posibles soluciones con respecto a las historias de usuario rechazadas.

2) ¿En qué estamos trabajando hoy?

Se definio las historias de usuario a implementar en el scrum actual.
Se hablo de las historias rechazadas, con el objetivo de definir los elementos a corregir y de organizarnos en la finalizacion de las mismas
Se resolvio que ante la baja de vehiculos, que en caso de existir viajes con el vehiculo a eliminar, se informe al usuario si posee viajes registrados con ese vehiculo y de la opcion de borrarlos automaticamente, con la penalidad correspondiente por los copilotos aceptados.

Se esta refactorizando el codigo para una optimizacion del trabajo. Cuando se finalice el proceso se comenzaran a corregir las historias de usuario rechazadas.

3) ¿Qué problemas impiden nuestro progreso?

No se presentaron problemas hasta el momento.



### Domingo - 10/06/18

1) ¿En qué se trabajo ayer?

Se estuvo realizando refactoring del codigo.

2) ¿En qué estamos trabajando hoy?

Se continua trabajando en el refactoring del codigo, se espera finalizarlo en breve. Finalizado el refactoring se comenzara con la correccion de las historias de usuario rechazadas.

3) ¿Qué problemas impiden nuestro progreso?

El proceso de refactoring esta llevando mas tiempo del pensado inicialmente.



### Martes - 12/06/18

1) ¿En qué se trabajo ayer?

Se estuvo realizando refactoring del codigo.

2) ¿En qué estamos trabajando hoy?

Se finalizo el refactoring del codigo, y se comenzo a corregir lo indicado por el cliente en las historias referida a eliminar vehiculos y a implementar la historia de usuario de 'Ver publicacion'

3) ¿Qué problemas impiden nuestro progreso?

Durante el desarrollo de las nuevas funcionalidades se encontraron pequenos bugs generados durante la refactorizacion del codigo.



### Jueves - 14/06/18

1) ¿En qué se trabajo ayer?

Se solucionaron los bugs generados por la refactorizacion del codigo.

2) ¿En qué estamos trabajando hoy?

Se trato con la clienta ciertos puntos a definir sobre la historia de usuario de eliminar un vehiculo y publicar un viaje periodico.
Se modifico el eliminar vehiculo para que se descuente un punto por viaje con postulantes aceptados al eliminar un vehiculo, como se discutio con la clienta.

3) ¿Qué problemas impiden mi progreso?

Durante la charla se detecto un problema en la implementacion del ver publicacion.



### Domingo - 17/06/18

1) ¿En qué se trabajo ayer?

Se estuvo trabajando en solucionar el error encontrado en el ver publicacion.

2) ¿En qué estamos trabajando hoy?

Hoy se trabajo en el postularse a un viaje, mejorando la interfaz grafica tal como lo indico la clienta y en la finalizacion de la publicaion de un viaje periodico.
Se planteo modificar el modelo de datos para mejorar el diseno y la eficiencia del sistema.

3) ¿Qué problemas impiden mi progreso?

En caso de modificar el modelo de datos vamos a tener que modificar parte del codigo ya escrito. Si embargo la modificacion seria conveniente a largo plazo, ya que generara una mayor simpleza en el desarrollo de otros elementos.



### Martes - 19/06/18

1) ¿En qué se trabajo ayer?

Se implementaron las historias correspondientes a postularse a un viaje y a eliminar un vehiculo.

2) ¿En qué estamos trabajando hoy?

Se comenzo el desarrollo de la hisoria de usuario de dar de baja una postulacion, y se avanzo con el publicar viaje.
Luego de la charla realizada con la clienta, en base a los modificaciones pactadas en la historia de publicar viaje referidas a los viajes periodicos, se decidio modificar el diseño del modelo de datos, para mejorar la eficiencia y simplicidad del mismo.

3) ¿Qué problemas impiden mi progreso?

El desarrollo delpublicar viaje resulto complejo y llevo mas tiempo del esperado inicialmente.



### Jueves - 21/06/18

1) ¿En qué se trabajo ayer?

Se implemento la historia correspodiente a ver la lista de postulados a un viaje.

2) ¿En qué estamos trabajando hoy?

Se estuvo trabajando en el ver publicacion, y en el eliminar y el aceptar postulados, se espera que en breve esten finalizados. 
Se finalizo la publicacion de viajes.
Se comenzo a desarrollar el listado de viajes publicados pendientes.

3) ¿Qué problemas impiden mi progreso?

No se presentaron problemas.



### Lunes - 25/06/18

1) ¿En qué se trabajo ayer?

Se finalizo el desarrollo  de la historia de usuario correspondiente a la modificacion de viajes y al borrado de vehiculo.
Se trabajo en la vista con la que se presentaran los comentarios, y se arreglaron otras cuestiones de diseno de la interfaz charlados con la clienta.

2) ¿En qué estamos trabajando hoy?

Se termino de desarrollar la interfaz correspodiente al ver publicacion, y las funcionalidades para postularse a un viaje, dar de baja una postulacion y ver la lista de los postulados a un viaje.
Se modifica la interfaz correspondiente a los viajes buscados, para que el usuario pueda acceder a la publicacion para ver los detalles, en vez de postularse directamente.

3) ¿Qué problemas impiden mi progreso?

No se presentaron problemas.



### Martes - 26/06/18

1) ¿En qué se trabajo ayer?

Se trabajo en el desarrollo de la vista de una publicacion y en algunas historias relacionadas a las postulaciones a los viajes.

2) ¿En qué estamos trabajando hoy?

Se estuvo trabajando en la implementacion de la historia correspondiente a eliminar una publicacion propia, y a rechazar una postulacion, tanto aceptada como sin aceptar.
Ademas se realizaron pequeños cambios en la interfaz y se realizo testeo de las funcionalidades implementadas el dia de ayer.

3) ¿Qué problemas impiden mi progreso?

Durante el desarrollo del eliminar publicacion surgieron detalles mas complejos de los esperado durante la estimacion.

## Scrum 3:

### Jueves - 05/07/18

1) ¿En qué se trabajo ayer?

Se hablo de corregir historias de usuario rechazadas, y tambien se discutio sobre cambios necesarios a la base de datos, para facilitar el trabajo necesario para el tercer sprint. Se hicieron modificaciones en las validaciones de publicar viaje, para asegurar que se pueda publicar el viaje solo en los casos en donde se debe.

2) ¿En qué se trabajo hoy?

Se realizo la planificacion del tercer y ultimo sprint. 
En dicha planificacion fueron decididas y puntuadas las historias de usuario a mostrar en la demo del jueves 02/08/18.
Fueron acomodados algunos detalles de la interfaz de viajes, para que sea mas entendible.

3) ¿Qué problemas impiden mi progreso?

Se debe realizar un cambio en la base de datos para poder seguir adelante, lo cual sera trabajado en los proximos dias.

### Domingo - 08/07/18

1) ¿En qué se trabajo ayer?

Se modifico la base de datos de acuerdo a lo discutido anteriormente, se decidio eliminar la tabla viaje_periodico y la tabla dia_horario, unir las tablas viaje y viaje_ocasional en una sola llamada viaje, y se cambiaron nombres de campos para que su nombramiento sea mas legible. 

2) ¿En qué se trabajo hoy?

Se comenzo a acomodar el codigo para adaptarse al cambio de la base de datos, y se comenzaron las historias de usuario de buscar viaje, listar viajes futuros como copiloto y listar viajes hechos como piloto y copiloto. Se hicieron algunas pruebas sobre las validaciones de publicar viaje, sin encontrar errores. Se hizo grandes avances con preguntar y responder sobre un viaje.

3) ¿Qué problemas impiden mi progreso?

Faltan mas pruebas sobre la validacion de viajes periodicos, que tendran que ser realizadas para poder terminar dicha historia de usuario. 

### Miercoles - 11/07/18

1) ¿En qué se trabajo ayer?

Se realizo con exito el cambio en la base de datos, fueron terminadas las pruebas de validaciones de publicar viaje periodico, dando resultados positivos. 

2) ¿En qué se trabajo hoy?

Fueron finalizadas los listados de viajes hechos como piloto y copiloto, asi como tambien los listados de viajes como piloto pendientes y solicitudes como copiloto a futuro.

3) ¿Qué problemas impiden mi progreso?

No hubo problemas que impiedieron el progreso.

### Viernes - 13/07/18 

1) ¿En qué se trabajo ayer?

Fueron iniciadas las historias relativas a las calificaciones de usuarios, y se hicieron correcciones sobre detalles visuales del perfil.

2) ¿En qué se trabajo hoy?

Se completaron correcciones de modificar viajes, y el boton para volver desde una busqueda de un viaje. Fueron avanzadas las historias de eliminar viajes y se discutio sobre la idea de modificar la bd, para solucionar problemas con el borrado logico de viajes con usuarios aceptados.  

3) ¿Qué problemas impiden mi progreso?

El borrado logico de viajes esta causando mas problemas de lo pensado debido a los cambios necesarios en la bd. Ademas se debe solucionar los campos a borrar para asegurar que no se creen inconsistencias. 
 
### Miercoles - 18/07/18 

1) ¿En qué se trabajo ayer?

Se realizaron los cambios en la bd para solucionar los problemas mencionados, y ademas se agrego una tabla para manejar los pagos de viajes.

2) ¿En qué se trabajo hoy?

Se comenzo a trabajar sobre el pagado de viajes, y fueron avanzadas las calificaciones de usuarios.

3) ¿Qué problemas impiden mi progreso?

Estamos de vacaciones, por lo que el progreso se ralentizo un poco.

### Miercoles - 25/07/18 

1) ¿En qué se trabajo ayer?

Se termino las historias de calificar usuarios. Fueron modificados los botones del perfil de ver viajes hechos y futuros, para acomodar mejor la sobrecarga de informacion del perfil. Fue puesta la funcionalidad de ver la calificacion en los lugares en donde se habia puesto un numero por defecto, como por ejemplo en ver viaje.

2) ¿En qué se trabajo hoy?

Se discutio la posible solucion a los reportes del sistema, sobre todo los errores que puede encontrarse un usuario al publicar un viaje. Se empezo la historia de ver un perfil ajeno, y se agregaron validaciones de la modificacion de un viaje.

3) ¿Qué problemas impiden mi progreso?

No hubieron problemas que impidieron el progreso.

### Domingo - 29/07/18 

1) ¿En qué se trabajo ayer?

Se termino la funcionalidad de ver el perfil ajeno, y fue avanzado el manejo de mensajes de sistema.

2) ¿En qué se trabajo hoy?

Se agregaron validaciones del buscador de viajes, y se avanzo en la vista detallada de las calificaciones.

3) ¿Qué problemas impiden mi progreso?

Hubieron problemas con mostrar la informacion relevante para las calificaciones, y con conflictos de sobreescritura de mensajes del sistema.

### Miercoles - 01/08/18 

1) ¿En qué se trabajo ayer?

Se solucionaron los problemas de la informacion mostrada en las calificaciones, y se acomodaron mas detalles visuales del perfil.

2) ¿En qué se trabajo hoy?

Luego de una reunion con el cliente, se hicieron las modificaciones habladas en dicha reunion, y se termino de mejorar e implementar la visualizacion completa de mensajes del sistema. Fue acomodada la funcionalidad de rechazar postulacion aceptada y de cancelar postulacion aceptada para que descuente bien la calificacion, acorde a la descripcion de la historia de usuario.

3) ¿Qué problemas impiden mi progreso?

No hubieron problemas.


