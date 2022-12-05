El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Montagut Osuna, Andreu](https://github.com/andmonosu) | 55 | XX | YY | ZZ | II | Descripción breve 
[Monedero Martín, Alberto](https://github.com/albertjcuac) | 54 | XX | YY | ZZ | II | Descripción breve 
[Pérez Rodríguez, José](https://github.com/josperrod9) | 58 | XX | YY | ZZ | II | Importación de censo desde LDAP y desde archivo .xlsx. Implementación de tests para probar estas funcionalidades. 
[Benítez Oliva, Pablo](https://github.com/Bamtop) | 52 | XX | YY | ZZ | II | Descripción breve 
[Rey Carmona, Mario](https://github.com/mariorey) | 54 | XX | YY | ZZ | II | Descripción breve 
[Giráldez Álvarez, Pablo](https://github.com/pabgiralv) | 52 | XX | YY | ZZ | II | Importación de censo desde LDAP y desde archivo .xlsx. Implementación de tests para probar estas funcionalidades. 

**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [decide-part-utrera-1](https://github.com/Decide-Part-Utrera/decide-part-utrera-1): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Visualización. 
* [decide-part-utrera-2](https://github.com/Decide-Part-Utrera/decide-part-utrera-2): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Censo. 
* [decide-part-utrera-3](https://github.com/Decide-Part-Utrera/decide-part-utrera-3): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Post-procesado. 

## Resumen ejecutivo (800 palabras aproximadamente)
Se han realizado los siguientes incrementos de funcionalidades en el módulo de Censo:
  **Exportación de Censo:** Se ha desarrollado una nueva funcionalidad que permite realizar exportaciones completas de censos o censos filtrados por diferentes parametros.Esto nos permite obtener en un archivo datos relevantes de los censos existentes, además de permitir diferente tipos de formatos para realizar la exportación.Esta funcionalidad fue abordada por los compañeros Alberto Monedero Martín y Pablo Benítez Oliva.
  **Reutilización de Censo:** Se ha desarrollado una nueva funcionalidad que permite usar de nuevo el censo de una votación en otra. Esta funcionalidad fue abordada por los compañeros Alberto Monedero Martín y Pablo Benítez Oliva.
  Front-end de administración 
  **Importación de censo mediante archivo Excel:** se ha implementado un sistema para poder importar nuevos censos en la aplicación. La importación se debe realizar usando un archivo en formato .xlsx, el cual puede contener uno o varios censos. El archivo de tiene que seguir un formato que viene explicado en la página para subir el archivo. Para que se pueda añadir un censo nuevo, el votante y la votación correspondiente, tienen que existir previamente. Tanto la funcionalidad como las pruebas han sido desarrolladas por José Rodríguez y Pablo Giráldez.
  **Importación de censo mediante LDAP:** se ha desarrollado también un sistema para importar usando el protocolo LDAP. Dicha funcionalidad cuenta con su propia página, en la que habría que elegir la votación deseada y especificar los datos correctos del servidor LDAP. Tanto la funcionalidad como las pruebas han sido desarrolladas por José Rodríguez y Pablo Giráldez.
  **Front-end de administración de censo:** en este incremento funcional, se ha implementado un front-end desde el cual podemos ver todos las entidades censo de la aplicación. Además se han creado dos vistas adicionales, la primera nos permite ver un listado de todas las votaciones y nos proporciona información acerca de su estado (en progreso o finalizada), la otra vista nos permite ver todos los usuarios que tienen permitido votar en una votación (vista de detalles de una votación). También, en la última vista nos podemos encontrar una serie de botones que nos permiten acceder a las funcionalidades mencionadas anteriormente y dos botones que nos van a permitir añadir votantes a una votación o eliminar votantes de la votación. Por último, se ha implementado una vista desde la que se nos permite registrarnos y otra vista que nos permite iniciar sesión si ya tenemos una cuenta creada en la aplicación, si deseamos entrar a las vistas que se han implementado o a las visas de las demás funcionalidades, podemos acceder a ellas a través de la barra de navegación que podemos encontrar en la parte superior de la página web. Este incremento funcional ha sido desarrollado por Andreu Montagut Osuna y Mario Rey Carmona. 


## Descripción del sistema (1.500 palabras aproximadamente)
En el Decide base que se nos proporciona se han realizado varios incrementos funcionales por parte de los componentes del grupo de trabajo Decide-Part-Utrera-2 que se describirán a continuación:

### Exportación de censo en varios formatos:
Para explicar la implementación de este incremento funcional lo dividiremos en dos partes, una primera en la que se realizó la exportación de censo mediante el panel de administración de Django y una segunda parte en la que se realizò la exportación de censo mediante URL y usando interfaces tambien desarrolladas por el equipo para que se realizara la exportación de manera mucho mas natural, facil e intuitiva.
Para realizar esta iteración funcional, se ha utilizado la librería para Django django-import-export. Algo importante que tener en cuenta, que nos pasó al usar esta libreria es que si instalas esta librería con la ultima version puede ser que te modifique las versiones de otras librerias o dependencias del proyecto como por ejemplo "tablib". En nuestro caso para que nos funcionara todo correctamente usamos la version 2.0.1 de la versión de django-import-export.

Primera parte:
  Exportación de Censo en Panel de Administración.
  Lo primero que se realizo fue una nueva clase llamada CensusResource que se encuentra en el archivod e admin.py, que es una clase requerida por la libreria de import-export que se necesita para poder realizar cualquier operación de importación o de exportación de datos. Tras esto, en la clase de CensusAdmin se modificó los parametros de entrada añadiendo un nuevo parametro llamado ImportExportModelAdmin que simplemente funciona como una extensión del modelo de administrador de Django base y dentro de esta clase se añadio un nuevo atributo, "resource_class" que contiene la clase de CensusResource comentada anteriormente.
  Simplemente con estas modificaciones en el codigo al ir al panel de administración de Django pulsar dentro de la clase Census y dentro de esta en Census, arriba a la derecha te aparecerá un botón que te redirige a una nueva página en la que te permite importar/exportar eligiendo el formato deseado, destacando algunos como (csv,json,xls).

Segunda parte:
Para la exportación del censo, se han implementado 3 funcionalidades distintas, a las cuales se puede acceder, bien mediante la url, enviando los parámetos necesarios para su funcionamiento por la misma, o bien mediante una interfaz.El desarrollo de esta funciones se encuentran en el archivo view.py del modulo de censo. Las funcionalidades son las siguientes:

  Exportación de todos los censos (export(request,format)): Esta funcionalidad, devuelve en el formato elegido (csv, xls o json), la información de todos los censos de la aplicación. Para acceder a esta funcionalidad a partir de la URL se debe utilizar: "census/export/<format>/".
  Un ejemplo del uso de esta funcionalidad mediante url sería: "census/export/csv" al introducir dicha URL y pulsar Enter se te descargara automaticamente un archivo con extensión .csv con el nombre de census completo.
  
  Exportación de todos los censos de un votante (exportByVoter(request, format, voter_id)): Esta funcionalidad, devuelve en el formato elegido (csv, xls o json), la información de todos los censos en los que aparece un votante concreto. Para acceder a esta funcionalidad a partir de la URL se debe utilizar: "census/exportbyVoter/<int:voter_id>/<format>/".
  Un ejemplo del uso de esta funcionalidad mediante url sería: "census/exportbyVoter/1/xls" al introducir dicha URL y pulsar Enter se te descargara automaticamente un archivo con extensión .xls (excel) con el nombre de census que contiene los censos filtrados por el votante 1.
  
  Exportación de todos los censos de una votación (exportByVoting(request, format, voting_id)): Esta funcionalidad, devuelve en el formato elegido (csv, xls o json), la información de todos los censos pertenecientes a una votación concreta. Para acceder a esta funcionalidad a partir de la URL se debe utilizar: "census/exportbyVoting/<int:voting_id>/<format>/".
   Un ejemplo del uso de esta funcionalidad mediante url sería: "census/exportbyVoting/1/json" al introducir dicha URL y pulsar Enter se te descargara automaticamente un archivo con extensión .json con el nombre de census que contiene los censos filtrados por la votación 1.
  
  Todas las funcionalidades también pueden utilizarse a través de la interfaz de la aplicación, y los botones para acceder a ellas se encuentran en la barra de navegación de la página de votaciones (se puede acceder mediante la URL "census/voting").
  

 
### Reutilización censo:

Esta funcionalidad, nos permite seleccionar una votación con censo y una votación nueva que todavía no tenga censo, para reutilizar el censo de la primera en la segunda, lo cual agiliza la realización de votaciones cuyos votantes coincidan.
Para la reutilización del censo, al igual que en la exportación, se puede acceder de dos maneras posibles:
  Uso por URL: Para utilizar esta funcionalidad a través de la url, se debe utilizar: "reuse/<int:old_voting>/<int:new_voting>/"
  Por ejemplo, "reuse/1/2/", reutilizaría el censo de la votación con id 1 para la votación con id 2. Si el resultado de la petición es positiva, te aparecera en pantalla una frase indicando el exito de la petición.
  
  Mediante interfaz: Para poder usar esta funcionalidad mediante interfaz deberás ir a la url "census/voting" y en la barra de navegación que se encuentra en la parte superior encontrara un apartado que pone "Reutilización de Censo", tras pulsar, te redirige a una interfaz en la que seleccionando la id de una votación (votación antigua) que contiene votantes y una nueva votación que no contiene votantes, usará los votantes de la "votación antigua" para crear el censo de la "votación nueva".






### Importación de Censo mediante LDAP
Para poder llevar a cabo la funcionalidad de importar mediante LDAP, se han creado dos métodos en la clase llamada ldapFunctions.py. A continuación se explican ambos métodos:
 * **ldapConnection:** este método sirve para establecer la conexión con el servidor LDAP, para ello recibe 3 parámetros: la URL del servidor LDAP que contiene al puerto en uso, el nombre de usuario del servidor LDAP y la contraseña de este.
 * **ldapGroups:** este método utilizará el método creado anteriormente para realizar la conexión con el servidor LDAP y sirve para acceder a la rama correspondiente del LDAP para obtener todos los usuarios que están dentro de la rama especificada. Este método contiene los tres mismos parámetros que el método anterior y otro parámetro que es la rama o branch sobre la que se van a buscar usuarios. 

Para poder acceder a esta funcionalidad, se hará mediante un formulario contenido en la clase forms.py, el cual contendrá todos los parámetros descritos previamente. Para ello existe un archivo HTML en la carpeta 'templates', en el que se contiene esta vista y que está también contenido en la clase urls.py.  

Dentro de views.py tenemos el método 'importCensusFromLdapVotacion' que nos permite validar estos datos y manejar cualquier posible excepción que se pueda producir. Lo primero es comprobar que el usuario logueado es staff y que se hace un POST, en caso contrario, se redirije al formulario para que se rellenen los datos. A continuación se comprueban los datos que se han introducido en el formulario y se comprueban que los usuarios de la rama existen, en caso contrario o de que haya algún problema con los datos introducidos, se maneja la excepción. 
También se comprueba si los usuarios de la rama, ya están contenidos en dicha votación, en cuyo caso, se maneja esta excepción y se informa de que dicho usuario ya pertenece a la votación.

En esta funcionalidad, es necesario que los miembros cuyo censo se quiera importar, existan previamente en el sistema. Para poder comprobar este sistema, habría que introducir los siguientes datos:
 * URL del servidor LDAP: ldap.forumsys.com:389
 * Nombre de usuario del servidor LDAP: cn=read-only-admin,dc=example,dc=com
 * Rama del servidor LDAP: ou=mathematicians,dc=example,dc=com
 * Contraseña del usuario: password


### Importación de Censo mediante Excel
  Esta funcionalidad consiste en poder importar uno o varios censos mediante un archivo en formato xlsx. En la misma página para importar desde Excel, se dan instrucciones sobre el formato que debe seguir este mismo archivo. Este archivo tiene que estar estructurado en dos columnas, la primera debe ser el voting_id y la segunda debe ser el voter_id. Para que este método funcione correctamente, tanto votación como votante deben existir previamente. 

  Para esta funcionalidad se utilizan dos métodos contenidos en la clase views.py, el primero, llamado 'importar()', para realizar la importación y el segundo, llamado 'validate_dataset()' para comprobar que el archivo Excel subido tiene la estructura necesaria y que los votantes y las votaciones existen previamente en la base de datos.

  El método importar(), lo primero que hace es comprobar el usuario logueado es staff y luego comprobar que se hace un POST, en caso contrario devuelve al formulario nuevamente. Dentro del método se manejan varias excepciones y se hace uso del método validate_dataset() para ver si el archivo cumple con la estructura necesaria, en caso contrario, devuelve un mensaje de error.




### Front-end de administración de censo
Se han implementado diferentes vistas que se pueden usar tanto como administrado y como usuario, aunque hay ciertas funcionalidades de las vistas a las que solo puedes acceder si tienes permisos de administrador. Para la implementación de las vistas se han creado vistas en el archivo views.py, añadido las urls de las vistas al archivo urls.py y por último se han creado templates en formato html, las cuales han sido estilizados haciendo uso de bootstrap. A continuación se van a enumerar las diferentes vistas que se han creado y se van a indicar para que sirve cada una de ellas:
  * **ShowAll:** en esta vista se puede visualizar una tabla en la que van a aparecer todos los censos que se han creado en la aplicación, junto con las IDs de los votantes y las votaciones que relaciona el censo, además si posees permisos de administrador vas a poder eliminar el censo que desees pulsando en el botón *Delete* que aparece en la columna Actions de la tabla.
  
  * **showVotings:** en esta vista podemos visualizar todas las votaciones que existen en nuestra aplicación. Además podemos observar el estado de la votación, es decir, en caso de que ya se haya finalizado nos indicará la fecha de incio de la votación y la de finalización y en caso contrario, nos indicará que la votación está en progreso. También desde esta vista podemos acceder a las vistas detalladas de cada votación.

  * **votersInVoting:** esta vista nos proporciona una vesta detallada de una votación, indicandonos todos los votantes que pueden votar en dicha votación. Además se puede exportar el censo en formato JSON, CSV y XLSX. Por último, si has iniciado sesión con un usuario que posee permisos de administrador tendrás dos funciones adicionales, una con la que vas a poder añadir un votante a la votación y otra la cual te permitirá eliminar un votante del censo de una votación.
  
  * **createCensus:** esta vista nos mostrará un desplegable con todos los usuarios registrados en la aplicación y te permitirá añadir un votante al censo de la votación que poseea la misma ID que la proporcionada como parámetro. En caso de que el usuario que se haya indicado no exista dentro del censo de la votación se añadirá y en caso contrario, la aplicación nos mostrará un mensaje de error que nos indicará que el usuario que se ha intentado añadir ya forma parte del censo de una votación.

  * **deleteVoter:** por último, esta vista nos eliminará un votante del censo de una votación, para ello se le pasa como parámetro el ID del votante que se desea eliminar y la ID de la votación de la que se desea eliminar al votante. Una vez se haya eliminado el votante de una votación, nos redirigira a la pagina de detalle de la votación.

  * **login:** En esta vista se implementa el servicio de identificación de usuarios. Para lograr esto, hemos reutilizado una de las vistas que ya implementa Django realizando ligeras modificaciones para adaptarlo a nuestro caso. Si el usuario existe en nuestra base de datos y sus credenciales son correctos accederá a su cuenta, pudiendo hacer uso de aquellas funcionalidades para las que posea permisos. En el caso de que el usuario que se introduzca no exista o sus credenciales sean incorrectas mostrará un mensaje de error.

  * **logout:** en esta vista se utiliza una de las vistas que ya implementa Django llamada Logout permitiendo dejar de estar autenticados en el sistema siempre y cuando hayamos iniciado sesión previamente.

  * **register:** en esta vista se impelmenta el servicio de creación de nuevo usuario en base de datos. Para llevarlo a cabo ha sido necesaria crear una vista que mostrara un formulario que hemos definido en la clase forms.py cuando se accediera a la URI /register. Este formulario consta de 4 campos de información que corresponden a nombre de usuario, email y contraseñas, que deberán ser recogidos por nuestra aplicación cuando este formuario sea enviado para crear el usuario correspondiente en base de datos. Nuestro formulario incluye restricciones genéricas como correcto formato de email, contraseña con mínimo número de caracteres, entre otros. En el caso de que una de estas restricciones se active no se creará el usuario.
  
  

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Para la realización de nuestro proyecto, se tomó la decisión de realizar una integración junto a 2 grupos más, optando por un proyecto part y creando una organización dentro de la herramienta **GitHub** para controlar de una manera más precisa todo el desarrollo. Para esto fue necesaria la creación de una nueva cuenta en esta herramienta, creando tres repositorios. Cada uno de estos repositorios correspondía a cada uno de los subgrupos integrantes del proyecto. Más adelante, cuando fuera necesaria la integración entre los subgrupos se crearía un nuevo proyecto, en este caso con una rama correspondiente para cada subgrupo donde se realizaría la integración total del proyecto.

En cuanto a la estructura tomada en el desarrollo por la organización, consiste en un fork principal del repositorio de decide y a su vez otros 3 forks a partir de este que corresponde a los distintos repositorios de trabajo de cada grupo. Por otra parte, en cuanto a la comunicación entre los distintos grupos y sus propios integrantes se ha usado la aplicación **Discord**. La selección de esta herramienta fue debido a que todos los integrantes del grupo conocían su funcionamiento y podía agilizar el comienzo del proyecto debido a esto. Además, las reuniones se realizaban tanto de manera presencial como telemática y debido a las opciones que ofrece Discord para este último, era una buena elección para nuestro caso.

Desde un primer momento se dejó claro en los distintos grupos que la estructura de commits y protocolos de comunicación debían de ser lo más similar posible a lo explicado durante las clases de teoría y el temario de la asignatura puesto que llegamos a la conclusión de que era la forma más eficaz de continuar hacia adelante con el desarrollo. En nuestro caso concreto, los commits debían de tener tanto un título como una descripción altamente descriptivas, que permitiera al resto de miembros del subgrupo conocer qué se había realizado en el commit, solamente leyendo el mismo.

Para cualquier cambio realizado dentro de la aplicación, dependiendo del tipo que fuera, lo primero en realizar era su respectiva tarea y su etiqueta en GitHub, donde se asignaba a los distintos miembros, su Milestone correspondiente y su rama desde la que trabajar, tras esto las añadíamos al tablero Kanban donde íbamos modificando su estado en función del trabajo que se estuviera realizando sobre dicha tarea. Una vez dicha tarea se realizara, los nuevos cambios eran subidos a la rama develop y la tarea pasaba a fase de revisión donde se revisaba que todo lo que se hubiera realizado para comprobar si la funcionalidad creada tuviera fallos o no. En el caso de que se tuvieran fallos, se creaba su respectiva issue etiquetándola como bug y dependiendo del impacto se solucionaba el fallo dentro de la rama bugfix o se creaba su respectiva rama para solucionarla en el caso de que fuera una incidencia más grande. Una vez solucionado los fallos de la incidencia en el caso que los hubiera la tarea se marcaba como Done en el tablero y se cerraba la issue. 

Para la documentación de cada subgrupo contamos con una página en el apartado Wiki del repositorio común, en el que cada subgrupo debe completar los diferentes apartados referentes al subsistema a desarrollar junto con sus procesos y configuraciones. En estos apartados se debe incluir: las funcionalidades en detalle, la coordinación del trabajo en grupo, la colaboración y comunicación con el resto de los subgrupos. Además, se incluirá un diario de grupo donde se detallan las actas que hemos ido realizando a lo largo del desarrollo del proyecto y una descripción del sistema.

A parte de las herramientas mencionadas anteriormente se han empleado algunas otras para añadir un seguimiento más exhaustivo del proyecto, siendo estas herramientas puestas en común para todos los subgrupos del sistema como recomendación de utilización. Estas herramientas son las siguientes:

**Clockify:** Con esta herramienta hemos realizado una medición del tiempo dedicado para cada una de las tareas, además de tener una visión estadística del incremento de funcionalidades semanales junto con el tiempo dedicado a cada tarea. Gracias a esto, también podíamos revisar que el reparto de tareas fuera equilibrado viendo que la cantidad de horas de cada miembro del grupo avanzaba de forma similar. También obtenemos el máximo de horas invertido en el proyecto por cada miembro por medio de esta esta herramienta.

**Codacy:** esta herramienta nos permite analizar la calidad de nuestro código y del cumplimiento de buenas prácticas a la hora de realizar el desarrollo. Gracias a esto evitamos errores provocados por bad smells o malas estructuraciones de nuestro código. El uso periódico de esta herramienta para revisar el código durante un tiempo predeterminado evitamos que la deuda técnica del proyecto aumente ya que estaremos encontrados soluciones apropiadas a tiempo.

**PythonAnywhere:** Esta ha sido la herramienta seleccionada para realizar el despliegue del sistema en la nube. Es una herramienta de uso gratuito que incluye diferentes opciones y parámetros para la configuración de los distintos proyectos por lo que hemos podido adaptarlo a nuestro caso logrando un correcto despliegue.

**LiveShare:** Ya que decidimos realizar las tareas en parejas esta herramienta fue de gran ayuda. Para evitar incompatibilidades entre los miembros a los que le había sido asignada una misma tarea utilizamos esta extensión de VisualStudio que nos permitía a ambos escribir código desde un mismo equipo. El hecho de poder compartir el entorno de programación con el otro integrante de la pareja agilizó el proceso de creación de funcionalidades en una gran medida.

Para mostrar cómo ha sido la comunicación y los procesos internos de nuestro grupo vamos a mostrar cómo se lleva a cabo una propuesta de cambio, en este caso de ejemplo vamos a ver cómo sería una propuesta de cambio entre los propios miembros de nuestro subgrupo:

El desarrollador Andreu Montagut toma la decisión de que necesita integrar su parte con la del desarrollador Alberto Monedero debido a que para cumplir su funcionalidad necesitaba de la integración con la implementada por Alberto. En este caso es para añadir una nueva template donde realizar la exportación del censo a los diferentes métodos posibles(JSON, CSV y xlsx).
En primer lugar, Andreu Montagut comunica su necesidad de integración al coordinador del proyecto, José Pérez quien será el encargado de dar su aprobación a esta petición. En ese caso Andreu deberá ponerse en contacto mediante la herramienta Discord con Alberto donde concertarán una reunión. Durante esta reunión se realizará la integración de las ramas pertenecientes a cada uno de esos miembros presentes en la rama develop, debiendo resolver los conflictos correspondientes para el correcto funcionamiento de la rama resultante. Una vez que esta rama develop esté funcionando, Andreu podrá sincronizar su rama dedicada a la funcionalidad con esta rama develop en la que ha sido realizada la integración. 
En este momento, Andreu ya podrá completar su funcionalidad en su rama particular y podrá integrar su nuevo código con la rama develop siguiendo el proceso descrito anteriormente.














### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

Durante el desarrollo del proyecto todos los integrantes del grupo han usado el mismo entorno de desarrollo. Como IDE se ha usado Visual Studio Code, como sistema operativo se ha usado Ubuntu 24.04.1 LTS y para la ejecución del sistema se ha usado un entorno virtual de python en el que se instalan todas las dependencias necesarias para la correcta ejecución de la aplicación.

Para la instalación del sistema operativo, todos los integrantes del grupo han utilizado un USB booteable el cual instala la versión de Ubuntu 24.04.1 LTS. Algunos de los integrantes del grupo han instalado Ubuntu en una partición de sus discos duros (Pablo Giraldez Álvarez, Andreu Montagut Osuna, Alberto Monedero Martín y José Pérez Rodríguez) y otros han realizado la instalación del sistema operativo en un USB o en un disco duro externo (Pablo Benítez Oliva y Mario Rey Carmona).

Para desplegar el proyecto es necesario utilizar un sistema operativo Linux, y seguir los pasos que se enumeran a continuación:
      1.Descargar o clonar el repositorio del proyecto que se encuentra en: https://github.com/Decide-Part-Utrera/decide-part-utrera-2
      2.Crear un entorno virtual en su propia maquina y activarlo:
            python3 -m venv [nombre del entorno, p.e. "enV"]  ---> crear el entorno virtual
            source [nombre del entorno, p.e. “egc”]/bin/activate ---> activar el entorno virtual
      3.Acceder al archivo requirement.txt y comprobar que lo que contiene dicho archivo es lo siguiente:
            Django==2.0
            pycryptodome==3.6.6
            djangorestframework==3.7.7
            django-cors-headers==2.1.0
            requests==2.23.0
            django-filter==1.1.0
            psycopg2==2.8.4
            django-rest-swagger==2.2.0
            coverage==4.5.2
            django-nose==1.4.6
            django-import-export==2.0.1
            ldap3==2.8.1
            jsonnet==0.12.1
            tablib
            selenium
      4.Instalar los requisitos para el funcionamiento del proyecto:
            pip install -r requirements.txt
      5.Instalar PostgreSQL:
       
          



### Ejercicio de propuesta de cambio
En primer lugar, se realiza una reunión entre los miembros de subgrupo y en esta se hace la propuesta de cambio. Si la mayoría del equipo y el coordinador están de acuerdo, esta propuesta se aceptará y empezará el proceso que se describe a continuación:
![figure1](https://i.ibb.co/995KT4B/EGC-1.png)
En primer lugar, se crea una Issue y se marca como abierta. Esta issue debe describir la propuesta de cambio y añadir la etiqueta correspondiente (en este caso test). Deberá ser asignada a aquellos miembros encargados de su realización.
![figure2](https://i.ibb.co/F4s8Xqv/EGC-2.png)
Además, habrá que añadir esta issue al tablero Kanban, en concreto al apartado To Do ya que aún no se ha comenzado su implementación.
Una vez se comience la realización de la tarea esta cambiará de estado en el tablero Kanban pasando a In Progress y se creará la rama correspondiente desde la Issue creada anteriormente. Siguiendo nuestro formato de ramas, esta rama se llamará se llamará test-features-06-07 ya que nos encargaremos de realizar las pruebas correspondientes a las funcionalidades 06 y 07.
En este momento tenemos todo listo para comenzar el desarrollo de este nuevo cambio. Para ello clonaremos el proyecto con el comando git clone utilizando el parámetro –branch para clonar directamente esta rama únicamente.
Dado que nuestro desarrollo se ha realizado en parejas se compartiría una sesión mediante la herramienta LiveShare para que ambos desarrolladores puedan hacer uso de un mismo entorno de programación.
![figure3](https://i.ibb.co/FY2L7Yq/EGC-3.png)
Si la tarea requiere de interfaz visual deberá ejecutarse ./manage.py runserver para ver el correcto funcionamiento de esta. En este caso debido a que el ejemplo es sobre un test, deberemos ejecutar ./manage.py test census para ejecutar los test correspondientes a nuestro subgrupo y asegurarnos de que el que hemos añadido funciona correctamente.
![figure4](https://i.ibb.co/LJXYtgq/EGC-4.png)
Una vez la tarea se haya completado debemos hacer commit incluyendo la línea Co-authored-by: que indica que este commit ha sido realizado por dos integrantes. Esta tarea estará ahora en la rama que hemos creado anteriormente.
Ahora es el momento de mover nuestra tarea al estado In Revision en nuestro tablero Kanban. Otra pareja de compañeros será la encargada de revisar el código creado recientemente. Si estos consideran que todo ha sido realizado correctamente y además Codacy nos indica que el código es de la calidad esperada abriremos una nueva Pull-Request.
![figure5](https://i.ibb.co/fQ5g7r5/EGC-5.png)
Una vez se acepte esta pull request por otro miembro del subgrupo los cambios pasarán a incluirse en la rama develop. En este momento ya se puede mover al estado Done la en el tablero Kanban.

### Conclusiones y trabajo futuro
Tras la finalización del proyecto hemos obtenido una serie de conclusiones sobre el proceso y la finalización de este que se describen a continuación:
Al inicio del proyecto no se conocía la duración que iba a conllevar cada una de las tareas del proyecto por lo que fue necesaria realizar una estimación del tiempo de estas. Planificamos reuniones cada semana para ir gestionando la evolución de la realización de las tareas. Finalmente, este formato de reuniones semanales se mantuvo hasta el final del proyecto ya que fue de gran utilidad para ver el incremento gradualmente y poder realizar el desarrollo en pequeños incrementos. De esto aprendimos la importancia de realizar una estimación de la duración de las tareas y a modificar este si fuera necesario a lo largo del tiempo. También aprendimos a la importancia de la comunicación con los miembros de desarrollo de un mismo equipo.
* La implementación de las tareas comenzó algo más tarde de lo previsto debido al desconocimiento de la tecnología, en este caso Django. Aprendimos la utilización de un framework para la creación de webs y la gran variedad de opciones que ofrece este.
* La integración entre grupos era algo que nos preocupaba desde un principio ya que nunca nos habíamos enfrentado a una situación similar. Hemos aprendido la importancia de la comunicación constante con otro grupo, ya que conocíamos la forma de trabajar de nuestros integrantes, pero hemos tenido que tratar de coordinarnos con personas que no estábamos acostumbrados a trabajar en conjunto.
* Una vez más, reafirmamos nuestro conocimiento acerca de la utilización de GitHub, incluyendo nuevos aspectos que hemos aprendido en esta asignatura. También hemos vuelto a aprender la importancia de la buena utilización de una herramienta de gestión de código para llevar a cabo un proyecto que incluye procesos como la integración.
* La utilización de un Sistema Operativo en parte desconocido para todos los miembros del grupo, la configuración inicial de este fue algo nuevo que fuimos capaces de superar todos los miembros del grupo. Esto nos aporta una visión que desconocíamos ya que todos estábamos acostumbrados a la utilización de un SO privativo y hemos descubierto que existen otras alternativas y que también aportan opciones de valor para nuestros proyectos.
* El uso de Codacy nos dio una nueva manera de enfocar nuestro código. Además, tras cada implementación obteníamos seguridad por parte de la herramienta ya que teníamos una visión acerca de qué malas prácticas debíamos evitar a la hora de programar.
* Trabajar de forma múltiple sobre un mismo PC por medio de LiveShare. No habíamos utilizado esta herramienta y ha facilitado mucho el trabajo por parejas evitando conflictos entre el código de los miembros de una misma tarea.

Teniendo en cuenta todas estas lecciones aprendidas por nuestra parte, vamos a realizar nuestras propuestas de mejora para futuros proyectos de este tipo.

La utilización de Django fue algo que dificultó bastante el inicio del proyecto debido al desconocimiento de esta nueva tecnología. Hubiera sido imposible llevar a cabo el desarrollo sin utilizar tutoriales, información auxiliar y búsqueda en Internet acerca de este framework. Nuestra propuesta sería un pequeño tutorial al inicio de la asignatura, acerca de los conceptos más básicos de Django para el posterior desarrollo correcto de las diferentes tareas.

La utilización de Linux como SO ha sido algo interesante en lo que sumergirse, pero, al mismo tiempo ha generado ciertas dificultades a la hora de la instalación del mismo debido a que no sabíamos qué herramientas utilizar o cómo crear particiones en nuestro disco duro para la instalación de este sistema. Además, una vez nos informamos acerca de esto, también era una decisión arriesgada realizarlo sobre nuestro propio disco ya que no lo habíamos hecho con anterioridad y temíamos que pudiera comprometer la información que ya teníamos almacenada. Debido a esto, algunos de los integrantes decidieron utilizar memorias auxiliares que acarreaban una pérdida significativa de eficiencia en el sistema.
Por lo tanto, nuestra propuesta es abrir la posibilidad a realizar este tipo de proyectos en otros sistemas, como por ejemplo Windows. Esta posibilidad hubiera sido agradecida en nuestro caso, aunque también se mantenga la opción de utilizar Linux para aquellos que la consideren óptima. 

Dentro de la propia implementación de las mejoras, también hemos querido añadir varias propuestas acerca de lo que consideramos que podría facilitar esta:

* Relacionar el objeto Censo con sus votantes mediante la utilización de Arrays o listas en lugar de con el atributo id.
* Posibilidad de exportación del censo a un PDF bien estructurado.
* Creación de una vista /census que sea accesible y que pueda ser modificada para de alguna manera, tener página inicial a la que acceder.
* Nuevos atributos al objecto Censo, como por ejemplo una descripción.

Respecto a la organización entre tutor y subgrupos: Consideramos que esta ha evolucionado de la manera correcta. Los diferentes seguimientos con un profesor nos han hecho ver nuestra evolución en el proyecto y de alguna manera evaluar si estábamos cumpliendo los tiempos establecidos. No obstante, sería de gran interés realizar también algún seguimiento con los miembros del grupo completo (es decir, junto con Utrera-1 y Utrera-3 en nuestro caso). De esta manera el profesor también sería consciente de problemas que puedan existir entre la coordinación de estos subgrupos y poder ver de manera más clara la evolución del proyecto en su totalidad.

Al margen de estas propuestas, queremos añadir que consideramos que el proyecto está acorde con los contenidos de la asignatura, que la realización de este es factible y que aporta valor a nuestra formación en el sector. Consideramos que por nuestra parte hemos logrado nuestros objetivos, que en nuestro caso era realizar todos los incrementos funcionales que identificáramos y el despliegue de nuestra parte. No obstante, la integración total no ha sido la esperada por nuestra parte ya que no hemos conseguido ese grado de compromiso en el resto de los subgrupos que nosotros esperábamos y exigíamos. Aunque esto también nos ha hecho aprender acerca de cómo lidiar con este tipo de situaciones por lo que nuestra valoración global sobre nuestro desempeño del proyecto es muy positiva.
