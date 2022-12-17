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
* Autenticación: Modulo encargado de la gestión del registro e inicio de sesión de los usuarios y votantes. Para ampliar la seguridad del sistema, se hace uso del criptosistema asimétrico de elGamal para la codificación de las contraseñas y el token de sesión de los consumidores.
* Censo: Se encarga de la gestión de grupos de personas con autorización a una votación concreta. 
* Votaciones: Se encarga de la creación y gestión de votaciones, así como sus correspondientes opciones y preguntas.
* Cabina de Votación: Se encarga de generar una interfaz amigable con los usuarios a la hora de votar, tratando de gestionar el proceso de la manera más sencilla posible.
* Almacenamiento de Votos: Se encarga de almacenar los votos ya cifrados en la base de datos.
* Recuento (MixNet): Es el encargado de la parte criptográfica de una votación. 
* Post-Procesado: Se encarga de traducir los resultados obtenidos tras los recuentos de las votaciones en información coherente y útil.
* Visualización de Resultados: Se encarga de mostrar la información tras el post-procesado de una manera gráfica y sencilla.


## Visión global del proceso de desarrollo

## Entorno de desarrollo

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro
