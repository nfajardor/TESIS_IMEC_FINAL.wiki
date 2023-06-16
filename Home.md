# Introducción al repositorio
Este repositorio consiste en un workspace de ROS (Robot Operating System) [1] y Webots (un Software de simulación) [2] que permita a los usuarios realizar pruebas en robots móviles mientras estos desarrollan tareas especificadas por el mismo, y así obtener métricas de desempeño.

Este proyecto se realizó usando las siguientes distribuciones de software y sistema operativo:
* ROS Noetic
* Webots 2023a
* Ubuntu 20.04

# Estructura del repositorio
El directorio principal del repositorio contiene un archivo README.md (que únicamente contiene un enlace a esta wiki) y cuatro directorios: controllers, data, ros_scripts, y worlds.

## ros_scripts
Este directorio es un workspace de ROS creado mediante el comando '_catkin_make_' [3]. Los componentes relevantes de este workspace se encuentran en el directorio _scripts_ del paquete con el mismo nombre. En este se encuentran los archivos _master.py_ y _mapCreator.py_, los cuales son la base para el banco de pruebas, y dos archivos que especifican tareas de ejemplo para el sistema (_findReward.py_ y _pickReward.py_).

## controllers
Este es uno de los dos directorios que se crean automáticamente al crear un proyecto en Webots. En este es donde se guardan de forma automática todos los controladores creados por el usuario en este software. Cada vez que uno de estos es creado, se crea crea un directorio propio por cada controlador que contiene el archivo del mismo. En el caso de este repositorio se cuenta con dos controladores creados: _epuck-pick-rewards_ y _testing-movement_.

## worlds
Este es el otro directorio que se crea de forma automática con la creación de un proyecto en Webots. En este se guardan los archivos con extensión .wbt que son usados por este software para construir los mundos sobre los que se simulan los comportamientos. En el caso de este repositorio se cuenta con dos mundos: _testing.wbt_ y _webots.wbt_.

## data
Este es un directorio creado para guardar la información relevante de los mundos creados por el banco de pruebas. Consiste en un archivo de texto _mapList.txt_ que contiene una lista de todos los mapas guardados y por cada uno de estos, un archivo _.json_ que contiene las propiedades de este: 
* 'map' indica la estructura básica del mapa (las coordenadas en la cuadrícula que tienen obstáculos).
* 'bot_configs' contiene una lista con todas las configuraciones de robots disponibles para ese mapa (cada una es una lista de robots que tiene su nombre, coordenadas y orientación).
* 'rwd_configs' contiene una lista con todas las configuraciones de recompensas disponibles para ese mapa (cada una con una lista de recompensas que tiene sus coordenadas).

# Instrucciones de uso
A continuación se presentan las instrucciones de uso del banco de pruebas:

## Instalación de Software
En una máquina con un sistema operativo Ubuntu 20.04:
* Instalar ROS Noetic siguiendo las instrucciones presentes en: http://wiki.ros.org/noetic/Installation/Ubuntu. [4]
* Instalar Webots siguiendo las instrucciones presentes en: https://cyberbotics.com/doc/guide/installation-procedure. [5]

Para asegurar la compatibilidad entre ROS y los controladores en Webots, es necesario instalar el paquete webots_ros siguiendo las instrucciones en https://cyberbotics.com/doc/guide/tutorial-9-using-ros [6]. 

Adicionalmente, si se desea manejar controladores de robots escritos en Python, es posible que se presenten errores al importar el paquete _rospy_ en el controlador. Para solucionar esto basta con copiar los contenidos del directorio 'dist-packages' que se encuentra en la ruta: '.../ros/noetic/lib/python3/' (es necesario tener habilitada la visualización de archivos ocultos) y pegarlos en el directorio '.../webots/lib/controller/python/', donde '.../' representa la ruta a los directorios de instalación de ROS y Webots.

Una vez hecho esto, se debe descargar este repositorio por cualquier método conveniente.

## Uso del banco de pruebas 
A continuación se muestran los pasos a seguir para usar el banco de pruebas.

