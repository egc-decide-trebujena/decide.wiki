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
| [Borrego Conde, Jaime](https://github.com/JaimeBorregoConde) | HH | CC | LoC | TT | II |<ul><li>Importaciones de censo (Excel)</li><li>Exportaciones de Censo (Excel)</li><li>Diseño para el módulo de dashboard</li></ul> |
| [Campos Gil, Antonio](https://github.com/AntoCampos12) | HH | CC | LoC | TT | II |  Descripción breve  |
| [Martínez Fernández, Gonzalo](https://github.com/gonmarfer2) | 46 | CC | LoC | 7 | 6 | <ul><li>Grupos en censos (modelo)</li><li>Workflows de GitHub Actions</li><li>Diseño a nivel de proceso</li><li>Diseño de página de inicio, login y registro</li></ul>|
| [Moscoso Bernal, Jaime](https://github.com/jaimemosber) | HH | CC | LoC | TT | II | Descripción breve |
| [Muñoz Pérez, Enrique](https://github.com/enrmp) | HH | CC | LoC | TT | II | Descripción breve |
| [Sánchez Mayorga, Alejandro](https://github.com/alexsm01) | HH | CC | LoC | TT | II | Descripción breve |
| **TOTAL** | | | | | | | |

## Integración con otros equipos

- [decide-art-trebujena-1](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-1): la integración se ha dado principalmente con nuestra aportación en Diseño, pues nos encargamos de reestructurar la interfaz gráfica de su módulo de Autenticación en cuanto a usabilidad y accesibilidad. A su vez, ellos se encargan de traducir nuestras interfaces. Por tanto, el proceso está bien definido:
    - Ellos hacen su funcionalidad (si la vista es de sus módulos)
    - Nosotros la rediseñamos para dejarla "bonita", pero sin entrar mucho en detalle
    - Ellos la traducen
    - Nosotros le damos los retoques finales y aseguramos accesibilidad y usabilidad
- [decide-part-trebujena-3](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-3): la integración con este equipo se da en el rediseño de su interfaz de Visualización para hacerla más accesible y usable.
     
     
## Resumen ejecutivo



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

## Entorno de desarrollo

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro
