# decide-part-trebujena-3
* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo
| Miembro | Implicación |
|---------|:-----------:|
|Conde Marrón, Ana|10|
|Espinosa Rodríguez, Mario|10|
|Padilla Tabuenca, Manuel Jesús|10|
|Ortiz Gutierrez, José Carlos|10|
|Reyes López, Marta|10|
|Terroba Orozco, Javier|10|

## Enlaces de interés
* [Repositorio de código](https://github.com/egc-decide-trebujena/decide)
* [Diario del grupo](https://github.com/egc-decide-trebujena/decide/wiki/decide-part-trebujena-3-diario-de-grupo)
* [Registro de incidencias](https://github.com/egc-decide-trebujena/decide/wiki/decide-part-trebujena-3-registro-de-incidencias)

# Documento de Proyecto
## Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| -- | :--: | :--: | :--: | :--: | :--: | -- |
| [Conde Marrón, Ana](https://github.com/anac29) | HH | CC | LoC | TT | II |<ul><li>Estadísticas del Dashboard</li><li>Creación de documentos de estadísticas</li></u>|
| [Espinosa Rodríguez, Mario](https://github.com/Marioespiro) | HH | CC | LoC | TT | II | <ul><li>Modelo de pregunta con escaños</li><li>Postprocesado con algoritmo D'hondt</li></ul> |
| [Padilla Tabuenca, Manuel Jesús](https://github.com/mpadillatabuenca) | 46 | CC | LoC | 7 | 6 | <ul><li>Algoritmo de recuento Borda</li></ul>|
| [Ortiz Gutierrez, José Carlos](https://github.com/josecaog26) | HH | CC | LoC | TT | II | <ul><li>Cálculo de paridad en todas las votaciones</li></ul>| |
| [Reyes López, Marta](https://github.com/martirl11) | HH | CC | LoC | TT | II | <ul><li>Respuestas echo bot de Telegram</li></ul> |
| [Terroba Orozco, Javier](https://github.com/javi-11) | HH | CC | LoC | TT | II | <ul><li>Estadísticas por votación de dashboard</li></ul> |
| **TOTAL** | | | | | | | |

## Integración con otros equipos

- [decide-part-trebujena-1](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-1): 
     -Este grupo se ha encargado de hacer la parte de autenticación con social accounts y otros métodos. Por ello esto se ha tenido que integrar con el resto de equipos pues en sus inicios de sesión se tendrían que generar tokens necesarios para acceder a las vistas de administrados.
     -Este equipo también se ha ocupado de traducir decide y debido a que se han generado nuevas vistas para dashboard la integración fue necesaria para que estas vistas también estuviesen disponibles en más idiomas.
    -Dado que este grupo manejaba los usuarios de la página la incidencia de crear un campo género fue redirigida a ellos para que fuese posible hacer cálculos de paridad.
- [decide-part-trebujena-2](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-2): este equipo se ocupará del diseño de las vistas y la importación de censos.
    -En lo que se refiere a las vistas todas las creadas tuvieron que ser modificadas por diseño para que cumpliese los principios de usabilidad y accesibilidad.
     
## Resumen ejecutivo
A continuación se tratarán todos los apartados para repasar el desarrollo de nuestro proyecto.

En cuanto a nuestro sistema de desarrollo, hemos utilizado el framework Django para poder realizar cambios sobre el proyecto Decide. Este proyecto cuenta con varios módulos que realizan en conjunto las funciones que permiten la creación de votaciones, y votación de forma anónima en ellas.
Los cambios en los que se ha centrado nuestro subgrupo engloban los módulos de postprocesado y visualización, permitiendo la creación de nuevos tipos de votaciones así como poder mostrar nuevas estadísticas de votaciones, incluyendo las nuevas.
Todos estos cambios serán tratados en el apartado **Descripción del sistema**

También hablaremos del **Proceso de desarrollo**, en este apartado se tratan todas las herramientas utilizadas para el desarrollo de los cambios en Decide, se enumeran las herramientas de elaboración de código, comunicación, gestión del cambio y despliegue.
A continuación se cita de forma enumerada todos los pasos desde que se crea una incidencia hasta que se resuelve, poniendo el ejemplo de dos incrementos distintos.

A continuación, en  **Entorno de desarrollo**, se trata todo el proceso necesario para instalar y desplegar la aplicación, así como las herramientas que cada miembro del grupo ha utilizado para editar código fuente.
En cuanto a la instalación y preparación de la aplicación se tratan los siguientes pasos:

1. Creación de entorno virtual Python.
2. Creación y configuración de la base de datos Postgres.
3. Configuración de local_settings.py.
4. Instalación de dependencias y procedimientos de Django.

Finalmente se discute un problema que se ha tenido a la hora de desarrollar una nueva aplicación Django, dashboard.

En el apartado **Ejercicio de propuesta de cambio**, se describe de forma detallada cómo se debería implementar una nueva funcionalidad que se deseara añadir a Decide, para ello se hace uso de comandos y formas exactas de desarrollarla.
Este ejercicio sirve para probar el proceso evolutivo y de gestión del cambio de nuestro grupo.

Por último, en el apartado **Conclusiones y trabajo futuro**, se citan las conclusiones obtenidas por los miembros de nuestro subgrupo así como sugerencias de cambios futuros que podrían hacer los próximos alumnos de la asignatura.



## Descripción del sistema

El proyecto decide-part-trebujena nace como respuesta a las limitaciones que posee el proyecto de [decide original](https://github.com/EGCETSII/decide). Esta aplicación web es un sistema de voto electrónico que permite, a través de un censo, gestionar y controlar distintas votaciones, así cómo extraer estadísticas básicas de las mismas. Para la construcción de este proyecto, se ha subdividido en 8 módulos distintos, para favorecer una alta cohesión y un bajo acoplamiento. Estos subsistemas son:
* Autenticación: Modulo encargado de la gestión del registro e inicio de sesión de los usuarios y votantes.
* Censo: Se encarga de la gestión de grupos de personas con autorización a una votación concreta. 
* Votaciones: Se encarga de la creación y gestión de votaciones, así como sus correspondientes opciones y preguntas.
* Cabina de Votación: Se encarga de generar una interfaz amigable con los usuarios a la hora de votar, tratando de gestionar el proceso de la manera más sencilla posible.
* Almacenamiento de Votos: Se encarga de almacenar los votos ya cifrados en la base de datos.
* Recuento (MixNet): Es el encargado de la parte criptográfica de una votación. Para ampliar la seguridad del sistema, se hace uso del criptosistema asimétrico de elGamal para la codificación de las contraseñas y el token de sesión de los consumidores.
* Post-Procesado: Se encarga de traducir los resultados obtenidos tras los recuentos de las votaciones en información coherente y útil.
* Visualización de Resultados: Se encarga de mostrar la información tras el post-procesado de una manera gráfica y sencilla.

La aplicación está desarrollada en el framework Django 2.0, haciendo uso de la versión 3.8 de Python. Este framework hace uso del patrón arquitectónico modelo-vista-plantilla (MVT) para su funcionamiento:

* Modelo: El modelo va a actuar como la interfaz de tus datos, y el responsable de mantenerlos. Es la estructura lógica detrás de toda la aplicación y está representada por una base de datos. En decide-part-trebujena se utiliza Postgres, un sistema de gestión de bases de datos relacional orientado a objetos y de código abierto. La característica fundamental de Postgres es su control de concurrencia orientada a entornos de producción, pues agrega una imagen del estado de la base de datos a cada transacción permitiendo transacciones muy consistentes.

* Vista: la vista es el componente que se encarga de la presentación de la información al usuario. Se encarga de mostrar los datos que se le proporcionan por el modelo y de recoger la entrada del usuario. Si se está familiarizado con el patrón modelo-vista-controlador, Django lo rediseña fusionando las vitas y los controladores, por lo que ahora la vista contempla la lógica de negocio de la aplicación.

* Plantilla: la plantilla es un archivo que contiene la estructura de la interfaz de usuario de la aplicación. Se utiliza para separar la lógica de la aplicación de la presentación de la misma, lo que permite que diferentes vistas compartan la misma plantilla y solo cambien la información específica que se muestra. En decide-part-trebujena, se ha hecho uso del framework BootstrapVue para la construcción de plantillas responsivas y adaptables a los formatos contemplados en las nuevas tecnologías.

Como se comentó al inicio del apartado, este proyecto usa decide como base. Sin embargo, se han realizado una serie de cambios para ampliar el alcance del mismo, y tener un sistema mucho más completo en la mayoría de sus apartados. Este documento se centrará en aquellos cambios realizados por el subgrupo decide-part-trebujena-3:
*  **Visualización de estadísticas generales de dashboard**: esta funcionalidad recoge los datos de las votaciones y elabora estadísticas que posteriormente se presentarán a modo de panel de dashboard. Podemos visualizar los usuarios de la aplicación, el porcentaje del censo que ha votado una votación y el número de encuestas votadas por usuario. Estos datos son en tiempo real por lo que no es necesario que la votación haya finalizado y se haya hecho el recuento.El módulo de diseño tuvo que rediseñar las vistas para que cumpliesen los principios de usabilidad y accesibilidad.
*  **Creación de documento con estadísticas**: se crea un documento pdf a partir de los datos del tablero dashboard. Esto será útil para poder llevar lo que aporta la aplicación a otros ámbitos. Se llevó a cabo creando un documento html con los datos generados y conviritiéndolo a pdf.
*  **Algoritmo de recuento borda**: Se ha implementado la capacidad de realizar votaciones de ordenación, es decir, que hacen uso de algoritmos de recuento borda. Este algoritmo toma las votaciones que ha dado el usuario y dependiendo del orden que ha especificado se le asigna un valor u otro, este valor fluctúa entre 1 y N, siendo N el número de opciones disponibles. Es decir, en una votación con 3 opciones, la primera que seleccione el usuario tendría puntuación de 3 y la última 1. En cuanto a la integración de esta funcionalidad con el resto de módulos, podemos decir que es "limpia" ya que el algoritmo toma y devuelve los datos actuando como una caja negra. En lo que se refiere a la integración para este apartado se ha modificado la vista de la cabina de votación de tipo borda.
*  **Paridad**: Tomando el campo que ha implementado el grupo decide-part-trebujena-1 de género en cada votante, se ha realizado un algoritmo que una vez se hace el recuento de una votación, se comprueba el número de votantes femeninos, masculinos y otros, y se comprueba si esta votación cumple paridad o no, indicándolo de una forma clara en la vista de visualización de resultados. Se pidió al módulo de autenticación a través de una indicencia añadir el campo género para los users.
*  **Postprocesado con algoritmo D'Hondt**: Para la realización de esta tarea se creó en primera instancia un nuevo tipo de pregunta en el modelo de votaciones, el cual indicaba al módulo de postprocesado que se le debía aplicar el algoritmo de D'Hondt a sus resultados. Tras implementar esta versión inicial de esta funcionalidad con un número de escaños fijos en el cálculo, se añadió al modelo un atributo escaños variable. Tras muchas dudas sobre cómo realizar dicho cambio de forma que fuera invisible para el resto de tipos de votación, finalmente se declaró el tipo DHondtQuestion en el modelo, el cual hereda de Question, permitiendo dicha distinción modificar las vistas de administración de la forma deseada. 
*  **Visualización de dashboard de una votación concreta**: Esta funcionalidad consiste en recoger todos los datos de los diversos tipos de votaciones, incluyendo las implementadas en el módulo de postprocesado, y mostrarlas de una manera más intuitiva y cómoda de cara al usuario, empleando entre otros elementos varías gráficas para saber cuál ha sido el resultado final, cuantos usuarios votaron y cuantos no y la paridad de las votaciones. Además de esto hay varios campos de texto con mensajes personalizados para mostrar algunos de estos datos, como son el estado de la votación o el mensaje acerca de si se ha cumplido la paridad. El módulo de diseño tuvo que rediseñar las vistas para que cumpliesen los principios de usabilidad y accesibilidad.
*  **Creación de bot de Telegram**: el cual a través de unos comandos que el usuario le pasa da información de los ratos recogidos por dashboard la cual incluye  datos de las votaciones y la elaboración de estadísticas. Los comandos a disposición del usuario son los básicos (start y help) para que pueda entender como usar el resto de comandos que dan acceso a el número de usuarios de la aplicación, las votaciones, la votaciones con sus participantes, los porcentajes de participación en las votaciones y e información de una votación concreta.



## Visión global del proceso de desarrollo
Lo primero que se hizo para abordar el proyecto fue decidir qué módulos se diseñarían, esto se hizo en conjunto con el resto de grupos pues los módulos a elegir no se podían repetir. Se decidió optar por Visualización y Post-procesado. Para llevar a cabo este proyecto se han utlizado las siguientes herramientas:
   - **Clockify**: para el control de las horas de trabajo de los distinto miembros del proyecto.
   - **Selenium**: para la creación de test de vista.
   - **Telegram**: para comunicarnos con el bot creado.
   - **VisualStudio**: para el desarrollo del código.
   - **PyCharm**: para el desarrollo del código.
   - **Discord**: para las comunicaciones y las reuniones entre los subgrupos y decide-part-trebujena.
   - **Drive**: para la creación de documentos como el acta fundacional.
   - **Whats's app**: para comunicaciones de urgencia.
   - **GitHub**: para la gestión de códigos y documentación del sistema.
   - **GitHub actions**: para hacer posible la integración contínua por medio de los workflows.
   - **Docker**: para el despliegue en contenedor de la aplicación.
   - **Vagrant**: para el despliegue en máquinas virtuales.
   - **Doddle**: para buscar la fecha idónea en la que realizar las reuniones potenciando que asistan el mayor número de personas.
   - **Chromium**: como webdriver para los test de selenium.
   - **Github projects**: para la creación del tablero Kanban para tener organizadas las issues siguiendo un ciclo.
A continuación, se explicará como introducir un cambio en decide que englobe los módulos desarrollados. El proceso que se debería seguir es:
   1. Inscribir la tarea en el tablero de github project en la columna New ya sea debido a que el grupo quiere introducir una funcionalidad nueva o que un grupo nos ha inscrito una incidencia.
   2. Seguidamente, se asigna la tarea a alguno de los miembros del grupo, si es de Visualización se asignaría a Javier Terroba Orozco, Marta Reyes López o Ana Conde Marrón y si es de Post-procesado a Manuel Jesús Padilla Tabuenca, José Carlos Ortiz Guitiérrez o Mario Espinosa Rodríguez. Una vez asignada pasa a la columna de Backlog.
   3. Cuando la tarea vaya a ser abordada en un periodo cercano de tiempo se pasa a la columna de Ready.
   4. Cuando se vaya a comenzar a desarrollar la tarea se pasa a la columna de In Progress.


> Pongamos por caso que se quiere añadir un nuevo tipo de recuento (módulo de Post-Procesado). Lo primero que se deberá hacer es modificar el modelo de voting para meter un nuevo tipo de pregunta, tras esto será necesario manejar el tipo de pregunta en el módulo de postprocesado y se meten los algoritmos necesarios. Con los algoritmos necesarios se engloba a todas esas operaciones que se deben hacer con el voto para que se adpate al tipo de recuento esperado. Dependiendo del tipo de recuento podrá ser necesario cambiar la cabina de votación como tuvo que hacer uno de los integrantes de Post-Procesado al crear el recuento Borda. Para este tipo de recuento había que ordenar las opciones por tanto ya no valía con devolver una sólo respuesta. Una vez implementada completamente la funcionalidad será necesario elaborar los tests pertinentes siempre siguiendo la estrategia de test que tienen como objetivo conseguir el mayor coverage. Este cambio deberá de ser comunicado al grupo de visualización pues al introducir un nuevo tipo de votación puede afectar a cómo se mostrarán las estadísticas bien porque la forma de recuento ha cambiad por ejemplo en en caso de la votación D'hondt habría que hacer un recuento por escaños que no se hará igual que el recuento borda que da más importancia a las opciones escogidas primero que a las últimas. El cambio ya está listo para ser subido al módulo de Post-Pocesado y como las funcionalidades ya están probadas se podría subir a _develop_. Como ya estaría en el módulo de Post-procesado los integrantes de Visualización ya podrían tomar estos cambios e introduciros en su módulo lo que podría deriva a ciertos conflictos que tendrán que ser solucionados. Al subir a develop se habrían ejecutado el actions y si todo ha ido bien y han pasado todos los tests, se habrá generado el informe de **Codacy**. Si todo marcha bien en el actions quiere decir que el commit ha pasado todos los controles necesarios para poder ser mergeado con _main_ y por tanto estará preparado para la posterior puesta en producción. También necesario configurar **Docker** de forma que los cambios introducidos tengan la misma performance que cuando se desplegaba en local.

> Por otro lado, expondremos ahora como introducir un cambio en visualización, concretamente a al dashboard de cada votación. Un cambio que podría valorarse sería añadir una nueva estadística en el dashboard. Lo primer oque hay que comprobar es el origen de los datos a cambiar pues puede provenir de posprocesado o podría venir de cualquier otro módulo. Una vez identificado en la vista de dashboard se recogerían los datos, en función de cómo se quieran representar se almacenarán de una forma u otra en el contexto.
Formas de representar:
* En caso de ser una **gráfica**: habrá que añadir al contexto por separado los valores que tendrá y las etiquetas.
* En caso de ser un **campo de texto**: se pueden hacer varias cosas:
   1. En algunas ocasiones se han añadido directamente los campos de texto tal y como se iban a mostrar más adelante en la visualización (dashboard).
   2. En otras ocasiones se ha pasado un valor y en función de este se genera una frase distinta en la dashboard.
* En algunas **ocasiones** puntuales: se han tenido que calcular las estadísticas en la propia vista.
Una vez implementada completamente la funcionalidad será necesario elaborar los tests pertinentes siempre siguiendo la estrategia de test que tienen como objetivo conseguir el mayor coverage. El cambio ya está listo para ser subido al módulo de Visualización y como las funcionalidades ya están probadas se podría subir a _develop_. Al subir a develop se habrían ejecutado el actions y si todo ha ido bien y han pasado todos los tests, se habrá generado el informe de **Codacy**. Si todo marcha bien en el actions quiere decir que el commit ha pasado todos los controles necesarios para poder ser mergeado con _main_ y por tanto estará preparado para la posterior puesta en producción. También necesario configurar **Docker** de forma que los cambios introducidos tengan la misma performance que cuando se desplegaba en local.

> Por otro lado, expondremos ahora como introducir un cambio en visualización, concretamente a la vista general e dashboard. Si el cambio que se quiere introducir necesita datos propios de la votación, será necesario obtener los datos de la aplicación store y guardarlos en los modelos de Dashboard, habrá que crear un nuevo model que será donde se guarden esas nuevas estadísticas. Posteriormente, se tendrán que presentar estos datos en la vista de dashboard general, para ello en la vista se pasarán los datos provenientes del model de dashbooard creado. Conjuntamente se tendrá que actualizar la creación del documento pdf pues se tendrá que crear una nueva tabla en html con los datos de esa estadística y transformar ese html a pdf.
Una vez implementada completamente la funcionalidad será necesario elaborar los tests pertinentes siempre siguiendo la estrategia de test que tienen como objetivo conseguir el mayor coverage. El cambio ya está listo para ser subido al módulo de Visualización y como las funcionalidades ya están probadas se podría subir a _develop_. Al subir a develop se habrían ejecutado el actions y si todo ha ido bien y han pasado todos los tests, se habrá generado el informe de **Codacy**. Si todo marcha bien en el actions quiere decir que el commit ha pasado todos los controles necesarios para poder ser mergeado con _main_ y por tanto estará preparado para la posterior puesta en producción. También necesario configurar **Docker** de forma que los cambios introducidos tengan la misma performance que cuando se desplegaba en local.
Habrá que informar al subgrupo que se encarga de diseño pues cualquier cambio en visualización implica la modificación de una vista y dicha vista tendrá que cumplir los principios de usabilidad y accesibilidad. Al estar subida al módulo de visualización podrán acceder a ella y traerse los cambios.

> En el caso de querer añadir un comando al bot de **telegram** (módulo visualización). Para la implementación de este en la clase definida en el echobot.py se deberá añadir una nueva entrada donde se definirá el mensaje al que el bot responderá. Para definir la respuesta del bot debemos sabe si el dato es proporcionado por las entidades de la aplicación o se necesitará cálculo para obtener el resultado. En el primer caso solo hará falta el introducirlo al mensaje con el formato necesario. En el segundo caso se implementará dentro del apartado donde se define la respuesta del mensaje el procedimiento para calcular el dato y una vez tengamos el resultado se añadirá al mensaje con el formato necesario. Una vez implementado el cambio será necesario elaborar las pruebas pertinentes siguiendo la estrategia de prueba. El cambio ya estaría listo para subirse al módulo de **Visualización** y como es un cambio sobre el bot y no se modifica cualquier otra funcionalidad de la aplicación no debería haber conflictos, si los hubiera deberán ser solucionados. Entonces suponiendo con el cambio el módulo está completado ya estaría listo para subirse a rama develop donde se ejecutaría el actions y si todo va bien se habrá generado un informe **Codacy**. Seguidamente será preparado para la puesta en producción y la configuración de **Docker**.
5. Una vez terminada la tarea se pasa a la columna de In REview que tndrá que ser revisada por una persona en el caso de que la pull request se haga al módulo,por dos si se hace a develop y por tres una persona de cada subgrupo si se hace a main.
6. Por último una vez completada la tarea se pasa a la columna de Done.

## Entorno de desarrollo
Respecto al entorno de desarrollo, se ha dado cierta libertad individual de cara a cuál o qué versión usar. La mayoría del grupo ha decidido utilizar VS Code, ya sea instalado a través de apt (Marta, Javier, Manuel y Carlos) o a través del Arch User Repository (Mario). Ana ha preferido utilizar PyCharm y esto no ha generado ningún tipo de problema de código, por lo que no se ha visto razón para impedírselo. 

La versión de python utilizada es la 3.8, y para evitar conflictos con otras versiones que pudieran existir en los equipos de cada miembro se ha optado por declarar cada uno un entorno virtual con dicha versión siguiendo los pasos indicados en la práctica 1 de la asignatura:
* Instalar python 3.8 y los paquetes necesarios para crear entornos virtuales.
* Navegar hasta la carpeta en la que queremos crear dicho entorno virtual.
* Introducir la instrucción  __python3.8 -m venv pyEnv__ en la cual __pyEnv__ sería el nombre que le queremos dar a dicho entorno.
* Cada vez que queramos activarlo ejecutaremos la instrucción __source rutaAPyEnv/bin/activate__.

Para la gestión de bases de datos se ha utilizado postgres en su última versión, la instalación es de la siguiente forma:
* En el terminal de linux, cambiar al superusuario postgres (que por defecto tiene la contraseña de administrador de nuestro equipo) con __sudo su - postgres__.
* Crear un usuario con `psql -c "create user NOMBREUSUARIO with password 'CONTRASEÑA'".`
*  Crear la base de datos y otorgar su autiría al usuario enteriormente creado con `psql -c "create database NOMBREDB owner NOMBREUSUARIO`.
* Para que se puedan ejecutar correctamente los tests de la aplicación, se otorgará al usuario de postgres creado la capacidad de manipular a gran escala la base de datos con `psql -c “alter user NOMBREUSUARIO createdb`.

De cara a la configuración del local_settings.py, los cambios a destacar consisten en declarar localhost como la url base de la aplicación (para poder realizar pruebas de producción en local) e indicar nuestro usuario de postgres, su contraseña y el nombre de la base de datos creada.

Las dependencias de la aplicación han sido definidas en un requirements.txt, de tal forma que, si un desarrollador se baja de cero el repositorio, lo único que tenga que hacer para poder ejecutarlo es:
* Crearse el entorno virtual de python 3.8 y activarlo.
* Instalar las dependencias con `pip install -r requirements.txt`.
* Instalarse postgres, configurarlo y crear una base de datos.
* Modificar los cambios pertinentes en el local_settings.py.
* Realizar las migraciones con `python manage.py makemigrations` y `python manage.py migrate` (en ese orden).
* Ejecutar con `python manage.py runserver`.

Para la mayoría de dependencias de la aplicación, con motivo de evitar posibles problemas futuros de versionado, se instalaba primeramente la dependencia mediante `pip install nombrepaquete`, se comprobaba la versión que pip instalaba, y se indicaba la misma en el requirements.txt para el resto de desarrolladores con "nombrepaquete==versión".

En cuanto a problemas a destacar, comentamos que al implementar dashboard ya que es una aplicación nueva de django que no existía previamente, por lo que inicialmente solo funcionaba en los dispositivos de los miembros de visualización pero en ningún otro. Descubrimos que la causa era que no se encotraba definido en el settings general de decide y sí en nuestros local_settings, por lo que finalmente tras un par de reuniones conseguimos configurar el settings de decide correctamente y quitar de nuestros local_settings algunas partes que sobreescribían el de decide, dejando finalmente solo lo importante. Tras esto comprobamos su funcionamiento en varios dispositivos y fue exitoso.


## Ejercicio de propuesta de cambio

El cambio que se va a proponer será cambiar la forma en la que se muestran los datos estadísticos en la vista individualizada de dashboad. En primer lugar tendremos que cambiar el tipo de gráfico que vamos a representar. En la imagen que se introduce a continuación, se marca con un cuadro en rojo como estaba el código javascript para mostrar un gráfico de barras y en el recuadro verde la modificación que habrá que introducir para mostrar un diagrama de sectores.Estos cambios deberán introducirse en el fichero que se encuentra en la siguiente ruta: [decide](https://github.com/egc-decide-trebujena/decide/tree/develop)/[decide](https://github.com/egc-decide-trebujena/decide/tree/develop/decide)/[dashboard](https://github.com/egc-decide-trebujena/decide/tree/develop/decide/dashboard)/[templates](https://github.com/egc-decide-trebujena/decide/tree/develop/decide/dashboard/templates)/dashboard_with_pv.html.


![](https://cdn.discordapp.com/attachments/1031121347469901890/1054023223668396093/image.png)



![](https://cdn.discordapp.com/attachments/1031121347469901890/1054023432297250867/image.png)

A continuación, veremos como lo que ha cambiado en la vista, en primero lugar la vista antes del cambio y en segundo lugar tras el cambio:


![](https://cdn.discordapp.com/attachments/1031121347469901890/1054022285687791637/image.png)


![](https://cdn.discordapp.com/attachments/1031121347469901890/1054022810567180368/image.png)



Una vez hecho esto habrá que comprobar si alguno de los tests se ha roto y en caso de que no se podrá proceder a subir los cambios.
En la terminal en la ruta en la que tengamos la carpeta .git tendremos que ejecutar lossiguientes comandos:
`git add .`
`git commit`
Introducir el siguiente mensaje de commit:
> FIX: Change graph type
> 
> It was necessary to change the type of graph from bart chart to pie chart.

`git push`
Se hará la pull request correspondiente al módulo de visualización pues esta issue se habrá tenido que desarrollar en una rama a parte.
Tras ser revisada por algún integrante se hará la pull request desde dicho módulo hasta develop, esta tendrá que ser revisada por 2 personas y por último una pull request a master que tendrá que ser revisada por una persona de cada grupo.



## Conclusiones y trabajo futuro
Trabajar en este propuesto nos ha permitido conocer de primera mano lo que supone integrarse con distintos equipos de desarrollo. Esto es algo que no habíamos hecho nunca y pese a que en un inicio no lo veíamos como algo demasiado complejo pues casi decidimos hacer un part de 4 grupos, nos hemos dado cuenta de que es más difícil de lo que pensábamos. Es evidente que hablábamos desde la ignorancia. Es cierto que en un inicio nos centramos en hacer las partes de las funcionalidades que fuesen individuales pero cuando llegó el momento de integrarse surgieron los problemas. No obstante, con el trascurso del proyecto esto se hizo más cotidiano y resolver conflictos era una tarea más fácil y rápida.
a continuación se presentan mejoras que pensamos que se pueden introducir en decide:
* **Pregunta de formato texto libre con algoritmo de clasificación de texto**: este módulo tendría que ser desarrollado por varias personas pues tendría la parte de introducir y manejar un nuevo tipo de votación además de su posterior post-procesado para clasificar las respuestas de texto.
* **Recogida y tratamiento de datos estadísticos provenientes de otras plataformas**: recoger datos estadísticos generados por ejemplo las encuestas de Telegram, y partir de estos datos crear estadísticas y mostrarlas en el dashboard.