### Inicializar el proyecto 
Para inicializar el proyecto es necesario abrir una terminal y ubicarse en el directorio 'ros_scripts'. Al abrir la terminal usted se encontrará en el directorio './Home/NOMBRE_USUARIO/', donde NOMBRE_USUARIO es el nombre del usuario de la sesión activa en el computador. Para ubicarse en el directorio objetivo basta con navegar por el sistema de archivos desde la terminal usando los comandos _'ls'_ para visualizar todos los documentos y archivos presentes en el directorio actual y _'cd X'_ para entrar al directorio X que está presente en el directorio actual, o subir un nivel en el sistema de archivos en caso de usar el comando _'cd ..'_.

Una vez se encuentre en el directorio 'ros_scripts' debe ejecutar el comando _'roscore'_ para inicializar ROS y posteriormente abrir una nueva terminal y ubicarla en el mismo directorio. Una vez hecho esto, en la nueva terminal escribir los comandos _'source devel/setup.bash'_ y _'rosrun scripts master.py'_, lo que convertirá la terminal en un menú de opciones para poder hacer uso del banco de pruebas.

### Ejecución de tareas
Una vez abierto el menú interactivo se pueden observar tres opciones: Editar un mundo, hacer una tarea, salir de la aplicación. Para ejecutar una tarea es necesario seleccionar la segunda opción, por lo que simplemente digite el número '2' y presione la tecla 'enter'. Esto lo llevará a un nuevo menú en el que se listan todas las tareas definidas actualmente en el banco de pruebas. Para ejecutar la tarea deseada simplemente digite el número de la misma y presione la tecla 'enter' para comenzar con la ejecución de la tarea seleccionada. Los pasos inmediatos a seguir dependen de la forma en que la tarea es definida por el usuario (ver sección 'Definición de tareas y conexión con ROS'). Para el caso del ejemplo propuesto, estos pasos inmediatos se basan en la selección de un mapa, configuración de robots y de recompensas ya existentes, o creación de estos elementos para usar en la prueba. 

Una vez se terminen de ejecutar estos pasos en la terminal, es necesario abrir Webots. Para esto basta con abrirla mediante la interfaz de Ubuntu o en una nueva terminal escribir el comando _'webots'_. Dado que este software al iniciar abre automáticamente el último mundo abierto, la primera vez que se realice este proceso es necesario abrir manualmente el archivo _'webots.wbt'_ desde Webots. Esto hará que a partir de ese momento, y hasta que se abra manualmente otro mundo, cada vez que se abra Webots se esté usando el archivo de mundo en uso por la tarea actual. 

En caso de querer ejecutar otra tarea, o usar una configuración diferente de mapa/robots/recompensas para una misma tarea es necesario cerrar webots, detener la ejecución de la tarea desde la terminal (en la que usó el comando _'rosrun scripts master.py'_) usando la combinación de teclas 'Ctrl + C' y posteriormente 'Ctrl + Z' (esta última en caso de que no se detenga con solo la primera), y finalmente ejecutar nuevamente el comando _'rosrun scripts master.py'_ para así iniciar nuevamente con el menú y seguir los pasos ya establecidos.

Es posible que al usar el banco de pruebas por un tiempo prolongado ocurran errores de conectividad entre el script 'master.py' y los controladores, lo cual se puede solucionar cerrando todas las terminales y repetir el proceso de inicialización y ejecución.

### Creación y edición de mundos
El banco de pruebas permite la creación de mundos, o mapas, que pueden ser usados como entornos para evaluar el desempeño de robots mientras desarrollan las tareas propuestas. Estos mapas consisten en matrices de 1 y 0 que representan posiciones de obstáculos o espacios vacíos, respectivamente. Paralelo a esto, se permite la definición de configuraciones de robots (una lista de robots con coordenadas y orientación iniciales para cada uno) y de recompensas estáticas (lista de coordenadas de las recompensas).
Desde el menú interactivo que se muestra al ejecutar el comando _'rosrun scripts master.py'_ en la terminal se debe seleccionar la opción '1' para entrar al menú de creación y edición de mapas. 

#### Crear un nuevo mapa
El método usado para la creación del mapa se basa en el algoritmo de Prim para crear un árbol de recubrimiento mínimo (MST) en un grafo [7], pero haciendo algunos cambios para poder dar más variabilidad a los mapas creados. El algoritmo implementado cuenta con los siguientes pasos:
1. Crear un grafo con solo vértices. Por simplicidad se puede pensar que los vértices están ordenados en un rectángulo de _w_ vértices de ancho por _h_ vértices de alto.
2. Agregar ejes conectando vértices adyacentes horizontal y verticalmente (no diagonalmente).
3. Traducir el grafo a una matriz de números naturales de tamaño _2*w-1_ X _2*h-1_, donde cada una de las celdas que tengan ambas coordenadas pares (dado que estas inicien en 0) representa un vértice y es marcada con un 0, y las celdas adyacentes (horizontal o verticalmente, no diagonal) representan los ejes y son marcados con un peso aleatorio entre 1 y el tamaño de la matriz. Las celdas restantes (las que tienen las dos coordenadas impares) son marcadas con 1.
4. Seleccionar un vértice aleatorio en la matriz (celda con ambas coordenadas pares) y añadirlo al árbol.
5. Encontrar una lista con ejes tentativos a agregar. Para encontrar esta lista de ejes tentativos se analizan todos los ejes conectados a los vértices del árbol que aún no hagan parte de este. Si ese eje se conecta con un vértice que no haga parte del árbol, se agrega a la lista de ejes tentativos. Si se conecta con un vértice dentro del árbol se hace una prueba de probabilidad que si es superada, agrega el eje a la lista. Esto se hace con el fin de generar ciclos en el árbol, para que el entorno creado no sea un laberinto perfecto sino que tenga una mayor variabilidad.
6. Encontrar el eje de menor peso en la lista de ejes tentativos.
7. Añadir ese eje y el vértice con el que conecta (en caso de que aún no esté conectado al árbol) al árbol. La celda correspondiente al eje agregado queda marcada con un 0.
8. Repetir los pasos 5 a 7 hasta que todos los vértices estén en el árbol.
9. Para todos los ejes restantes en el grafo, marcar su celda correspondiente en la matriz con un 1. De este modo se resulta en una matriz de 1 y 0 donde 1 representa que en esa posición hay un obstáculo y 0 representa que no hay nada.

Para crear un mapa basta con seleccionar la opción '1' nuevamente, lo que comenzará un diálogo en el que se preguntan por los parámetros del mundo a crear: ancho, alto, probabilidad de ciclos, y peso de obstáculos en coordenadas impares. Los parámetros ancho y alto representan los valores _w_ y _h_ de la cuadrícula de vértices en el paso 1 del mapa. El parámetro de probabilidad de ciclos indica la probabilidad usada en la prueba del paso 6 para agregar ciclos al árbol. Finalmente, el parámetro de peso de obstáculos en coordenadas impares representa la probabilidad de cada obstáculo en celdas con ambas coordenadas impares de cambiar por un espacio vacío.

Una vez se termina esto, se pide al usuario que ingrese un nombre para el mapa recién creado, con lo que persiste la información de este en memoria.

#### Editar un mapa 
Para editar un mapa pre existente basta con seleccionar la opción '2' en el menú de mapa que se abre tras seleccionar la opción '1' en el menú principal del banco de pruebas.

Una vez en el menú de edición de mapa, se le presenta al usuario la lista de los mapas que actualmente están en memoria, y se le pide seleccionar el mapa a editar.

Una vez seleccionado esto, el usuario puede realizar dos tipos de edición sobre el mapa: agregar configuraciones de robots o agregar configuraciones de recompensas. Adicionalmente, se tienen opciones para ver las configuraciones previamente agregadas. 

Al seleccionar cualquiera de las opciones de edición, se le pide al usuario el método para agregar estas configuraciones, si es un añadido aleatorio o manual. Para ambos casos se pide la cantidad de elementos a agregar a la configuración. En el caso del manual se deben agregar manualmente las coordenadas de cada uno de los elementos (sea robot o recompensa) y, en caso del robot, la orientación inicial (Norte, Sur, Este u Oeste).

## Definición de nuevas tareas
A continuación, se presentan instrucciones recomendadas para que los usuarios puedan realizar los cambios requeridos al código para que se ajuste a sus necesidades.

Para crear una nueva tarea se recomienda crear un nuevo archivo de python en el directorio 'scripts' del paquete con el mismo nombre en el workspace de ros_scripts en el que se desarrolle todo el código pertinente a la tarea. En este punto es importante recordar que la primera línea debe ser un comentario que referencie la dirección al intérprete de Python, en caso de que se vaya a hacer uso de paquetes de ROS en ese script:

 ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/9446af30-0129-40b9-956c-9800cbad1987)

Para ejecutar esa nueva tarea es necesario realizar algunos ajustes al código del script 'master.py':

