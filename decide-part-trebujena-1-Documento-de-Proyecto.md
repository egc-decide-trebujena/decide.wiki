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
| [Cambron Tocados, Vicente](https://github.com/vicato2000) | HH | CC | LoC | TT | II |<ul><li>API Rest para usuarios</li></u>|
| [Cavero López, Francisco Javier](https://github.com/javiercavlop) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
| [García Marín, José Luis](https://github.com/josgarmar31) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u>|
| [García Fernández, Alejandro](https://github.com/Alex-GF) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
| [Dominguez Garoz, Irene Xiang](https://github.com/irenedguez) | HH | CC | LoC | TT | II | <ul><li>Algo</li></u> |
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




## Visión global del proceso de desarrollo

 

## Entorno de desarrollo



## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro


