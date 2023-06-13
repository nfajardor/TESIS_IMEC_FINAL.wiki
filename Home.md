# Introducción al repositorio
Este repositorio consiste en un workspace de ROS (Robot Operating System) [1] y Webots (un Software de simulación) [2] que permita a los usuarios realizar pruebas en robots móviles mientras estos desarrollan tareas especificadas por el mismo, y así obtener métricas de desempeño.

# Estructura del repositorio
El directorio principal del repositorio contiene un archivo README.md (que únicamente contiene un enlace a esta wiki) y cuatro directorios: controllers, data, ros_scripts, y worlds.

## ros_scripts
Este directorio es un workspace de ROS creado mediante el comando '_catkin_make_' [3]. Los componentes relevantes de este workspace se encuentran en el directorio _scripts_ del paquete con el mismo nombre. En este se encuentran los archivos _master.py_ y _mapCreator.py_, los cuales son la base para el banco de pruebas, y dos archivos que especifican tareas de ejemplo para el sistema (_findReward.py_ y _pickReward.py_).

## controllers

## worlds

## data

# Explicación del código 

# Instrucciones de uso

# Referencias
[1] _ROS - Robot Operating System_. Open Robotics. https://www.ros.org/
[2] _Simulating your robots with Webots_. Cyberbotics. https://cyberbotics.com/
[3] F. de la Rosa, J. C. Arroyo. (2022). Taller #1 - Introducción a ROS. 