* Importar la tarea al archivo. En el ejemplo presentado, se definió la tarea pickRewards como una clase para mantener organizado el código. En la línea 9 de la figura anterior se puede observar la forma de definir una clase en python. Para importar la tarea en este caso es necesario escribir la línea _'from NOMBRE_ARCHIVO import NOMBRE_CLASE'_. Como la tarea de ejemplo se encuentra en un archivo llamado pickRewards.py y contiene la clase PickRewards, la línea a escribir sería _'from pickRewards import PickRewards'_ (línea 6):

 ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/f758e257-44b2-4662-96c3-8d98469079b1)
 

* Agregar la opción al menú de la consola y llamar a la tarea para comenzar su ejecución. Para realizar este proceso es necesario realizar dos cambios en el código del archivo master.py. Primero, cambiar el texto que se imprime en la línea 36 para agregar el nuevo nombre de la tarea. Por convención, y para mantener un orden en el menú, se recomienda agregar al final de la cadena de caracteres que entra como parámetro al 'print' lo siguiente: '\nX - NOMBRE TAREA', donde X representa el número de la tarea (sería el número de la tarea anterior sumado 1) y NOMBRE TAREA sería el nombre deseado para la tarea. El otro cambio sería que entre las líneas 44 y 45 es necesario agregar el código para que se llame a ejecución la tarea cuando el usuario marque la opción adecuada. El cambio es sencillamente agregar una nueva línea 'elif' en la que se evalúe la condición "option == 'X'", donde X es el número de la tarea, en forma de string, y en el código que se ejecuta cuando la condición se cumple basta con hacer el llamado a ejecución. En nuestro caso solo basta con llamar al constructor de la clase correspondiente de la tarea, lo que automáticamente ejecutará el método '`__init__`(self)' definido dentro de esta:

 ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/45423588-f9c9-49dc-ab7f-0c86978dc17f)

Ahora se va a exponer la estructura de la clase PickRewards para dar ideas al usuario de cómo pueda definir las tareas que quiera solucionar.

El método principal de la clase PickRewards es el método '`__init__`(self)', el cual se ejecuta automáticamente cuando se llama el constructor desde el archivo master.py. Este está definido por dos secciones: creación de atributos de la clase (líneas 645 - 662) y llamado a métodos de apoyo (líneas 666 - 675).

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/8c770a61-c180-459c-8802-1b3c9466abf5)

Los atributos de la clase son variables globales (a las que se puede acceder desde cualquier método de la clase) que sirven para guardar información requerida por más de un método. En nuestro caso hay un par de variables con las rutas hacia directorios importantes dentro del sistema de archivos del proyecto, información acerca del mapa y las localizaciones de los robots/recompensas, el nombre del controlador que van a usar los robots, arreglos con los publishers y subscribers de ROS usados, entre otros.

El llamado a los métodos de apoyo se hace para mantener un código más legible y fácil de entender, además de hacer más sencillo que se hagan cambios a futuro. 
* El método 'set_up_task()' se encarga de definir todo lo necesario para la tarea y guardar esa información en los atributos globales. En nuestro caso, esto se hace llamando a más métodos de apoyo: primero para seleccionar el mapa a usar y las configuraciones de robots/recompensas, y luego el proceso de calcular la ruta e instrucciones a seguir de cada robot.

 ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/535b3aa5-a489-4707-a365-8da909326122)

En sí, se recomienda que todo lo referente a la definición de tareas se haga en este método, y llamando a métodos de apoyo. En caso que se desee realizar tareas que requieran elementos en el mundo diferentes a los ya establecidos como otros tipos de obstáculos, más de un tipo de recompensa, o tener más de un tipo de robot (sea en modelo o tarea a realizar), se recomienda que se hagan los cambios pertinentes en este método en lugar de cambiar los contenidos del archivo mapCreator.py, pues es más sencillo. 

* El método 'write_world_file()' se encarga de escribir el archivo 'webots.wbt' que será usado por el software de simulación para construir el mundo. En el caso del ejemplo, este archivo se escribe en cuatro partes. Primero, se importan los modelos a usar desde el repositorio de cyberbotics y se hacen los ajustes a la arena (es el piso del mundo, se busca que tenga el tamaño y propiedades adecuadas), las luces del mundo (para que la simulación se vea bien), y el punto de vista (para que este se sitúe a una altura y orientación adecuadas para poder ver toda la arena. Segundo, se ponen los obstáculos en las posiciones adecuadas del mapa (en este caso se usan como obstáculos cajas de madera). Tercero, se ponen las recompensas en las posiciones adecuadas (en este caso se usan luces puntuales de color verde). Finalmente, se ponen los robots y todos los elementos relevantes como sensores adicionales y el controlador a usar.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/318c157d-1085-4080-917d-7d03f1d4b2fa)

