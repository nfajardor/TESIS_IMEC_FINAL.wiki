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

## Descarga del repositorio

## Uso del banco de pruebas 

### Inicializar el proyecto 

### Creación y edición de mundos

### Definición de tareas y conexión con ROS

# Referencias
[1] _ROS - Robot Operating System_. Open Robotics. https://www.ros.org/
[2] _Simulating your robots with Webots_. Cyberbotics. https://cyberbotics.com/
[3] F. de la Rosa, J. C. Arroyo. (2022). Taller #1 - Introducción a ROS. 
[4] _Ubuntu Install of ROS Noetic_. Open Robotics. http://wiki.ros.org/noetic/Installation/Ubuntu
[5] _Webots User Guide Installation Procedure_. Cyberbotics. https://cyberbotics.com/doc/guide/installation-procedure
[6] _Webots User Guide Tutorial 9: Using ROS (60 Minutes). Cyberbotics. https://cyberbotics.com/doc/guide/tutorial-9-using-ros
