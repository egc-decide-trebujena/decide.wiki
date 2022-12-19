# decide-part-trebujena-1
* Grupo 1
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo
| Miembro | Implicación |
|---------|:-----------:|
|Cambrón Tocados, Vicente|10|
|Cavero López, Francisco Javier|10|
|García Marín, José Luis|10|
|García Fernandez, Alejandro|10|
|Domínguez Garoz, Irene Xiang|10|

## Enlaces de interés
* [Repositorio de código](https://github.com/egc-decide-trebujena/decide)

# Documento de Proyecto
## Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| -- | :--: | :--: | :--: | :--: | :--: | -- |
| [Cambron Tocados, Vicente](https://github.com/vicato2000) | 60h 01min | 30 | 511 | 8 | 19 |<ul><li>API Rest para usuarios</li><li>Traducción</li></u>|
| [Cavero López, Francisco Javier](https://github.com/javiercavlop) | 83h 19min | 58 | 1838 | 23 | 18 | <ul><li>OAuth</li><li>Social Accounts</li><li>Loaddata</li><li>Traducción</li></u> |
| [García Marín, José Luis](https://github.com/josgarmar31) | 68h 59min | 39 | 1123 | 14 | 15 | <ul><li>Inicio de sesión</li><li>Registro de usuarios</li><li>Edición de perfil</li><li>Eliminación de usuario</li><li>Traducción</li></u>|
| [García Fernández, Alejandro](https://github.com/Alex-GF) | 72h 47min | 50 | 2724 | 40 | 15 | <ul><li>Interfaz traducible</li><li>Traducción</li></u> |
| [Domínguez Garoz, Irene Xiang](https://github.com/irenedguez) | 61h 03min | 23 | 1160 | 30 | 8 | <ul><li>Social Accounts</li><li>Traducción</li></u> |
| **TOTAL** | 346h 9min | 200 | 7356 | 115 | 75 | |

## Integración con otros equipos
Nos hemos integrado con dos equipos:
* decide-part-trebujena-2: se han encargado de los módulos de diseño y censo. Se ha integrado con nosotros de forma que las vistas que realizábamos para autenticación, ellos las rediseñaban y nosotros las traducíamos. También se han encargado de realizar el workflow para la integración de GitHub Actions en nuestro repositorio. La mayoría de las incidencias generales las tenemos con este equipo.
* decide-part-trebujena-3: se han encargado de los módulos de postprocesado y visualización. Se han integrado con nosotros de forma que las vistas que realizaban y que el grupo 2 rediseñaba. También hay que destacar que la mayoría de las incidencias específicas relacionadas con autenticación nos la ha abierto este grupo puesto que autenticación es un módulo muy necesitado para las votaciones.

     
## Resumen ejecutivo
<p>
Nuestro trabajo en el proyecto ha sido la implementación de nuevas funcionalidades para dos módulos principalmente: autenticación y traducción. El módulo de autenticación consiste en ofrecer operaciones CRUD a los usuarios implementando las siguientes funcionalidades:
</p>
<ul>
<li>
Formulario de registro: hemos creado un formulario de registro para la aplicación decide, creando inicialmente una vista html básica que después fue rediseñada por el grupo 2. Además de la vista inicial, se implementó la funcionalidad en el fichero views.py de autenticación dentro de decide realizando las validaciones necesarias (campos vacíos, nombre de usuarios, coincidencia de la repetición de la contraseña) y devolviendo , en el caso de que no pasara las validaciones, los errores necesarios. Además, si el usuario se registra correctamente, se queda logueado en la aplicación y se crea un token, necesario para realizar operaciones como el tally (recuento de los votos).
</li>
<li> 
Formulario de inicio de sesión: hemos creado un formulario para el inicio de sesión. Igual que la funcionalidad anterior, se realizó una vista html inicial simple, que posteriormente fué rediseñada por el grupo 2, y se implementó la funcionalidad en el fichero views.py de autenticación dentro de decide.
</li>
<li>
Formulario de edición de usuario: hemos creado un formulario para la edición de usuarios. Se realizó una vista inicial html básica que posteriormente fue rediseñada. Se implementó la funcionalidad en el fichero views.py de autenticación dentro de decide, realizando unas validaciones similares a las de la funcionalidad de registro y devolviendo los errores de las validaciones si fuera necesario.
</li>
<li>
Registro y login mediante redes sociales: desde la vista de inicio de sesión, se implementó la funcionalidad de inicio de sesión y registro mediante distintas redes sociales: Google, GitHub, Discord, Linkedin y Facebook. Se instaló la librería de python OAuth. Cada red social requiere de una configuración previa en la base de datos. Para esto se creó un fichero initial_data.json donde se encuentra los datos necesarios para poblar inicialmente las tablas de las bases de datos necesarias para la funcionalidad. 
</li>
<li>
<p>
Api para usuarios: se implementó una una API rest con operaciones post, put y delete sobre los usuarios. 
</p>
<p>
Para el registro de usuarios se puede acceder mediante la url ‘/authentication/api/register/ y realizando un post. Proporcionamos un registro similar al que se implementa en la vista del formulario, validando que todos los campos no sean nulos o vacíos, y en el caso de que la validación no fuera correcta se devolvería el mensaje de  error correspondiente además de un error HTTP 400 de BAD REQUEST. El resultado positivo de ejecutar el post de registro devolvería en la respuesta del mensaje el objeto user y un token asignado a ese usuario. 
</p>
<p>
Para iniciar sesión en la aplicación, se accede mediante la url ‘/authentication/api/login’ y realizando un post. Se valida que la contraseña sea correcta con respecto al usuario proporcionado, y en el caso de que la operación sea correcta se devuelve el token asignado al usuario y la fecha en la que caduca ese token.
</p>
<p>
Para editar los datos de un usuario, se accede mediante la url ‘/authentication/api/edit-user’ y realizando un put. En este caso, desde la api sólo se puede modificar el nombre y apellido del usuario. Cuando realizas el put al endpoint, previamente debes de haber obtenido el token si no dispones de él ya. El token debe de ir en el cuerpo del JSON de la solicitud como: ‘token’: [token], junto a los campos del usuario que se desea modificar y el nombre de usuario. Se buscaría el usuario por el nombre de usuario proporcionado en el cuerpo de la solicitud, si no fuera encontrado se devolvería un error 404 NOT FOUND, y se validará el token proporcionado por el real del usuario. Además también serán validados los nuevos datos del usuario. Si la respuesta es positiva, se devuelve el objeto usuario modificado y el token.
</p>
<p>
Por último, para el borrado de usuario, se accede mediante la url ‘/authentication/api/delete-user/<str: username>’ realizando un delete. En este caso el nombre de usuario iría por la url y además en el cuerpo de del mensaje debería de ir el token que será validado tras comprobar que el usuario existe.
</p>
</li>
</ul>
<p>
Con respecto al módulo de traducción hemos ido traduciendo todas las vistas disponibles en distintos idiomas: español, inglés, francés, alemán … 
</p>
<p>
Además de trabajar en esos dos módulos, nos hemos encargado de realizar el docker y el vagrant partiendo de ambos despliegue base de decide y aplicando configuraciones personalizadas como el loaddata para poder iniciar sesión a través de redes sociales o un comando personalizado para crear un administrador.
<p>


## Descripción del sistema

En esta sección detallaremos el sistema que se ha desarrollado desde un punto
de vista funcional y arquitectónico.
En primer lugar, hay que mencionar que el proyecto mantiene la estructura
original del proyecto original de decide. A lo largo del desarrollo del
proyecto se han ido añadiendo incrementos funcionales a los distintos módulos
por lo que el proyecto este compuesto. A continuación, detallaremos cuales han
sido los incrementos funciones que se han desarrollado y a cuáles han sido sus
dependencias y cuáles han sido sus dependencias con los otros módulos. Desatar
que en estos documentos solo hablaremos de las funcionalidades que han sido
desarrollado por qué equipo decide-part-trebujena-1.

Comenzaremos por el módulo de autenticación. En este módulo han trabajado casi
todos los componentes del equipo y se han desarrollado distintos incrementos
funcionales.

La primera funcionalidad que se añadió al proyecto consistió en un formulario
de login para los usuarios iniciaran sesión desde el principio de la
aplicación. Con el objetivo de mejorar la experiencia de usuario, se decidió
implementar esta funcionalidad de manera que el usuario pudiera elegir si
ingresar con credencial de autenticación su nombre de usuario o su correo,
además de su contraseña. Para implementarlo, se cambió la configuración de
autenticación que traía por defecto el sistema y se creó una nueva en la que en
primer lugar se intentaba autentificar al usuario mediante su correo
electrónico y si este con coincidía con las credenciales almacenadas en la base
de datos, el usuario iniciaría sesión. En el caso contrario, se intenta
autenticar por su nombre de usuario y si las credenciales coinciden con las
almacenadas en la base de datos, el usuario iniciara sesión en el sistema. En
el caso, contrario el usuario no existe en la base de datos y por tanto no se
puede loguear o alguna de las credenciales que ha introducido no son válidas,
en cuyo caso se le informará al usuario a través de un error en la interfaz.

Seguidamente, se implementó la funcionalidad de registro de usuarios para poder
dar de alta a nuevos usuarios. En ella, el usuario ingresa los datos con los
que se quiere dar de alta y estos se almacenan, si cumplen con las
restricciones de registro, en la base de datos del sistema. En el caso de no
cumplirse los requisitos de registro se indica al usuario que campos del
formulario de registro son los que se tienen que modificar para cumplir con
estos requisitos.

Ambas funcionalidades, eran requeridas por los otros subsistemas, entre ello,
post-procesado, censo o visualización ya que para el desarrollo de estos
módulos es necesario el inicio de sesión de los usuarios. Además, los
encargados del módulo de diseño que rediseñara las vistas, estableciendo de
esta forma otra dependencia con este módulo.

También hay que mencionar que, para ambas funcionalidades, tanto al momento de
iniciar sesión como de registrarse y ingresar en el sistema creamos un token y
lo almacenamos en la base de datos. Este token es requerido por algunas de las
funcionalidades que se han desarrollado en el módulo de post-procesado y de
visualización, lo que establece una dependencia entre estas funcionalidades ya
las desarrolladas en estos módulos mencionados.

Por otro lado, hemos implementado una funcionalidad que nos permite poder
iniciar sesión/registrarnos mediante la utilización de redes sociales o cuentas
externas. Para implementar esta funcionalidad en primer lugar hemos cambiado la
configuración de Django del sistema para que permitiese la autenticación de los
usuarios mediante Oauth. Posteriormente, para cada social account instalábamos
el paquete Oauth y añadimos las modificaciones necesarias en el archivo
initial_data.json para configurar la base de datos para que almacene los datos
del usuario de la social account tal y como se hace en sistema. Esta
configuración incluye el nombre del proveedor, el nombre de la cuenta, … en
general la estructura que nos permite loguearnos a través de estas social
accounts. Además, hemos tenido que realizar una configuración externa para que
el funcionamiento sea correcto.

Además, otra de las funcionalidades que se han desarrollado ha consistido en la
implementación de una funcionalidad de edición de usuario y otra de eliminación
de usuario. En esta funcionalidad, hemos creado un formulario en el que
cargamos los datos del usuario que esta logueado y en caso contrario nos
muestra un botón que nos redireccionaría a la vista de login. El formulario nos
permite editar los datos del usuario si cumplen los requisitos de edición de
usuario. Entre algunas de los requisitos que se validan, hay que destacar que
no se le permite al usuario cambiar su correo o usuario por alguno que ya
exista en el sistema o que si el usuario ha sido logueado/registrado mediante
alguna social account, no es posible que modifique su email.

Otra de las funcionalidades que se han desarrollado, consiste en desarrollo de
un API de usuarios. Dicha Api consta de cuatros endpoints distintos, uno para
cada una de las operaciones que podemos realizar con los usuarios. Estas
operaciones consisten en crear usuarios, editar los datos de un usuario
existente, eliminar a los usuarios existentes en el sistema y poder iniciar
sesión con los usuarios en el sistema.
Con respecto la endponit de registro, hay que mencionar que se validan que se
cumplen con las restricciones de registro, es decir, para cada uno de los
campos de que se pasan en la petición se validad que son correcto. Cuando
realizamos una llamada a este endpoint, en el caso de respuesta Http
correspondiente a la petición. En el caso de que la respuesta a la petición
fuera exitosa, además del código de respuesta positivio, se devuelve el usuario
que ha sudo registrado en el sistema y un token proprio de ese usuario que será
utilizado en posteriores funcionalidades.
Para una petición con el endpoint de login, se le pasan las credenciales de un
usuario, es decir, el nombre de usuario y la contraseña y se realiza la
petición. En caso de que el usuario no exista en la base de datos del sistema,
nos devolverá un código de error. Por el contrario, en caso de que la respuesta
a la petición sea positiva se devuelve el token de ese usuario y la fecha de
caducidad de este token.
Para realizar una petición con el endpoint de edición de usuarios, en primer
lugar, necesitamos que el token, que esta almacenado en la base de datos y que
corresponde al del usuario que se desea elimina, debe de ir en la petición.
Además, para esta edición los permitimos poder editar los campos de nombre de
usuario y de apellidos. Para estos campos se comprueban las validaciones
oportunas para que no existan conflictos de con los datos existentes en la base
de datos. En el caso de una respuesta positiva nos devuelve el usuario
modificado más el código de respuesta correcto y en caso de respuesta negativa
nos devuelve el código de error correspondiente.
Por último, con respecto al endpoint de borrado de usuarios, este requiere que
en la petición le aportemos el token que corresponde con el usuario que se
quiere eliminar del sistema, además del identificador del usuario en la propia
uri de la petición. La respuesta de la petición corresponderá con el código de
respuesta correspondiente a la petición.

El otro modulo sobre el que nuestro equipo del proyecto ha estado trabajando ha
sido el modulo de traducción. La idea consiste en que exista la opción de
cambiar el idioma de la interfaz de la aplicación. Para llevar a cabo
latraducción de todas las vistas que componen la aplicación, en primer lugar,
debemos de asegurarnos de que cargamos la librería i18n en todas las vistas.
Esta librería nos permitirá traducir las vistas de la aplicación. Una vez hecho
esto, el siguiente paso sería seleccionar todo el texto estático que cargamos
en las vitas hmtl y cambiarlo por la expresión {% trans “Texto estático” %},
donde “Texto estático” se corresponde con el texto que se traducirá en las
vistas seleccionando el idioma requerido. Una vez, establecido este formato en
todo el texto que se pretende traducir, el siguiente paso consiste ejecutar el
comando ./manage.py makemessages -l Idioma [es, en, de, fr]. Los idiomas para
los que ofrecemos la traducción de la interfaz son español, inglés, alemán y
francés, por lo que tendríamos que ejecutar este comando 4 veces, una por cada
idioma. Cada vez que ejecutemos este comando este no creará o actualizará el
directorio locale da cada uno de los módulos de la aplicación. Dentro de este
directorio encontraremos 4 subdirectorios en los cque cad uno corresponde con
uno de los idiomas que hemos establecido. Estas carpertas contienen un archivo
.po. En cada uno de estos archivos es donde definiremos la traducción de los
textos que hemos marcado en las vistas. Por último, ejecutamos el comando
./manage.py compilemessages para confirmar las traducciones.
El módulo de traducción ha tenido dependencia directa con los módulos de
autenticación, censo, diseño, post-procesado y visualización ya que en todos
ello se han desarrollado vistas que han pasado por el equipo del módulo de
traducción para realizar esta funcionalidad.

En resumen, se han desarrollado las siguientes funcionalidades:

* Inicio de sesión de usuarios
* Registro de usuarios
* Edición de usuario
* Eliminación de usuarios
* Inicio de sesión mediante redes sociales: Google, GitHub, Discord, Linkedin y Facebook
* Creación de una API de usuarios que nos permite registro, inicio de sesión, edición y borrado de usuarios
* Traducción de todas las páginas del sistema al Español, Inglés, Alemán y Francés



## Visión global del proceso de desarrollo

Nosotros seguimos la metodología de desarrollo común que hemos definido al inicio del proyecto.
Por tanto durante el proceso de desarrollo nosotros usamos los siguientes apartados para
completar exitosamente ese proceso. Hemos usado las herramientas que nos proporciona GitHub 
para gestionar todo este proceso adecuadamente.

### Gestión de equipos

Con respecto a la organización del equipo, hemos seguido un estrategía de
 equipo democrático, ya que todos hemos tenido derecho a cambiar el código y libertad 
de añadir los incrementos funcionales que hemos considerado oportunos. 
 
Estamos formados por 3 equipos distintos. Cada uno cuenta con un coordinador, facilitando 
la comunicación entre los equipos. Los coordinadores han sido:
* Francisco Javier Cavero López (decide-part-trebujena-1)
* Antonio Campos Gil (decide-part-trebujena-2)
* Javier Terroba Orozco (decide-part-trebujena-3)
 
Con respecto al medio de comunicación utilizamos dos: Whatsapp y Discord. En Whatsapp compartimos 
un grupo con todos los integrantes de decide-trebujena, para plantear dudas o problemas. También 
tenemos un grupo exclusivo para los miembros de nuestro equipo (comunicación interna del equipo). 
En Discord, de forma general, compartimos canales de chat y de voz entre todos los grupos. Además, 
contamos con canales de voz y de chat para cada equipo.
 
En Github, contamos con una organización para todo el equipo y un repositorio común. Dentro de la 
organización, estamos divididos por equipos (Teams de Github). También compartimos una wiki común 
para la gestión de dependencias y la metodología, con su secciones por equipos donde se encuentran 
los registros de incidencias, diarios de equipo y documentos de proyecto.


### Definición de hecho

Vamos a contemplar la siguiente definición de hecho: una tarea estará
finalizada cuando se haya comprobado que funciona correctamente y se haya
revisado por al menos una persona distinta de la persona que haya realizado la
tarea. Si es necesario y lo indica el revisor, deberá refactorizarse antes de
poder marcar la tarea como completada. Además, en caso de aparecer algún
conflicto, deberá solucionarlo, volviéndose a revisar que todo lo anterior
funciona correctamente. No se debe subir a la rama sin haber comprobado que el
proyecto se compila y despliega correctamente.

### Estándares de código

Seguiremos el siguiente estándar a la hora de programar:

* Se empleará el estilo snake_case (hello_world) para nombrar variables,
  atributos y métodos.
* Se empleará el estilo PascalCase (HelloWorld) para nombrar entidades y
  clases.
* Para nombrar constantes, haremos uso del estilo SCREAMING_SNAKE_CASE (
  HELLO_WORLD).
* Usaremos Git como sistema de control de versiones (VCS).
* Se programará en inglés, aunque el texto de los comentarios puede estar en
  español.

### Política de mensajes de commit

Vamos a seguir la siguiente política de mensajes de commits, cumpliendo con las
siguientes 9 reglas:

1. Separar el título del cuerpo con una línea en blanco. 
2. Limitar el título a 70 caracteres.
3. Escribir el título en mayúsculas (&lt;subject&gt;) añadiendo siempre 
una de las palabras reservadas según la metodología Karma al comienzo 
del mismo (&lt;type&gt;). (Las mayúsculas son opcionales).
4. No poner punto al final del título.
5. Usar el modo imperativo en el título.
6. Resumir el cuerpo (&lt;body&gt;) en 80 caracteres.
7. Usar el cuerpo para explicar qué y por qué en vez del cómo.
8. El mensaje deberá ir escrito en inglés.
9. Se podrá añadir un pie opcional (&lt;footer&gt;).


El commit resultante debería cumplir la siguiente plantilla:

```
<type>: <subject>

<body>

<footer>
```

El conjunto de palabras reservadas de la metodología Karma que usaremos, según
el objetivo principal del commit, está formado por:

<ul>
<li>FEAT: se utiliza para anunciar una nueva funcionalidad.</li>
<li>FIX: utilizado para solucionar bugs y errores.</li>
<li>DOCS: para indicar que se han realizado cambios en la documentación.</li>
<li>REFACTOR: usado en los commits de refactorización.</li>
<li>TEST: cuando el objetivo del commit es añadir tests, se utilizará esta.</li>
</ul>

Para fusionar los pull requests puede utilizarse el mensaje que aparece por
defecto (aunque no cumpla con las reglas definidas arriba) puesto que éste ya
contiene toda la información necesaria.

Se recomienda encarecidamente a todos los miembros del grupo que los commits no
mezclen cambios de distintos items del backlog y que, en la medida de lo
posible, contengan un sentido a nivel de caso de uso (o de item del backlog)
para poder apreciar un avance significativo.

### Estrategia de ramas

La estrategia de ramas que vamos a utilizar para la gestión del código fuente
del proyecto está basada en la combinación de GitFlow y Peer Reviews. Por
tanto, usaremos dos ramas principales por defecto: “_main_” y “_develop_”. En
la rama “main” tendremos el código puesto en producción, mientras que en la rama
“develop” se ubicará el código destinado al desarrollo de versiones
posteriores.

En la fase de desarrollo contaremos con la rama principal “_develop_” y
crearemos una rama para cada subsistema del proyecto siguiendo la siguiente estructura:
“_module/nombreDelModulo_”. Dentro de estas ramas crearemos una rama para cada
funcionalidad a desarrollar en el proyecto y que pertenezca a dicho subsistema.
La rama se creará siguiendo la siguiente estructura: “_feature/nºIssue_” donde
nºIssue es el número generado automáticamente por GitHub al crear una issue.
Cuando consideremos que dicha funcionalidad está “hecha”, el autor de dicha
funcionalidad, tras tener aprobado el pull request, realizará el merge de la
rama de la funcionalidad con la rama “_develop_”, debiendo solucionar los
posibles conflictos que aparecieran y asegurándose que funciona todo antes de
completar el merge.

Para corregir errores y bugs en producción (rama “main”) crearemos una rama
especial llamada “hotfix/nºIssue”. Dada la urgencia de corregirlos, el equipo de
desarrollo se encargará de subsanarlos lo antes posible en dicha rama y, una
vez corregidos, mezclar dicha rama creada con la rama “main” creando una
etiqueta tipo tag con la nueva versión ya corregida.

En caso de que el error se detecte antes de la puesta en producción, se seguirá 
el procedimiento descrito en el apartado de _Gestión de incidencias_.

Por último, se creará una rama para el milestone 2 con nombre “_milestone/M2_”.
En esta rama se fusionarán todos los módulos, estén completados o no, con el
objetivo de mostrar el avance del proyecto hasta la fecha durante la defensa
del M2.

Para fusionar las ramas se seguirán distintas estrategias:

* En el caso de una fusión de una rama “_feature/nºIssue_” a
  “_module/nombreDelModulo_” se necesitará de la aprobación de al menos un
  revisor durante el pull request. Este tipo de rama será eliminada una vez
  haya sido fusionada.

* Cuando se trate de la fusión de una rama “_module/nombreDelModulo_” a
  “_develop_” se requerirá de la aprobación de al menos dos revisores
  distintos.

* En el caso de que la fusión tenga como destino “_main_”, se requerirá de al
  menos tres revisiones (en este caso deberá haber al menos un revisor por cada
  equipo que colabora en el proyecto). Si se tratase de una rama de hotfix no se
  requerirá que los revisores sean de distintos grupos pues se primará la rapidez.

* En el caso de que la fusión tenga como destino “_milestone_” no se necesitará
  ninguna aprobación para la fusión de los cambios.

Todos los revisores deberán ser individuos distintos al que lo abrió (es el que
realiza la funcionalidad). Será tarea de la persona que realizó la
funcionalidad, fusionar los cambios resolviendo los conflictos (cuando cumpla
con las estrategias de fusión de pull requests definidas arriba) y cerrar la
issue/issues afectadas en el tablero del proyecto. Las revisiones requerirán de
un mensaje por parte del revisor para indicar la aprobación o para indicar los
cambios a realizar o el problema encontrado en caso de encontrar errores.

### Política de issues

El nombre de las issues vendrá determinado por el siguiente patrón:
_“feature-nºIssue/NombreDeLaFuncionalidad_”.

El ciclo de vida de las issues será el siguiente:

1. Se crea la issue en la columna New del tablero del proyecto.
2. Se mueve la issue a la columna Backlog si se va a trabajar en ella durante
   la iteración/milestone actual. Se dejarán en la columna Ready si por algún 
   motivo está lista para entrar en la columna In Progress pero se tiene que 
   esperar a que se termine alguna tarea de las que están en desarrollo.
3. Cuando se crea la rama de la issue y se empieza a trabajar en ella, se pasa
   dicha issue a la columna In Progress. Los miembros del grupo solamente
   podrán tener una issue abierta asignada de esta columna (In Progress).
4. Cuando todos los cambios han sido implementados, se abrirá una pull request
   hacia la rama superior correspondiente y se trasladará la issue a la columna
   In Review.
5. En el momento en que la funcionalidad a la que hace referencia la issue ha
   sido completada se cerrará dicha issue (el cierre lo realiza el encargado de
   fusionar los cambios) y se moverá, automáticamente, a la columna de Done.

### Política de etiquetado

Las issues es muy recomendable que sean etiquetadas para facilitar visualmente su localización.
Nosotros definimos las siguientes etiquetas:

* Enhacenment: para issues que traten mejoras/incrementos/correcciones.
* Test: para issues que incluyan tests.
* Bug: para issues que solucionen bugs/errores.
* Wontfix: para issues en las que ya no se va a trabajar.
* Duplicate: para issues duplicadas.

### Política de versionado

Seguiremos la política de versionado semántico, siguiendo el patrón X.Y.Z,
donde X, Y, Z tomarán los siguientes valores:

* X será usada para cambios mayores y supondrá romper la compatibilidad hacia
  versiones anteriores. Para el desarrollo inicial, se empezará en la 0.Y.Z,
  siendo la versión 1.0.0 la que defina la primera versión pública.

* Y será usada para cambios menores. No romperá la compatibilidad del proyecto,
  e incluirá nuevas funcionalidades sustanciales o mejoras. También pueden
  incluir parches.

* Z será usada para corregir errores. No romperá la compatibilidad deI proyecto
  y sólo se realizarán cambios internos para corregir comportamientos
  indebidos.

Es importante señalar que cuando una versión mayor se incrementa (X), el resto
se pone a 0. Cuando una versión menor se incrementa (Y), la versión de
parches (Z) se pone a 0.

La versión se indicará creando una etiqueta de tipo tag con el número de la
versión cada vez que se actualice las ramas “_main_” o “_develop_”.

### Gestión de incidencias
Para la gestión de incidencias se distinguen dos tipos diferenciados de incidencias:
* Incidencias generales: son aquellas que fueron consideradas a la hora de realizar el
  diagrama de dependencias y que por tanto se conocía cuando iban a surgir, quién las
  tenía que modificar y cuándo y dónde hacerlo. No tienen por qué aparecer en el registro
 de incidencias.
* Incidencias específicas: son aquellas que surgen durante el desarrollo del proyecto.
  Cada equipo usará el Registro de incidencias propio para autoasignarse incidencias 
  o que otros grupos se las asignen.

Todas las incidencias se trabajarán como issues por lo que seguirán el ciclo de vida 
de las issues. Para los revisores de las incidencias específicas se intentará que se 
sean personas de los grupos que abrieron la propia incidencia para asegurar que la 
solución propuesta sea válida.
Por ejemplo, un caso de gestión de incidencias sería el siguiente, el equipo 3 implementa 
una funcionalidad y les pasa al equipo 2 esa funcionalidad para que rediseñen las vistas. 
Hecho eso el equipo 2 pasa al equipo 1 esas vistas rediseñadas para que las traduzcan. 
En este ejemplo podemos encontrar dos incidencias generales reales que han ocurrido durante
el proyecto (el diseño por parte del grupo 2 y la traducción por el 1).


## Entorno de desarrollo

En nuestro proyecto hemos utilizado diferentes entornos de desarrollo y
sistemas operativos para desarrollar nuestra aplicación Django, Decide. En esta
sección, detallaremos los diferentes entornos de desarrollo y sistemas
operativos utilizados por nuestro equipo (decide-part-trebujena-1) y
explicaremos cómo se instalaron y configuraron para trabajar en nuestra
aplicación.

Un entorno de desarrollo (también conocido como entorno de programación o
entorno integrado de desarrollo, IDE por sus siglas en inglés) es una
aplicación que proporciona herramientas y funcionalidades para facilitar el
proceso de desarrollo de un software. Estos entornos suelen incluir
características como un editor de código, depurador, gestor de versiones y
otras herramientas que facilitan la escritura, depuración y gestión del código
fuente de una aplicación.

En nuestro equipo, hemos utilizado dos entornos de desarrollo diferentes:
Visual Studio Code (en adelante: VS Code) e PyCharm de JetBrains.

VS Code, por su parte, es un **editor gratuito** y de código abierto,
desarrollado
por Microsoft, mientras que PyCharm es un **IDE**, de código abierto
igualmente,
desarrollado por JetBrains.

Para utilizar cualquiera de estos entornos de desarrollo con nuestra aplicación
Django, seguimos los siguientes pasos generales:

1. Descargamos e instalamos el entorno de desarrollo en cuestión. Esto puede
   hacerse desde la página web del proveedor del entorno.
2. <p>Una vez instalado, el entorno de desarrollo se puede abrir y utilizar para comenzar a desarrollar la aplicación. Sin embargo, debemos realizar algunas configuraciones previas para que Decide pueda funcionar en nuestra máquina sin inconvenientes.</p><p>Al usar VS CODE es altamente recomendable realizar el paso 3. Con PyCharm, al ser un IDE, posee todos los recursos necesarios para programar en Python, por lo que podemos pasar directamente al paso 4.</p>
3. Para continuar con el desarrollo en VS CODE, es altamente recomendable
   instalar el paquete de extensiones para trabajar en Python. Estas pueden
   añadirse a nuestra lista de extensiones con facilidad desde la pestaña
   “Extensiones”.
4. Una vez instalado, abrimos la carpeta de nuestro repositorio e iniciamos una
   consola en nuestra máquina.
5. Nos dirigimos (haciendo uso del comando cd) al directorio donde guardamos el
   archivo: requirements.txt; ubicado (tomando como carpeta raíz la del
   repositorio) en “decide/”.
6. Activamos nuestro entorno virtual de Python.
7. Ejecutamos: pip install -r requirements.txt; este comando instalará en
   nuestro entorno virtual todas las dependencias necesarias para lanzar el
   proyecto.
8. Instalamos postgresql en nuestra máquina como base de datos y creamos un
   usuario y una tabla con el nombre que deseemos para utilizar en la
   aplicación.
9. Concedemos permisos al usuario en la base de datos con: “GRANT ALL
   PRIVILEGES ON DATABASE nombre_db TO user;” (este comando se ejecutará dentro
   del terminal de postgres).
10. Volvemos a nuestro repositorio y creamos una copia de
    “local_settings.example.py” llamada “local_settings.py” y configuramos en
    la DATABASES lo siguiente:
    ```
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'decidedb',
            'USER': 'decideusr',
            'PASSWORD':'complexpassword',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }
    ```
    y sustituimos en los campos: NAME, USER y PASSWORD, el nombre de la base de
    datos, el username y la contraseña que hemos creado anteriormente.
11. Con todo lo anterior, en ambas herramientas dejamos configurado el proyecto
    de Decide.
12. Para lanzar el proyecto, ejecutamos desde el directorio /decide del
    repositorio lo siguiente:
    > python manage.py makemigrations

    > python manage.py migrate

    > python manage.py loaddata inital_data.json
     
    > python manage.py compilemessages 

    > python manage.py runserver

    que dejará corriendo la aplicación en el puerto 8000 de localhost.

En definitiva, VS Code y PyCharm han resultado ser excelentes opciones para
nuestro equipo gracias a sus características y facilidad de uso. Ambos entornos
ofrecen un editor de código completo con resaltado de sintaxis, autocompletado
y herramientas de refactorización. Además, incluyen un depurador integrado que
permite inspeccionar y depurar el código en tiempo real, y herramientas de
gestión de versiones que facilitan el control de cambios y la colaboración con
otros desarrolladores.

Como hemos podido apreciar, la instalación y puesta en marcha de Decide es muy
similar para ambos, pues lo realmente complejo se realiza fuera del entorno de
desarrollo. Esto ha facilitado al equipo el arranque del proyecto, y nos ha
permitido poder solucionar problemas que otros compañeros tenían aún usando
herramientas diferentes.

Por otro lado, también nos gustaría aclarar que en nuestro equipo se han
utilizado incluso diferentes sistemas operativos. En concreto, tres de los
cinco miembros del equipo han desarrollado nuestra aplicación en una máquina
virtual/partición de disco con la imagen de Ubuntu, mientras que otros dos
miembros lo han hecho en macOS, el sistema operativo por excelencia de Apple.
Gracias a la similitud de ambos sistemas (sistemas UNIX), esta diferencia
tampoco ha supuesto un gran impedimento para el equipo al comienzo del
proyecto.

En resumen, nuestro equipo ha utilizado diferentes entornos de desarrollo y
sistemas operativos para desarrollar Decide, pero todos hemos coincidido en el
uso de pyenv o virtualenv como gestor de entornos virtuales de python y en los
pasos de instalación de la base de datos y los requisitos del proyecto. Hemos
llegado a la conclusión de que, tanto VS Code como PyCharm, a pesar de sus
grandes diferencias, son excelentes opciones como entornos de desarrollo.
Además, consideramos que, tras su uso a lo largo del proyecto, es prácticamente
indiferente utilizar macOS o Ubuntu, pues todas las guías de la asignatura son
fácilmente adaptables a ambos sistemas.

## Ejercicio de propuesta de cambio

Supongamos que queremos dejar implementado nuestro propio inicio de sesión/registro mediante social accounts para poder homogeneizar el diseño y traducir las vistas. Para ello, nosotros, al ser los encargados del módulo de autenticación crearíamos una issue en el tablero de GitHub en la columna New y la trasladamos a Backlog y de ahí a la columna In Progress (siempre y cuando no tengamos más tareas en desarrollo).

En este ejemplo nuestra tarea requeriría crear una rama feature/XXX desde module/autenticacion. En esta rama nosotros nos encaragaríamos de realizar una vista HTML básica en la que funcionase el logueo por redes sociales mediante OAuth con la misma seguridad con la que lo tenemos implementado actualmente. Para ello estudiaríamos la forma en la que el módulo allauth trabaja para poder imitarlo/replicarlo sin consecuencias ni vulnerabilidades. Hecho eso realizaríamos los tests de la funcionalidad para asegurarnos que todo está correcto (este paso puede omitirse en este momento del proceso siempre y cuando los tests se realicen sobre el módulo de autenticación antes de que entre en producción).

Ahora se abriría un pull request desde la rama actual a module/autenticacion. Cuando obtenga una review positiva se fusionará. La tarea debe haberse pasado a In Review. Tras la fusión se cerrará la issue.

Ahora es el turno del grupo 2 (encargados del diseño) de traerse el módulo de autenticación a la rama module/diseño para darle CSS al archivo HTML. El proceso sería el mismo pero cambiando el module/autenticacion por module/diseño. Tras terminar, sería el grupo 1 (otra vez) de continuar con la tarea, en este caso se lo traería al modulo de traducción. El proceso se repetiría, ahora sobre module/traduccion.

Cuando todas las funcionalidades y tests de ese módulo se han terminado, se fusiona dicho módulo con develop (2 aprobaciones necesarias) produciendo una release (minor). Cuando todos los módulos están fusionados se fusiona develop con main (3 aprobaciones necesarias, una de cada equipo) produciendo una release (versión pública).

Si hubiese algún fallo en producción (por ejemplo cambia la configuración del paquete) se crearía una rama tal que hotfix/YYY por el equipo que lo detectase y se solucionaría lo antes posible.

Si quedasen dudas sobre como funcionaría algo del proceso, en la metodología está desarrollado y detallado cada uno de los puntos que aparecen en el ejemplo.

Para ejecutar el proyecto durante la realización de las issues se usarán las instrucciones de despliegue local que aparecen en el apartado de Entorno de desarrollo. En el caso de que se vayan a subir los cambios a GitHub se ejecutarán los siguientes comandos:
```
git add .
git commit #(se rellena siguiendo la plantilla)
git push
```

Para fusionar ramas se puede usar el editor web de GitHub o lanzar los siguientes comandos:
```
git checkout rama_en_la_que_quiero_fusionar #(destino)
git pull
git checkout rama_que_quiero_fusionar #(origen)
git merge rama_en_la_que_quiero_fusionar
```

Se resolverían los conflictos y se subiría esos cambios siguiendo los comandos que se han definido más arriba para subir los cambios durante el desarrollo de las tareas de las issues.

\* Cada vez que se hace un push a develop o se crea una tag de release se lanza el workflow del actions que lanza los tests y comprueba que pasen.

## Conclusiones y trabajo futuro
Durante este proyecto hemos podido, por primera vez, trabajar en un equipo de grandes dimensiones lo que ha supuesto un gran reto para nosotros pues, aún estando divididos en subequipos y organizados (con un coordinador por subequipo), hemos sido consciente de la importancia de una comunicación continua entre todos los miembros del proyecto y no centrarnos solo en nuestro módulo y tareas. Así, hemos conocido cómo es integrarse con otros equipos, a veces desconocidos, y estar dependiendo unos de otros para poder acabar los objetivos y alcance marcado. También, hemos aprendido la importancia de tener un coordinador, encargado de ser el responsable de comunicarse con el resto de compañeros y estando presentes en todas las reuniones que se hacían de integració. Esto ha hecho que el subequipo al completo haya estado en todo momento alerta de lo que pasaba en el resto de subgrupos.

Es por tanto, que la comunicación y trabajo continuo haya sido clave para el éxito del proyecto. En líneas generales, estamos satisfechos del trabajo realizado, no solo por todas las funcionalidades implementadas y las nuevas herramientas que hemos tenido la oportunidad de aprender y que seguro usaremos en proyectos futuros (GitHub Actions y Docker), pero por como hemos gestionado el equipo al completo y la resolución de incidencias de forma rápida y sin malentendidos.

Para futuros trabajos para el proyecto se propone para el módulo de autentificación la implementación de certificado digital, que aunque estaba propuesto entre las distintas funcionalidades a implementar, su alta complejidos hizo que obtásemos por funcionalidades más sencillas que sabíamos que seríamos capaces de completar con éxito.



