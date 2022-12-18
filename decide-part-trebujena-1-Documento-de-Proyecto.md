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
| [Cambron Tocados, Vicente](https://github.com/vicato2000) | HH | CC | LoC | 8 | II |<ul><li>API Rest para usuarios</li></u>|
| [Cavero López, Francisco Javier](https://github.com/javiercavlop) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
| [García Marín, José Luis](https://github.com/josgarmar31) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u>|
| [García Fernández, Alejandro](https://github.com/Alex-GF) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
| [Domínguez Garoz, Irene Xiang](https://github.com/irenedguez) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
| **TOTAL** | | | | | | | |

## Integración con otros equipos


     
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

## Conclusiones y trabajo futuro
Durante este proyecto hemos podido, por primera vez, trabajar en un equipo de grandes dimensiones lo que ha supuesto un gran reto para nosotros pues, aún estando divididos en subequipos y organizados (con un coordinador por subequipo), hemos sido consciente de la importancia de una comunicación continua entre todos los miembros del proyecto y no centrarnos solo en nuestro módulo y tareas. Así, hemos conocido cómo es integrarse con otros equipos, a veces desconocidos, y estar dependiendo unos de otros para poder acabar los objetivos y alcance marcado. También, hemos aprendido la importancia de tener un coordinador, encargado de ser el responsable de comunicarse con el resto de compañeros y estando presentes en todas las reuniones que se hacían de integració. Esto ha hecho que el subequipo al completo haya estado en todo momento alerta de lo que pasaba en el resto de subgrupos.

Es por tanto, que la comunicación y trabajo continuo haya sido clave para el éxito del proyecto. En líneas generales, estamos satisfechos del trabajo realizado, no solo por todas las funcionalidades implementadas y las nuevas herramientas que hemos tenido la oportunidad de aprender y que seguro usaremos en proyectos futuros (GitHub Actions y Docker), pero por como hemos gestionado el equipo al completo y la resolución de incidencias de forma rápida y sin malentendidos.

Para futuros trabajos para el proyecto se propone para el módulo de autentificación la implementación de certificado digital, que aunque estaba propuesto entre las distintas funcionalidades a implementar, su alta complejidos hizo que obtásemos por funcionalidades más sencillas que sabíamos que seríamos capaces de completar con éxito.



