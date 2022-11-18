# decide-part-trebujena-2
* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración

## Miembros del equipo

* [Borrego Conde, Jaime](https://github.com/JaimeBorregoConde)
* [Campos Gil, Antonio](https://github.com/AntoCampos12)
* [Martínez Fernández, Gonzalo](https://github.com/gonmarfer2)
* [Moscoso Bernal, Jaime](https://github.com/jaimemosber)
* [Muñoz Pérez, Enrique](https://github.com/enrmp)
* [Sánchez Mayorga, Alejandro](https://github.com/alexsm01)

## Resumen de total de reuniones empleadas en el equipo

* Total de reuniones: TR
* Total de reuniones presenciales: TRP
* Total de reuniones virtuales: TRV
* Total de tiempo empleado en reuniones presenciales: TTRP
* Total de tiempo empleado en reuniones virtuales: TTRP

## Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes

### Acta 2022-01
* Asistentes:
    * Borrego Conde, Jaime
    * Campos Gil, Antonio
    * Martínez Fernández, Gonzalo
    * Moscoso Bernal, Jaime
    * Muñoz Pérez, Enrique
    * Sánchez Mayorga, Alejandro
* Resumen: Reunión para acordar los aspectos principales de resolución de conflictos en el equipo.
* Acuerdos tomados:
    * Acuerdo 2022-01-01: se establecen 5 categorías de conflictos, *Organizacionales*, *Personales*, *En el código*, *En Repositorio* y *De intereses*. Cada uno se categorizará según la gravedad de su naturaleza en *Leve*, *Medio* y *Grave*. Así mismo, cada nivel de gravedad repercutirá de maneras diferentes en las acciones tomadas.

### Acta 2022-02
* Asistentes:
    * Todo decide-part-trebujena-1
        * Botello Romero, Francisco
        * Cambrón Tocados, Vicente
        * Cavero López, Francisco Javier
        * Dominguez Garoz, Irene Xiang
        * García Fernández, Alejandro
        * García Marín, José Luis
    * Todo decide-part-trebujena-2 (nosotros)
        * Borrego Conde, Jaime
        * Campos Gil, Antonio
        * Martínez Fernández, Gonzalo
        * Moscoso Bernal, Jaime
        * Muñoz Pérez, Enrique
        * Sánchez Mayorga, Alejandro
    * Todo decide-part-trebujena-3
        * Conde Marrón, Ana
        * Espinosa Rodríguez, Mario
        * Ortiz Gutiérrez, José Carlos
        * Padilla Tabuenca, Manuel
        * Reyes López, Marta
        * Terroba Orozco, Javier
* Resumen: Reunión antes de la *milestone* 0 para acordar la metodología de trabajo que queremos llevar en conjunto como equipos de trabajo.
* Acuerdos tomados (relevantes para decide-part-trebujena-2):
    * Acuerdo 2022-02-01: Las extensiones que abordará el grupo serán *Censo* y *Diseño*.
    * Acuerdo 2022-02-02: Los estándares de código comunes al proyecto serán lo siguientes.
        * Nomenclatura en inglés.
        * Clases con PascalCase.
        * Variables en estilo snake_case, usando verbos en infinitivo o sustantivos.
        * Constantes con estilo SCREAMING_SNAKE_CASE.
        * Comentarios en español, no demasiados y dando preferencia al renombre y la refactorización para explicar mejor el código.
    * Acuerdo 2022-02-03: Política de nombramiento y etiquetado de *issue*. Deben seguir la estructura *feature-XX/Nombre*, donde XX es el número de la *issue* en GitHub.
    * Acuerdo 2022-02-04: Política de versionado. Se utiliza el versionado semántico, con el patrón X.Y.Z.
        * X: representa cambios mayores. La primera versión en la rama *main* será la 1.0.0.
        * Y: representa cambios menores, nuevas funcionalidades o parches mayores. Cada adición a la rama *develop* lo actualiza.
        * Z: representa correcciones de errores en la rama *main*.
        * Cuando una versión incrementa, las subversiones correspondientes se reinician (a 0).
    * Acuerdo 2022-02-05: Política de commits.
        * Por cada *feature* hacen falta 2 commit.
        * Se empleará el inglés y la siguiente plantilla:
        * ```
          <type>:<subject>
          
          <body>
          
          (<footer>)
          ```
    * Acuerdo 2022-02-06: Definición de hecho. Para finalizar una tarea, debe comprobarse con pruebas y mediante una política de *pair review*. Si el revisor considera necesaria una refactorización, debe reiniciarse el proceso de revisión.

### Acta 2022-03
* Asistentes:
    * decide-part-trebujena-1
        * Cavero López, Francisco Javier
        * García Fernández, Alejandro
    * decide-part-trebujena-2 (nosotros)
        * Borrego Conde, Jaime
        * Muñoz Pérez, Enrique
    * decide-part-trebujena-3
        * Conde Marrón, Ana
        * Reyes López, Marta
* Resumen: Reunión para acordar el orden de finalización de módulos para poder trabajar de forma simultánea y conseguir más eficacia.
* Acuerdos tomados:
    * Acuerdo 2022-03-01: Orden de finalización de módulos y actividades de cada módulo pendientes por grupo.

    * Acuerdo 2022-02-06: Definición de hecho. Para finalizar una tarea, debe comprobarse con pruebas y mediante una política de *pair review*. Si el revisor considera necesaria una refactorización, debe reiniciarse el proceso de revisión.

### Acta 2022-04
* Asistentes:
    * decide-part-trebujena-1
        * Botello Romero, Francisco
        * Cavero López, Francisco Javier
        * García Fernández, Alejandro
    * decide-part-trebujena-2 (nosotros)
        * Campos Gil, Antonio
        * Martínez Fernández, Gonzalo
    * decide-part-trebujena-3
        * Espinosa Rodríguez, Mario
        * Padilla Tabuenca, Manuel
        * Terroba Orozco, Javier
* Resumen: Reunión para acordar la metodología de integración continua para el proyecto.
* Acuerdos tomados:
    * Acuerdo 2022-04-01: Añadir {% load i8... %} y <!-- TRADUCCION --> en cada bloque de texto.
    * Acuerdo 2022-04-02: Cuando se acepte una PR a una rama de módulo, borrar todas las ramas que formaron parte de la PR.
    * Acuerdo 2022-04-03: Subir a diseño las páginas base, PR a traducción y luego ellos lo suben a develop. 
        * Luego traemos de develop a diseño y continuamos.
    * Acuerdo 2022-04-04: Integración continua:
        * Gonzalo se encarga de redactar un GitHub Actions: Creará 2 ramas, una para probar y otra para subir a develop.



### Acta 2022-05
* Asistentes:
    * Borrego Conde, Jaime
    * Campos Gil, Antonio
    * Martínez Fernández, Gonzalo
    * Moscoso Bernal, Jaime
    * Muñoz Pérez, Enrique
    * Sánchez Mayorga, Alejandro
* Resumen: Reunión para acordar el diseño y el flujo de navegación de Decide.
* Acuerdos tomados:
    * Acuerdo 2022-05-01: Decisiones de diseño para el módulo censo.
    * Acuerdo 2022-05-02: Subdivisión de las tareas de diseño en varias issues, con el formato feature-xxx/diseño-módulo-plantilla.
    * Acuerdo 2022-05-03: Una plantilla se dará por válida si cumple con el [documento de Usabilidad y Accesibilidad](https://drive.google.com/file/d/1B7i5IYsqYVSuLWeZT-kHjvY8evpjlMag/view?usp=sharing) definido.

