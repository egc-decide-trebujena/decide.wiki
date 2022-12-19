## Introducción

En este documento se detallarán las diferentes metodologías a seguir por parte
de todos los miembros de los tres equipos durante la realización de las tareas.

## Contenido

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
3. Escribir el título en mayúsculas (&lt;subject&gt;) añadiendo siempre una de las palabras reservadas según la metodología Karma al comienzo del mismo (&lt;type&gt;). (Las mayúsculas son opcionales).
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