En caso de que la tarea requiera cambios importantes en el mundo, como se mencionó anteriormente, es necesario hacer los cambios pertinentes acá. Algunos ejemplos de cambios útiles pueden ser:
1. Cambiar las propiedades del material de la arena (RectangleArena) y los obstáculos por un color sólido y sin sombras ni brillo para hacer ensayos con cámaras en los robots.
2. Agregar nuevas líneas para agregar robots en caso de que se busque que no todos tengan el mismo comportamiento, con lo que se cambiaría el controlador del nuevo robot.
3. Agregar otro tipo de recompensa, sea positiva o negativa, y representarla de forma diferente (como un color distinto o incluso un objeto sólido).
4. Agregarle un nuevo tipo de sensor al robot, con lo que es necesario definir su tipo, posición, orientación, entre otros parámetros.
Es altamente recomendado que antes de realizar cambios a este método se hagan pruebas manuales en el simulador donde se ensayen los nuevos componentes y así observar los cambios en el archivo del mundo para tener una guía de cómo plantear y automatizar estos cambios.

* El método 'initialize_ros()' plantea las bases de la comunicación de este script y cada uno de los robots que van a estar en el mundo. Este método parte por inicializar un nodo llamado 'master', para luego crear un tópico por cada robot presente en el mundo, para el cual tanto este como el robot respectivo pueden publicar y subscribirse a mensajes de tipo string. Las siguientes imágenes muestran el código del método, y un grafo que representa los tópicos para una prueba con tres robots:

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/55b1c154-3648-425c-bb8a-03d349976d72)
![WhatsApp Image 2023-06-16 at 03 39 26](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/56e84cb9-d3bc-4306-a345-2382989cc965)

* Finalmente, el método 'send_greeting()' se encarga de realizar un 'saludo' a cada uno de los robots. Esto se hace mediante el envío de un mensaje con una estructura definida. Cuando el controlador del robot interpreta este mensaje, envía un saludo de vuelta que, al ser interpretado, indica que ya no es necesario saludar a ese robot. Una vez todos los robots hayan sido saludados, y estos hayan respondido, se deja de cumplir la condición en la línea 630, lo que indica que la comunicación con todos los robots es correcta y se puede proceder. 

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/f72bac44-4c2d-4e7f-acfe-0a8591060c43)

Al manejar únicamente mensajes de tipo string es necesario que se tenga una estructura de mensaje establecida, para poder interpretar de manera correcta los mensajes que se reciben. En el caso del ejemplo, se maneja una estructura de mensaje del maestro a cada robot, y dos estructuras de mensaje del robot a cada maestro: 
* El maestro le envía únicamente el mensaje de saludo a cada robot, el cual tiene la estructura '0||INSTRUCCIONES', donde 0 corresponde a un identificador del tipo de mensaje (en este caso un saludo) y INSTRUCCIONES es un arreglo con las instrucciones que debe seguir el robot para completar la tarea. 
* El robot puede enviar mensajes de saludo y de fin de tarea. El mensaje de saludo tiene la estructura '0||NOMBRE', donde 0 representa el identificador para que el maestro lo pueda interpretar, y NOMBRE se refiere al nombre propio del robot, para poder identificar el que haya enviado el mensaje. El mensaje de fin de tarea tiene la estructura '1||NOMBRE||METRICAS', donde 1 es el identificador, NOMBRE es el nombre del robot, y métricas son las métricas que el robot midió durante la ejecución de la tarea. 

La siguiente imagen muestra el código de la función callback en el nodo maestro, en la cual se puede mostrar como se interpretan los mensajes recibidos por los robot.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/2ae6c5da-a2f1-4c4a-a372-4a8f8d547669)

Una ventaja de tener una estructura de mensajes clara y ordenada es que permite programar comportamientos más dinámicos entre robots y maestro. Un ejemplo de esto es que en caso de que cada robot le indique al maestro su posición en todo momento, el maestro pueda interpretar los mensajes y predecir si pueda ocurrir un choque entre robots, con lo que este les envíe instrucciones para evitarlo.

### Nuevos controladores
Para crear el archivo de un nuevo controlador se recomienda seguir los pasos de la interfaz en Webots (File -> New -> New Robot Controller...) y seguir los pasos que se muestran en el dialogo, con lo que tanto el archivo como la carpeta respectiva quedan creados. 
Para este punto es importante recordar que en caso de que se quiera acceder a ROS desde el controlador, es necesario que la primera línea sea una referencia al intérprete de python [3]. Una recomendación para crear controladores es la de hacer uso de un condicional if `__name__` == '`__main__`' para que solamente se ejecute el código dentro de este. Dentro de este condicional se recomienda hacer código para dos fases del comportamiento del robot: definir el estado inicial y definir el comportamiento a tiempo real.
* La definición del estado inicial consiste en definir las variables globales y constantes que se requieren para el funcionamiento correcto del robot (como valores de velocidad, nombre del robot, etc.), inicializar las métricas de desempeño en un valor inicial, definir al robot y sus componentes (como sensores y motores de las ruedas), inicializar ROS (el subscriber y el publisher al tópico especificado), entre otros. 
* Para definir el comportamiento a tiempo real es necesario definir un ciclo de ejecución que se mantenga ejecutando siempre, o por lo menos hasta que se termine de ejecutar la tarea. Eso se hace mediante el condicional de la línea 168, donde TIME_STEP es el time step básico del robot (TIME_STEP = int(robot.getBasicTimeStep)).

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/c67fa9e5-711b-440d-a872-711cb8e0e1e8)

En el caso de la tarea propuesta, se optó por manejar una variable de 'estado' para el robot, la cual indica la instrucción que está llevando a cabo en un momento dado, y así por medio de condicionales indicarle al robot las acciones a tomar.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/a54973a0-158a-4cd0-9f36-5e8701060e36)

En caso de que se busque un comportamiento más dinámico apoyado por la comunicación entre robot y nodo maestro, basta con hacer los ajustes requeridos al método epuck_callback para así interpretar adecuadamente los mensajes recibidos del maestro, y seguir las instrucciones correspondientes.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/5a59641d-c0e8-4b6c-9cb8-a5c6d3bd556c)

### Métricas de desempeño
Dependiendo del tipo de tarea, puede ser útil tomar métricas desde el nodo maestro o desde cada uno de los robots. En caso de la tarea presentada, se toman 4 métricas desde cada robot: el tiempo que se tomaron en completar la tarea, la cantidad de giros que hicieron, y la distancia total recorrida por cada rueda. Para tomar estas métricas se estableció su valor inicial de 0 al comienzo del condicional de ejecución en el controlador, y estas fueron actualizadas cada vez que ocurría una acción relevante (cada vez que giraban para la cantidad de giros y después de cada ejecución del ciclo para la distancia recorrida por las ruedas) y al final de la tarea (para el caso del tiempo total). Se recomienda a los usuarios seguir un enfoque similar en caso de que requieran tomar métricas desde el robot.

En caso de que se requieran tomar métricas desde el nodo maestro, se recomienda inicializar variables para guardarlas desde antes del llamado al método 'rospy.spin()' del método 'send_greeting', y hacer los ajustes requeridos al método 'callback', para así interpretar correctamente los mensajes recibidos de los robots y actualizar las métricas apropiadamente.

# Referencias
[1] _ROS - Robot Operating System_. Open Robotics. https://www.ros.org/

[2] _Simulating your robots with Webots_. Cyberbotics. https://cyberbotics.com/

[3] F. de la Rosa, J. C. Arroyo. (2022). Taller #1 - Introducción a ROS. 

[4] _Ubuntu Install of ROS Noetic_. Open Robotics. http://wiki.ros.org/noetic/Installation/Ubuntu

[5] _Webots User Guide Installation Procedure_. Cyberbotics. https://cyberbotics.com/doc/guide/installation-procedure

[6] _Webots User Guide Tutorial 9: Using ROS (60 Minutes). Cyberbotics. https://cyberbotics.com/doc/guide/tutorial-9-using-ros

[7] Cormen, T.H., Leiserson, C.E., Rivest, R.L., Stein, C., _Introduction to algorithms_, MIT Press, 2009.
