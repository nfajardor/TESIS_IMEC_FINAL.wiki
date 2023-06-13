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
El método usado para la creación del mapa se basa en una implementación del algoritmo de Prim para crear un árbol de recubrimiento mínimo (MST) en un grafo [7]. El algoritmo implementado cuenta con los siguientes pasos:
1. Crear un grafo con solo vértices. Por simplicidad se puede pensar que los vértices están ordenados en un rectángulo de _w_ vértices de ancho por _h_ vértices de alto.
2. Agregar ejes conectando vértices adyacentes horizontal y verticalmente (no diagonalmente).
3. Traducir el grafo a una matriz de números naturales de tamaño _2*w-1_ X _2*h-1_, donde cada una de las celdas que tengan ambas coordenadas pares (dado que estas inicien en 0) representa un vértice y es marcada con un 0, y las celdas adyacentes (horizontal o verticalmente, no diagonal) representan 
Para crear un mapa basta con seleccionar la opción '1' nuevamente, lo que comenzará un diálogo en el que se preguntan por los parámetros del mundo a crear: width, height, probabilidad de ciclos, y peso de obstáculos en coordenadas impares. Los parámetros width y height representan indirectamente el ancho y el alto de la cuadrícula del mapa respectivamente. El valor del ancho y alto reales del mundo son dos veces el valor del parámetro respectivo y restando uno. El parámetro probabilidad de ciclos 



### Definición de tareas y conexión con ROS

### Creación de nuevos controladores


# Referencias
[1] _ROS - Robot Operating System_. Open Robotics. https://www.ros.org/
[2] _Simulating your robots with Webots_. Cyberbotics. https://cyberbotics.com/
[3] F. de la Rosa, J. C. Arroyo. (2022). Taller #1 - Introducción a ROS. 
[4] _Ubuntu Install of ROS Noetic_. Open Robotics. http://wiki.ros.org/noetic/Installation/Ubuntu
[5] _Webots User Guide Installation Procedure_. Cyberbotics. https://cyberbotics.com/doc/guide/installation-procedure
[6] _Webots User Guide Tutorial 9: Using ROS (60 Minutes). Cyberbotics. https://cyberbotics.com/doc/guide/tutorial-9-using-ros
[7] Cormen, T.H., Leiserson, C.E., Rivest, R.L., Stein, C., _Introduction to algorithms_, MIT Press, 2009.
