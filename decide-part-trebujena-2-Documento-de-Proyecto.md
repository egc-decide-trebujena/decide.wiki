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

- [decide-part-trebujena-1](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-1): 
     -Este grupo se ha encargado de hacer la parte de autenticación con social accounts y otros métodos. Por ello esto se ha tenido que integrar con el resto de equipos pues en sus inicios de sesión se tendrían que generar tokens necesarios para acceder a las vistas de administrados.
     -Este equipo también se ha ocupado de traducir decide y debido a que se han generado nuevas vistas para dashboard la integración fue necesaria para que estas vistas también estuviesen disponibles en más idiomas.
    -Dado que este grupo manejaba los usuarios de la página la incidencia de crear un campo género fue redirigida a ellos para que fuese posible hacer cálculos de paridad.
- [decide-part-trebujena-2](https://github.com/orgs/egc-decide-trebujena/teams/decide-part-trebujena-2): este equipo se ocupará del diseño de las vistas y la importación de censos.
    -En lo que se refiere a las vistas todas las creadas tuvieron que ser modificadas por diseño para que cumpliese los principios de usabilidad y accesibilidad.
     
     
## Resumen ejecutivo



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

El proyecto decide-part-trebujena nace como respuesta a las limitaciones que posee el proyecto de [decide original](https://github.com/EGCETSII/decide). Esta aplicación web es un sistema de voto electrónico que permite, a través de un censo, gestionar y controlar distintas votaciones, así cómo extraer estadísticas básicas de las mismas. Para la construcción de este proyecto, se ha subdividido en 8 módulos distintos, para favorecer una alta cohesión y un bajo acoplamiento. Estos subsistemas son:
* Autenticación: Modulo encargado de la gestión del registro e inicio de sesión de los usuarios y votantes.
* Censo: Se encarga de la gestión de grupos de personas con autorización a una votación concreta. 
* Votaciones: Se encarga de la creación y gestión de votaciones, así como sus correspondientes opciones y preguntas.
 haciendo uso de la

* Plantilla: la plantilla es un archivo que contiene la estructura de la interfaz de usuario de la aplicación. Se utiliza para separar la lógica de la aplicación de la presentación de la misma, lo que permite que diferentes vistas compartan la misma plantilla y solo cambien la información específica que se muestra. En decide-part-trebujena, se ha hecho uso del framework BootstrapVue para la construcción de plantillas responsivas y adaptables a los formatos contemplados en las nuevas tecnologías.


## Entorno de desarrollo

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro
