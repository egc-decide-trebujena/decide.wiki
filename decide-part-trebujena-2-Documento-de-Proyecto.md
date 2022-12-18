# decide-part-trebujena-2
* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo
| Miembro | Implicación |
|---------|:-----------:|
|Borrego Conde, Jaime|10|
|Campos Gil, Antonio|10|
|Martínez Fernández, Gonzalo|10|
|Moscoso Bernal, Jaime|10|
|Muñoz Pérez, Enrique|10|
|Sánchez Mayorga, Alejandro|10|

## Enlaces de interés
* [Repositorio de código](https://github.com/egc-decide-trebujena/decide)

# Documento de Proyecto
## Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| -- | :--: | :--: | :--: | :--: | :--: | -- |
| [Borrego Conde, Jaime](https://github.com/JaimeBorregoConde) | 65 | 43 | 1017 | 7 | 6 |<ul><li>Importaciones de censo (Excel)</li><li>Exportaciones de Censo (Excel)</li><li>Diseño para el módulo de dashboard</li></ul> |
| [Campos Gil, Antonio](https://github.com/AntoCampos12) | 63 | 22 | 490 | 6 | 6 |  <ul><li>Reutilización de censo y su vista en diseño</li><li>Vista de edición de perfil y añadido género</li><li>Vista de censo</li></ul>  |
| [Martínez Fernández, Gonzalo](https://github.com/gonmarfer2) | 70 | 78 | 734 | 9 | 10 | <ul><li>Grupos en censos (modelo)</li><li>Workflows de GitHub Actions</li><li>Diseño a nivel de proceso</li><li>Diseño de página de inicio, login y registro</li><li>Test de carga</li></ul>|
| [Moscoso Bernal, Jaime](https://github.com/jaimemosber) | 62 | 31 | 296 | 10 | 8 | <ul><li>Importaciones de censo (JSON)</li><li>Importaciones de censo (CSV)</li><li>Diseño para las vistas de importaciones de censo de CSV y JSON</li></ul> |
| [Muñoz Pérez, Enrique](https://github.com/enrmp) | 63 | 22 | 465 | 6 | 15 | <ul><li>Diseño de interfaz para visualizer</li><li>Diseño de interfaz para booth</li><li>Diseño de interfaz para crear censo</li><li>Diseño de mensajes para la creación de censo</li><li>Frontend dentro del módulo censo</li></ul> |
| [Sánchez Mayorga, Alejandro](https://github.com/alexsm01) | 62 | 17 | 378 | 8 | 8 | <ul><li>Diseño del navbar</li><li>Diseño de agrupar censo</li><li>Diseño detalles de censo</li><li>Diseño de mensajes para detalles de censo y agrupar censos</li></ul> |
| **TOTAL** |385|213|3380|46|53| | |

## Integración con otros equipos

- [decide-part-trebujena-1](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-1): la integración se ha dado principalmente con nuestra aportación en Diseño, pues nos encargamos de reestructurar la interfaz gráfica de su módulo de Autenticación en cuanto a usabilidad y accesibilidad. A su vez, ellos se encargan de traducir nuestras interfaces. Por tanto, el proceso está bien definido:
    - Ellos hacen su funcionalidad (si la vista es de sus módulos)
    - Nosotros la rediseñamos para dejarla "bonita", pero sin entrar mucho en detalle
    - Ellos la traducen
    - Nosotros le damos los retoques finales y aseguramos accesibilidad y usabilidad
- [decide-part-trebujena-3](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-3): la integración con este equipo se da en el rediseño de su interfaz de Visualización para hacerla más accesible y usable.
     
     
## Resumen ejecutivo

El presente documento del proyecto se ha realizado con el fin de sintetizar los aspectos más importantes que se han estudiado en la asignatura. Para ello, se abordará siguiendo los siguientes apartados:

* Descripción del sistema: En este punto se trata de describir el sistema de votación Decide, profundizando en los aspectos funcionales y arquitectónicos. Se describirán los componentes del sistema, y la relación de cada uno con los distintos subsistemas. Además, se listan detalladamente los cambios implementados en el proyecto.

* Visión global del proceso de desarrollo: En este apartado se explica el proceso de desarrollo llevado por el equipo. Se atienden los aspectos que han influido, así como las herramientas utilizadas. Además, se detalla el trato de la gestión de incidencias, la gestión del código fuente, la gestión de la integración continua, además de la gestión de pruebas.

* Entorno de desarrollo: En este punto se detalla el entorno de desarrollo y las herramientas utilizadas para realizar el proyecto. El framework sobre el que se construye el proyecto es Django en su versión 2.0, junto con la versión 3.8 de Python, y la versión de coverage 4.5.2 de PyPI. Además, se detallan las diferentes librerías que nos han otorgado las herramientas necesarias para implementar distintas funcionalidades del proyecto.

* Ejercicio de propuesta de cambio: En este apartado se presenta un ejercicio con una propuesta de cambio específica. Para ello, se han de explicar los pasos detalladamente, incluyendo los comandos y las herramientas necesarias para la realización de dicho cambio. Este cambio debe demostrar todos los aspectos del proceso de evolución y gestión de la configuración del proyecto.

* Conclusiones y trabajo futuro: En este apartado se exponen el resultado de las conclusiones obtenidas por el equipo de trabajo. Se destaca la importancia de aprender a trabajar con otros equipos en un mismo proyecto, debido a la necesidad de integrar las funcionalidades realizadas por los diferentes equipos así como gestionar las dependencias.

Además, se proponen como trabajo para el siguiente curso, ampliar la funcionalidad de exportar censo, permitir crear votaciones globales y que las votaciones puedan cerrarse autónomamente.


## Descripción del sistema

El proyecto decide-part-trebujena nace como respuesta a las limitaciones que posee el proyecto de [decide original](https://github.com/EGCETSII/decide). Esta aplicación web es un sistema de voto electrónico que permite, a través de un censo, gestionar y controlar distintas votaciones, así cómo extraer estadísticas de las mismas. Para la construcción de este proyecto, se ha subdividido en 8 módulos distintos, para favorecer una alta cohesión y un bajo acoplamiento. Estos subsistemas son:
* Autenticación: Modulo encargado de la gestión del registro e inicio de sesión de los usuarios y votantes.
* Censo: Se encarga de la gestión de grupos de personas con autorización a una votación concreta. 
* Votaciones: Se encarga de la creación y gestión de votaciones, así como sus correspondientes opciones y preguntas.
* Cabina de Votación: Se encarga de generar una interfaz amigable con los usuarios a la hora de votar, tratando de gestionar el proceso de la manera más sencilla posible.
* Almacenamiento de Votos: Se encarga de almacenar los votos ya cifrados en la base de datos.
* Recuento (MixNet): Es el encargado de la parte criptográfica de una votación. Para ampliar la seguridad del sistema, se hace uso del criptosistema asimétrico de elGamal para la codificación de las contraseñas y el token de sesión de los consumidores.
* Post-Procesado: Se encarga de traducir los resultados obtenidos tras los recuentos de las votaciones en información coherente y útil.
* Visualización de Resultados: Se encarga de mostrar la información tras el post-procesado de una manera gráfica y sencilla.

El flujo de información para un ciclo completo de la aplicación será el siguiente:
1. Para poder acceder a la aplicación, el usuario deberá autenticarse, por lo que actuará el módulo de autenticación que confirmará el acceso de dicho usuario.
2. Una vez autenticado, se deberá crear una votación. Para su creación, entrará en acción el módulo de Votación, que verá que el usuario está autenticado y permitirá la creación de la pregunta, las opciones y la votación.
3. Una vez creada la votación, esta requiere de un censo para poder votar. Para ello, se usará el subsistema censo que incluye todo lo necesario para su creación y relación con las distintas votaciones.
4. Con el censo creado, ya se puede iniciar la votación. Aquí entra el subsistema de cabina de votación, que permitirá a los usuarios tener una interfaz gráfica donde poder votar. Para cada votación, el submódulo MixNet encriptará el voto y a través del subsistema almacenamiento de Votos se almacenará en la base de datos.
5. Se cierra la votación.
6. Para hacer el recuento de votos, el subsistema MixNet aplicará un barajado de votos y se descifrarán para conseguir el anonimato de qué han seleccionado los usuarios. Una vez descifrados, el módulo de Post-procesado trabajará los datos para hacerlos coherentes y, a través de la Visualización de resultados se generá una interfaz gráfica donde observar los resultados obtenidos en la votación.

La aplicación está desarrollada en el framework Django 2.0, haciendo uso de la versión 3.8 de Python. Este framework hace uso del patrón arquitectónico modelo-vista-plantilla (MVT) para su funcionamiento:

* Modelo: El modelo va a actuar como la interfaz de tus datos, y el responsable de mantenerlos. Es la estructura lógica detrás de toda la aplicación y está representada por una base de datos. En decide-part-trebujena se utiliza Postgres, un sistema de gestión de bases de datos relacional orientado a objetos y de código abierto. La característica fundamental de Postgres es su control de concurrencia orientada a entornos de producción, pues agrega una imagen del estado de la base de datos a cada transacción permitiendo transacciones muy consistentes.

* Vista: la vista es el componente que se encarga de la presentación de la información al usuario. Se encarga de mostrar los datos que se le proporcionan por el modelo y de recoger la entrada del usuario. Si se está familiarizado con el patrón modelo-vista-controlador, Django lo rediseña fusionando las vitas y los controladores, por lo que ahora la vista contempla la lógica de negocio de la aplicación.

* Plantilla: la plantilla es un archivo que contiene la estructura de la interfaz de usuario de la aplicación. Se utiliza para separar la lógica de la aplicación de la presentación de la misma, lo que permite que diferentes vistas compartan la misma plantilla y solo cambien la información específica que se muestra. En decide-part-trebujena, se ha hecho uso del framework BootstrapVue para la construcción de plantillas responsivas y adaptables a los formatos contemplados en las nuevas tecnologías.

Como se comentó al inicio del apartado, este proyecto usa decide como base. Sin embargo, se han realizado una serie de cambios para ampliar el alcance del mismo, y tener un sistema mucho más completo en la mayoría de sus apartados. Este documento se centrará en aquellos cambios realizados por el subgrupo decide-part-trebujena-2:
* Importación y Exportación de Censos: Se ha añadido la capacidad de poder incluir y extraer la información acerca del censo contenido en la aplicación. Para ello, se ha hecho uso de la librería [django-import-export](https://github.com/django-import-export/django-import-export), que permite el uso de varios formatos para dicho proceso. Sin embargo, y como se verá en el apartado de diseño, se ha planteado el proyecto de manera que un usuario administrador pase lo menos posible por el panel de administración por defecto, lo que choca con el propósito de esta librería. Por tanto, también se han realizado importaciones de censo en formatos excel, csv y json de forma manual, haciendo uso de la librería pandas. En cuanto a la exportación, se ha incluido el formato excel como única salida.

* Grupos de Censos: Se ha añadido la posibilidad de agrupar los censos según un atributo grupo, lo que facilita el entendimiento de la tabla de censos así como ayudar en la búsqueda y filtrado de un censo específico. Además, se otorga la posibilidad de agrupar censos que no tienen un grupo, lo que favorece el orden dentro del sistema.
* Reutilización de Censos: Se otorga la posibilidad de reutilizar un censo ya establecido. Para ello, simplemente se debe saber la votación origen de ese censo y la votación a la que se quiere exportar.
* Diseño para el subsistema de Censos: Para el diseño de este subsistema, se han creado una página principal para censos, donde se podrá gestionar todas las funcionalidades de la misma. Si el usuario registrado es administrador, podrá:
   * Crear un Censo: Se ha modificado la vista para añadir el censo a partir del nombre de usuario, en vez de usar su id como ocurre en el panel de administración.
   * Detalles de Censo: Una tabla que muestra de una manera más visual los censos del sistema y permite gestionarlos (eliminar, reutilizar y agrupar).
   * Agrupar Censo: Es la vista para la funcionalidad explicada anteriormente. A través de una tabla con checkboxs, se permite la agrupación o separación de grupos de censos.
   * Reutilización de Censos: Permite a través de un formulario la funcionalidad de reutilización explicada anteriormente.
   * Importación y Exportación de Excel: Las importaciones se han realizado a través de un formulario de selección de documentos, mientras que las exportación se realizan a través de un botón.

* Diseño para el subsistema de Visualización de Resultados: De igual forma que en el apartado anterior, se ha creado una página principal para la gestión de la visualización de resultados. En esta página, si se tiene el rol de administración, se podrá acceder a las siguientes vistas:
   * Panel de Control Global: Es el panel que controla todos los resultados de la aplicación. Se ha realizado un diseño responsivo a través de tablas, y se ha hecho uso de bootstrap y vue para hacer un diseño más amigable al administrador. Recoge todos los datos extraídos y procesados por decide-part-trebujena-3.
   * Botón Descargar Estadísticas: Para descargar un documento con las estadísticas del panel global
   * Botón acceso al Bot de Telegram: Botón para acceder al bot de estadísticas creado por decide-part-trebujena-3

   En caso de que el usuario no sea administrador, tendrá acceso a la vista de paneles individuales, que ofrece una perspectiva muy visual de los datos para una votación concreta.
* Diseño para el subsistema Cabina de Votación: Se ha creado una vista para las votaciones de los usuarios, cuyo diseño case con lo planteado en el resto del sistema y que permita los distintos tipos de votaciones elaboradas por decide-part-trebujena-3. 
* Diseño para el subsistema Autenticación: Se ha trabajado conjuntamente con decide-part-trebujena-1 para el diseño del inicio de sesión, del registro y del perfil de un usuario. Se ha realizado a través de formularios haciendo uso de la librería Bootstrap y sus iconos. Permite un uso mucho más rápido y amigable con un usuario desconocedor de decide, sustituyendo su login genérico por uno mucho más apropiado con el proyecto planteado. Además, se ha creado una página principal para la aplicación, que permita acceder a las distintas funcionalidades del sistema sin tener que pasar por el panel de administración. 


* Actions para Github: Se ha modificado el workflow original de decide, para que solo se active cuando se hace un push a la rama develop, ya que es la rama donde confluyen los cambios, además de que, por la organización pactada entre los distintos part de decide-trebujena, es la rama que sirve como muro de contención para llegar a main. Se ha actualizado la versión de Postgresql a la 14.5, se han actualizado las versiones usadas en los steps (checkout y setup-python), ya que las usadas en la versión original tienen avisos de ser deprecadas. También se realiza el makemigrations. Adicionalmente, se ha creado un nuevo workflow para las releases que se activará para cada push con etiqueta, que reutiliza el workflow anterior para comprobar que pases todos los test y, si todo funciona correctamente, se construye una release de GitHub con la etiqueta indicada. Por conveniencia, solo se harán push con etiqueta a la rama main o develop.

## Visión global del proceso de desarrollo

El proceso de desarrollo del equipo se explicará atendiendo a diferentes aspectos que han influido sobre el mismo y las herramientas que se han empleado. En primer lugar, se tratará la gestión de incidencias, es decir, cómo se transmite un problema para solucionarlo. Posteriormente, se explicará la manera en la que el equipo gestiona el código, así como la forma de integrar, de forma continua, los cambios realizados. A continuación, se ofrecerá información acerca de la gestión de las pruebas y, finalmente, se incluye un ejemplo de cambio sobre el proyecto.

### Incidencias

Las incidencias del proyecto se han gestionado de dos formas. Por un lado, con las denominadas "incidencias de registro" y por otro, con las "incidencias de tablero".

Las incidencias de registro son peticiones externas que realizan otros grupos sobre el trabajo propio, bien para añadir funcionalidades, bien para corregir errores o cualquier otro motivo. El registro es un documento alojado en la [wiki del repositorio](https://github.com/egc-decide-trebujena/decide/wiki/decide-part-trebujena-2-registro-de-incidencias) del proyecto, y cada grupo posee uno. Una entrada de dicho registro está formada por los siguientes atributos:
* **id**: sigue el patrón ```R-xxx```, comenzando en 000.
* **Descripción**: se detalla la incidencia de manera concisa para que no pueda llevar a confusión.
* **Módulo**: en decide-trebujena se completan _issues_ asignadas cada una a su módulo correspondiente, tales como el módulo de diseño, el módulo de censo, el módulo de post-procesado…
* **Grupo solicitante**
* **Fecha de creación**
* **Urgencia**: baja, media o alta.
* **Estado**: abierto, en desarrollo, cerrado.

El equipo de trabajo, periódicamente, revisa este registro, y al advertir una incidencia nueva, la marca como "en desarrollo" y se traslada al tablero de incidencias. Cuando se solventa, la entrada del registro se marca como "cerrado". Por otro lado se encuentran las incidencias de tablero, que como se ha mencionado, surgen de peticiones externas, aunque también surgen de tareas propuestas internamente. Estas incidencias de tablero o _issues_ se alojan en un proyecto de GitHub, y cada incidencia posee los siguientes atributos:
* **Título**: sigue el formato ```feature-#issue/<módulo>-<descripción>```
* **Descripción**: detalle de la incidencia a resolver.
* **Asignados**: quién o quiénes se encargan de la incidencia.
* **Etiquetas**: ofrecen mayor detalle sobre la tarea que se está realizando, gracias a las etiquetas se permite diferenciar entre issues que traten sobre:
    * Mejoras en la aplicación
    * Solución de bugs
    * Documentación
    * Corrección de código duplicado
    * Test
    * O en caso de necesitar ayuda de otros miembros del grupo existe una etiqueta
* **Estado**: columna del tablero.
* **Prioridad**: urgente, alta, media, baja.
* **Tamaño** (opcional): extragrande, grande, mediana, pequeña, diminuta.

Cuando una incidencia de tablero se crea, se coloca en la columna "New". Una vez se asigna a una persona, la incidencia se desplaza a la columna "Backlog", donde espera hasta que el encargado piense que la puede comenzar en un futuro cercano. Entonces, la incidencia se mueve a la columna "Ready", y una vez se dedica a ella, se recoloca en "In Progress". Cuando la persona encargada piense que está la incidencia resuelta, generalmente se mueve la incidencia a la columna "In review" abre una _pull request_ y espera a que sea aprobada por un revisor. Finalmente, una vez la _pull request_ se haya fusionado con la rama adecuada, la incidencia se cierra y se coloca en la columna "Done".

### Gestión del código fuente

Todo el código fuente del proyecto se ha almacenado en un repositorio de GitHub. Para poder organizar mejor el trabajo, se definió junto a los otros grupos del proyecto una metodología para gestionar las ramas. En total, se han definido seis tipos de ramas, descritas a continuación:
* **main**: rama principal, guarda la última versión probada y ejecutable lista para producción.
* **develop**: rama que guarda las funcionalidades de los módulos que han sido completadas y probadas a través de pruebas.
* **module/<nombre>**: a raíz de la rama develop se crean módulos que agrupan las funcionalidades relacionadas, como “module/censo” o “module/diseño”.
* **feature/#issue**: estas ramas cuelgan de las ramas de módulo. Se usan para desarrollar las funcionalidades de forma atómica.
* **hotfix**: rama para corregir bugs en producción.
* **milestone/x**: rama temporal para mostrar el avance del proyecto sin preocuparse de las pruebas ni de que las funcionalidades estén totalmente terminadas.

La gestión de las ramas en sí se centra en las normas a la hora de combinar cambios sobre la aplicación. Se resumen en cuatro reglas, enumeradas a continuación:
1. Las ramas _feature_ se pueden fusionar con la rama de su _módulo_ correspondiente a través de una _pull request_ una vez se considere terminada. Un miembro que no haya participado en ella debe revisar y aprobar la 
2. Las ramas de _módulo_ se pueden fusionar con con _milestone_ en el caso del segundo milestone y con _develop_ para el tercero a través de una _pull request_, que debe ser aceptada por dos personas revisoras, del propio grupo o 
3. Las ramas _miletone_ se vuelcan a los módulos para seguir en el siguiente 
4. La rama _develop_ se fusiona con _main_ a través de una pull request revisada por un miembro de cada grupo del proyecto.

Por otra parte, la gestión de versiones es sencilla. Se emplea el formato `vX.Y.Z`, donde `X` aumenta con cada _push_ a la rama _main_, `Y` aumenta con cada _push_ a _develop_ y `Z` aumenta con cada _push_ a _develop_ que solo corrija errores o contenga cambios menores. La versión inicial es de _develop_ y se considera la `v0.1.0`.

El último aspecto de la gestión del código fuente son los ficheros ignorados, que en el caso de este proyecto son, de manera general, los ficheros de configuración local, las carpetas de migraciones y los ficheros de configuración del entorno de desarrollo, pues son personales y subirlos al repositorio podría generar conflictos innecesarios.

### Pruebas

Una funcionalidad se desarrolla en la rama feature correspondiente. Cuando se da por finalizada, debe pedirse una pull request hacia su respectivo módulo, pero para que ese módulo pueda integrar los cambios en la rama develop, la funcionalidad debe estar probada. Por tanto, se han desarrollado ciertas técnicas para realizar pruebas sobre el código. Las principales, han sido:
* Test basados en maximizar la **cobertura** de código.
* Test basados en **errores conocidos**, es decir, definir test con base en los errores que han surgido al probar manualmente la aplicación.
* Test **CRUD**: conjunto de pruebas que siguen la estructura "Creación, Actualización y Eliminación", probando las operaciones básicas sobre un modelo.

Las pruebas realizadas se han desarrollado a través del framework de Django en el caso de las pruebas unitarias y de modelo. Para las pruebas de vistas, se ha empleado Selenium, y para las de carga, se ha utilizado Locust. Excepto esta última, todos las pruebas están incluidas en el ciclo de integración continua del proyecto.

### Integración continua

Ejecutar las pruebas manualmente cada vez que se realizan cambios es tedioso, sobre todo en las ramas más conflictivas. Por tanto, en el proyecto se han definido ciertos procesos de integración continua. Cuando se actualiza la rama _develop_ a través de un _push_, es decir, cuando una funcionalidad está completada y probada, se activa un _workflow_ de GitHub Actions, que despliega el proyecto, lo construye y ejecuta tanto las pruebas como un análisis estático sobre el código gracias a la herramienta Codacy. Este proceso permite realizar las pruebas mientras se sigue trabajando, y analizar si el código presenta problemas potenciales.

Así mismo, en consenso con el resto de grupos, se ha definido una práctica que consiste en subir las  etiquetas de versionado solo a las ramas _develop_ y _main_, lo que desencadena la ejecución de un segundo _workflow_, el cual recicla el proceso del primero, y en caso de no tener fallos, genera una release para el proyecto con dicha versión.

### Ejemplo de implementación de un cambio

En resumen, el proceso de desarrollo del equipo puede resumirse en el siguiente diagrama:
![diagrama de proceso](https://user-images.githubusercontent.com/80269999/208306332-9f54d634-5224-4731-a117-0b77f030044b.png)

Por ejemplo, supóngase que se se desea modificar el modelo de los censos para añadir un atributo nuevo. En ese caso, el desarrollador encargado de la incidencia (número 123) crearía una rama `feature/123` a partir de la rama `module/censo`, pues el cambio afecta a ese sistema concreto. Una vez se ha completado el problema, se suben los cambios locales a la rama de _feature_, y se abre una _pull request_ hacia module/censo, en la que el desarrollador asigna a un compañero que no haya participado en la incidencia. 

Mientras tanto, el mismo desarrollador diseña y crea las pruebas adecuadas para el cambio. En este caso, por ejemplo, podrían realizarse pruebas unitarias sobre el modelo, y a lo mejor, si se diera el caso, actualizar otras pruebas. Tras ello, bien se puede abrir una nueva _pull request_ o se actualiza la que estaba pendiente.

Cuando el módulo contiene los cambios probados, se abre otra _pull request_, esta vez hacia la rama _develop_. La petición debe ser aprobada por un par de miembros, que pueden ser del mismo grupo o de otro grupo del proyecto. Cuando esto sucede, se activa el _workflow_ general, para comprobar que los cambios no presentan taras.

Con los cambios en _develop_, el desarrollador u otro miembro encargado sube una etiqueta con la nueva versión del proyecto, que desencadena el segundo _workflow_. Si termina satisfactoriamente, se genera automáticamente una nueva release del proyecto. Por último, los cambios llegarán a la rama _main_, es decir, a producción, cuando los tres grupos del proyecto consideren que la rama develop está preparada y contiene las funcionalidades planificadas.

## Entorno de desarrollo

Decide-part-trebujena sigue en cierta medida los pasos de su predecesora e intenta por tanto, ser fiel en la mayoría de versiones que se utilizaban anteriormente y que si no daban problemas, no han sido reemplazadas. 
El framework sobre el que se construye el resto de la aplicación,Django, concretamente en su versión 2.0 junto con la versión 3.8 de python y la versión de coverage 4.5.2 de PyPI, que permite medir la líneas cubiertas por tests a partir de una ejecución de los mismos.

Sin embargo han existido cambios en decide-part-trebujena que han requerido de modificar versiones o de instalar nuevos paquetes. 
Una de las funcionalidades que incluye decide-part-trebujena es la posibilidad de poder importar y exportar tus censos a diversos formatos, para ello se requiere de dos librerías, numpy (última versión) y panda (versión 1.5.1) para la lectura y manejo de los diversos archivos generados. Además debido a esta funcionalidad se inlcuyeron otras librerias como XlsxWriter con versión 3.0.3 o django-import-export con versión 2.1.
  
Otra de las posibilidades que ofrece la nueva versión de este sistema de votación web es la posibilidad de descargar el 'dashboard', las estadísticas de las distintas votaciones, en PDF, para ello fue necesario weasyprint, con versión 57.1. 
Selenium es una herramientas de prueba del software que te permite acceder a los distintos elementos de una vista para así realizar pruebas más completas, en decide-part-trebujena se modificó la versión de selenium a la 3.141.0 pues sino daba problemas de versión con el resto de librerías instaladas, el equipo encargado de la autenticación  implementó además el inicio de sesión con cuentas en aplicaciones externas y para eso requirió de django-allauth con versión 0.51.0 y de django-rest-auth versión 0.9.5.
Para finalizar decide-part-trebujena no solo permite acceder a estadísticas en PDF o por la aplicación sino que puedes pedir a un bot de telegram que te de dicha información, esto requiere de un python-telegram-bot el cuál corre en la última versión disponible.

Toda esta información se ha obtenido del 'requirements.txt' archivo que recoge todas las librerias y herramientas necesarias para que funcione correctamente la aplicación pero no es la única forma de instalar programas que se tiene en decide-part-trebujena, las librerias de diseño de bootstrap se instalan a partir de scripts que descargan la información desde un enlace web. En la parte de diseño se modificaron dichos enlaces añadiendo 'bootstrap-icons' que permite la adición de emoticonos como estrellas, corazones... y la modificación de las versiones de bootstrap y de bootstrap vue, bootstrap vue se cambió de la última versión a la 2.23.1 pues sino daba problemas y la versión de vue de la 2.7.10 a la 2.6 y finalmente se añadió la librería de js de bootstrap sin vue para poder tener animaciones en pantalla, cuya versión 
es la 5.0.2.

Se han comentado los distintos aspectos técnicos de nuestra aplicación, el siguiente paso es lanzarla, pero si quieres hacerlo localmente quizás vendría bien realizar una pequeña guía paso a paso de los distintos pasos a realizar:
* El primer paso será traerte una imagen local del repositorio de github con git clone https://github.com/egc-decide-trebujena/decide.git,
si dispones ya de una imagen de la aplicación pues te has descargado el comprimido de la release que se encuentra en el repositorio con descomprimirlo te será suficiente.
* El siguiente paso será colocarte en la carpeta de docker, allí encontrarás los Dockerfiles que te permitirán lanzar la aplicación como un contenedor. Para ello solo requerirá de necesitar el siguiente comando: docker compose up.
Con este comando si accedes a localhost:8000/ deberías observar la pantalla de inicio de decide-part-trebujena.
* Además de Docker podemos lanzar la aplicación a partir de una máquina virtual, para ello se utilizará el gestor Vagrant. Solo deberás colocarte en la carpeta donde se halla el VagrantFile que contiene los comandos y características necesarias para inicializar correctamente nuestra máquina virtual, una vez aquí realizando el comando vagrant up, si accede a localhost:8000/ deberías observar la aplicación de decide-part-trebujena.

En decide-part-trebujena se ha buscado la mayor unicidad por parte del grupo, se consideró que tener distintar versiones de los paquetes y programas instalados podría provocar inconsistencias a la hora de integrar la aplicación. Por ello todos los miembros del equipo mantienen el entorno descrito anteriormente.

Quizás la mayor diferencia radica en el editor de código usado, entre los que se diferencian Visual Studio Code, IntelliJ o Eclipse. Al no subir los archivos de configuración al repositorio no se generaron conflictos por lo que se permitió la libre elección a cada miembro.

## Ejercicio de propuesta de cambio

En nuestro caso se propone una mejora en la distribución de las vistas, es decir, poder crear una visita guiada la primera vez que se entra en decide. Al entrar en decide por primera vez, puede ser complejo entender el funcionamiento de la aplicación, por ello, proponemos crear un pequeño tutorial para mostrar cada uno de los pasos.

Para poder realizar esta propuesta, será necesario realizarla principalmente en javascript, usando modales y tooltips que nos permitan señalar cada una de las opciones disponibles.

Será necesario añadir un script en cada una de las templates, en las cuales, se activará el código del javascript al entrar por primera vez. Un ejemplo sería el siguiente:

![](https://cdn.discordapp.com/attachments/897421047807242260/1054109414279352400/decide.png)

Probablemente, este cambio no afecte a los test actuales, pero sería conveniente añadir nuevos test que prueben que estos modales solo aparezcan cuando el usuario entre por primera vez. Para que no vuelvan a aparecer los modales, habría que añadir una cookie en el navegador, como inconveniente, cuando se elimine la cookie, volverán a aparecer los modales la primera vez que el usuario entre a decide.

## Conclusiones y trabajo futuro

Tras haber cursado la asignatura, el haber realizado este proyecto nos ha enseñado cómo se trabajaría en un proyecto real. El aspecto más importante de ello ha sido aprender a integrarnos con otros equipos que estuviesen trabajando en el mismo proyecto, lo que suponía que para algunos incrementos funcionales que estaban implementando un equipo, podrían requerir la funcionalidad de otro equipo del proyecto, ya que cada uno de estos equipos estaba centrado en un módulo del proyecto Decide. 
A pesar de la inexperiencia que teníamos en ese aspecto los integrantes del grupo, la debida cooperación de los diferentes equipos permitió poder trabajar con la suficiente fluidez una vez aprendimos a gestionar las integraciones.
Como mejoras para el futuro se propone:

* Ampliar la funcionalidad de exportación de censos: Se propone que en el módulo de diseño de censos, se implemente la funcionalidad de poder exportar censos a archivos .json y a archivos .csv, de manera parecida a la funcionalidad ya implementada de exportar censos a un archivo Excel.
* Votaciones autónomas: Se propone que una vez todo el censo haya votado en una votación, la votación se cierre de manera autónoma sin que un administrador tenga que cerrarla manualmente.
* Votaciones globales: Se propone que exista la posibilidad de que se pueda crear una votación en la que no tenga por qué tener un censo cerrado, existiendo la posibilidad de que cualquier persona pueda participar en la votación.
