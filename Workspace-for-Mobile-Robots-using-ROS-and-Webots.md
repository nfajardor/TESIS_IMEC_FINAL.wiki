# Introduction to the repository
This repository consists of a ROS (Robot Operating System) [1] and Webots (a simulation software) [2] workspace that allows users to perform tests on mobile robots while they develop tasks specified by them, and thus obtain performance metrics.

This project was carried out using the following software and operating system distributions:
*ROS Noetic
*Webots 2023a
*Ubuntu 20.04

# Repository structure
The main directory of the repository contains a README.md file (which only contains a link to this wiki) and four directories: controllers, data, ros_scripts, and worlds.

##ros_scripts
This directory is a ROS workspace created using the '_catkin_make_' command [3]. The relevant components of this workspace are located in the _scripts_ directory of the package with the same name. This contains the files _master.py_ and _mapCreator.py_, which are the basis for the workspace, and two files that specify example tasks for the system (_findReward.py_ and _pickReward.py_).

## controllers
This is one of the two directories that are automatically created when creating a project in Webots. This is where all the controllers created by the user in this software are automatically saved. Every time one of these is created, its own directory is created for each controller that contains its file. In the case of this repository, there are two controllers created: _epuck-pick-rewards_ and _testing-movement_.

##worlds
This is the other directory that is created automatically when creating a project in Webots. This contains the files with a .wbt extension that are used by this software to build the worlds on which the behaviors are simulated. In the case of this repository there are two worlds: _testing.wbt_ and _webots.wbt_.

## data
This is a directory created to store the relevant information of the worlds created by the testbed. It consists of a text file _mapList.txt_ that contains a list of all the saved maps and for each of these, a _.json_ file that contains its properties:
* 'map' indicates the basic structure of the map (the coordinates on the grid that have obstacles).
* 'bot_configs' contains a list of all the robot configurations available for that map (each is a list of robots that has its name, coordinates and orientation).
* 'rwd_configs' contains a list of all available reward configurations for that map (each with a list of rewards that has its coordinates).

# Instructions for use
Below are the instructions for use of the workspace:

## Software installation
On a machine with an Ubuntu 20.04 operating system:
* Install ROS Noetic following the instructions at: http://wiki.ros.org/noetic/Installation/Ubuntu. [4]
* Install Webots following the instructions present at: https://cyberbotics.com/doc/guide/installation-procedure. [5]

To ensure compatibility between ROS and controllers in Webots, it is necessary to install the webots_ros package following the instructions at https://cyberbotics.com/doc/guide/tutorial-9-using-ros [6].

Additionally, if you want to manage robot controllers written in Python, you may encounter errors when importing the _rospy_ package into the controller. To solve this, simply copy the contents of the 'dist-packages' directory found in the path: '.../ros/noetic/lib/python3/' (it is necessary to have the display of hidden files enabled) and paste them into the '.../webots/lib/controller/python/' directory, where '.../' represents the path to the ROS and Webots installation directories.

Once this is done, this repository should be downloaded by any convenient method.

## Using the workspace
Below are the steps to follow to use the workspace.

### Initialize the project
To initialize the project it is necessary to open a terminal and go to the 'ros_scripts' directory. When you open the terminal you will find yourself in the directory './Home/USER_NAME/', where USER_NAME is the name of the user of the active session on the computer. To locate yourself in the target directory, simply navigate through the file system from the terminal using the commands _'ls'_ to view all the documents and files present in the current directory and _'cd X'_ to enter the directory is present in the current directory, or go up one level in the file system in case of using the _'cd ..'_ command.

Once you are in the 'ros_scripts' directory, you must execute the _'roscore'_ command to initialize ROS and then open a new terminal and place it in the same directory. Once this is done, in the new terminal write the commands _'source devel/setup.bash'_ and _'rosrun scripts master.py'_, which will turn the terminal into an options menu to be able to use the workspace.

### Task execution
Once the interactive menu is open, you can see three options: Edit a world, do a task, exit the application. To execute a task you need to select the second option, so simply type the number '2' and press the 'enter' key. This will take you to a new menu listing all the tasks currently defined in the workspace. To execute the desired task, simply type its number and press the 'enter' key to begin executing the selected task. The immediate steps to follow depend on the way the task is defined by the user (see 'Task definition and connection with ROS' section). In the case of the proposed example, these immediate steps are based on selecting a map, configuring existing robots and rewards, or creating these elements to use in the test.

Once these steps are completed in the terminal, it is necessary to open Webots. To do this, simply open it through the Ubuntu interface or in a new terminal write the command _'webots'_. Since this software automatically opens the last open world when it starts, the first time this process is carried out it is necessary to manually open the file _'webots.wbt'_ from Webots. This will mean that from that moment on, and until another world is manually opened, every time Webots is opened, the world file in use by the current task will be used.

If you want to execute another task, or use a different map/robots/rewards configuration for the same task, it is necessary to close webots, stop the execution of the task from the terminal (in which you used the command _'rosrun scripts master. py'_) using the key combination 'Ctrl + C' and later 'Ctrl + Z' (the latter in case it doesn't stop with just the first), and finally run the command _'rosrun scripts master.py again '_ in order to start again with the menu and follow the steps already established.

Using the workspace for a long time may cause connectivity errors between the 'master.py' script and the controllers, which can be resolved by closing all terminals and repeating the initialization and execution process.

### World creation and editing
The workspace allows the creation of worlds, or maps, that can be used as environments to evaluate the performance of robots while they carry out the proposed tasks. These maps consist of matrices of 1s and 0s that represent positions of obstacles or empty spaces, respectively. Parallel to this, the definition of robot configurations (a list of robots with initial coordinates and orientation for each one) and static rewards (list of reward coordinates) is allowed.
From the interactive menu that is displayed when executing the command _'rosrun scripts master.py'_ in the terminal, option '1' must be selected to enter the map creation and editing menu.

#### Create a new map
The method used to create the map is based on Prim's algorithm to create a minimum spanning tree (MST) in a graph [7], but making some changes to give more variability to the created maps. The implemented algorithm has the following steps:
1. Create a graph with only vertices. For simplicity, it can be thought that the vertices are arranged in a rectangle of _w_ vertices wide by _h_ vertices high.
2. Add axes by connecting adjacent vertices horizontally and vertically (not diagonally).
3. Translate the graph into a matrix of natural numbers of size _2*w-1_ with a 0, and adjacent cells (horizontally or vertically, not diagonally) represent the axes and are marked with a random weight between 1 and the size of the matrix. The remaining cells (those with the two odd coordinates) are marked 1.
4. Select a random vertex in the matrix (cell with both coordinates even) and add it to the tree.
5. Find a list with tentative axes to add. To find this list of tentative axes, all axes connected to the vertices of the tree that are not yet part of it are analyzed. If that edge connects to a vertex that is not part of the tree, it is added to the list of tentative edges. If it connects to a vertex within the tree, a probability test is performed and if passed, the axis is added to the list. This is done in order to generate cycles in the tree, so that the environment created is not a perfect maze but rather has greater variability.
6. Find the least weight axle in the list of tentative axles.
7. Add that axis and the vertex it connects to (in case it is not already connected to the tree) to the tree. The cell corresponding to the added axis is marked with a 0.
8. Repeat steps 5 to 7 until all vertices are in the tree.
9. For all remaining axes in the graph, mark their corresponding cell in the matrix with a 1. This results in a matrix of 1s and 0s where 1 represents that there is an obstacle at that position and 0 represents that there is none. nothing.

To create a map, simply select option '1' again, which will begin a dialog asking about the parameters of the world to be created: width, height, probability of cycles, and weight of obstacles in odd coordinates. The width and height parameters represent the _w_ and _h_ values of the vertex grid in step 1 of the map. The cycles probability parameter indicates the probability used in the test in step 6 to add cycles to the tree. Finally, the obstacle weight parameter in odd coordinates represents the probability of each obstacle in cells with both odd coordinates of changing into an empty space.

Once this is finished, the user is asked to enter a name for the newly created map, thus persisting its information in memory.

#### Edit a map
To edit a pre-existing map, simply select option '2' in the map menu that opens after selecting option '1' in the testbed's main menu.

Once in the map editing menu, the user is presented with the list of maps that are currently in memory, and is asked to select the map to edit.

Once this is selected, the user can perform two types of editing on the map: add robot configurations or add reward configurations. Additionally, there are options to view previously added configurations.

Selecting any of the editing options prompts the user for the method of adding these settings, whether it is a random or manual addition. For both cases, the number of elements to be added to the configuration is requested. In the case of the manual, the coordinates of each of the elements (whether robot or reward) must be added manually and, in the case of the robot, the initial orientation (North, South, East or West).

## Definition of new tasks
Below are recommended instructions so that users can make the required changes to the code to fit their needs.

To create a new task, it is recommended to create a new python file in the 'scripts' directory of the package with the same name in the ros_scripts workspace in which all the code relevant to the task is developed. At this point it is important to remember that the first line must be a comment that references the address to the Python interpreter, in case ROS packages are going to be used in that script:

 ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/9446af30-0129-40b9-956c-9800cbad1987)

To execute this new task it is necessary to make some adjustments to the 'master.py' script code:

* Import the task to the file. In the example presented, the pickRewards task was defined as a class to keep the code organized. In line 9 of the previous figure you can see how to define a class in python. To import the task in this case it is necessary to write the line _'from FILE_NAME import CLASS_NAME'_. Since the example task is located in a file called pickRewards.py and contains the class PickRewards, the line to write would be _'from pickRewards import PickRewards'_ (line 6):

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/f758e257-44b2-4662-96c3-8d98469079b1)
 

* Add the option to the console menu and call the task to start its execution. To carry out this process it is necessary to make two changes to the code in the master.py file. First, change the text that prints on line 36 to add the new task name. By convention, and to maintain order in the menu, it is recommended to add the following to the end of the character string that enters as a parameter to 'print': '\nX - TASK NAME', where X represents the task number ( would be the number of the previous task added 1) and TASK NAME would be the desired name for the task. The other change would be that between lines 44 and 45 it is necessary to add the code so that the task is called to execute when the user checks the appropriate option. The change is simply adding a new line 'elif' in which the condition "option == 'X'" is evaluated, where X is the task number, in string form, and in the code that is executed when the condition is met, just make the execution call. In our case, it is enough to call the constructor of the corresponding class of the task, which will automatically execute the '__init__`(self)' method defined within this:

  ![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/45423588-f9c9-49dc-ab7f-0c86978dc17f)

Now the structure of the PickRewards class will be explained to give the user ideas on how he can define the tasks that he wants to solve.

The main method of the PickRewards class is the '__init__`(self)' method, which is automatically executed when the constructor is called from the master.py file. This is defined by two sections: creating class attributes (lines 645 - 662) and calling supporting methods (lines 666 - 675).

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/8c770a61-c180-459c-8802-1b3c9466abf5)

Class attributes are global variables (which can be accessed from any method of the class) that are used to store information required by more than one method. In our case there are a couple of variables with the paths to important directories within the project file system, information about the map and locations of the robots/rewards, the name of the controller that the robots are going to use, arrangements with the publishers and used ROS subscribers, among others.

The call to supporting methods is done to keep the code more readable and easier to understand, as well as making it easier for changes to be made in the future.
* The 'set_up_task()' method is responsible for defining everything necessary for the task and saving that information in the global attributes. In our case, this is done by calling more supporting methods: first to select the map to use and the robot/reward configurations, and then the process of calculating the route and instructions to follow for each robot.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/535b3aa5-a489-4707-a365-8da909326122)

In itself, it is recommended that everything related to the definition of tasks be done in this method, and calling support methods. If you want to perform tasks that require elements in the world different from those already established, such as other types of obstacles, more than one type of reward, or having more than one type of robot (whether in model or task to be performed), you It is recommended that you make the appropriate changes in this method instead of changing the contents of the mapCreator.py file, as it is simpler.

* The 'write_world_file()' method is responsible for writing the 'webots.wbt' file that will be used by the simulation software to build the world. In the case of the example, this file is written in four parts. First, the models to be used are imported from the cyberbotics repository and adjustments are made to the arena (it is the floor of the world, we want it to have the appropriate size and properties), the lights of the world (so that the simulation looks well), and the point of view (so that it is located at an appropriate height and orientation to be able to see the entire arena. Second, the obstacles are placed in the appropriate positions on the map (in this case wooden boxes are used as obstacles Third, the rewards are placed in the appropriate positions (in this case green point lights are used). Finally, the robots and all relevant elements such as additional sensors and the controller to be used are placed.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/318c157d-1085-4080-917d-7d03f1d4b2fa)

In case the task requires major changes to the world, as mentioned above, it is necessary to make the relevant changes here. Some examples of useful changes could be:
1. Change the material properties of the sand (RectangleArena) and the obstacles to a solid color without shadows or brightness to carry out tests with cameras on the robots.
2. Add new lines to add robots in case you want them to not all have the same behavior, which would change the controller of the new robot.
3. Add another type of reward, whether positive or negative, and represent it differently (such as a different color or even a solid object).
4. Add a new type of sensor to the robot, so it is necessary to define its type, position, orientation, among other parameters.
It is highly recommended that before making changes to this method, manual tests are carried out in the simulator where the new components are tested and thus observe the changes in the world file to have a guide on how to plan and automate these changes.

* The 'initialize_ros()' method lays the foundations for the communication of this script and each of the robots that will be in the world. This method starts by initializing a node called 'master', and then creating a topic for each robot present in the world, for which both it and the respective robot can publish and subscribe to string type messages. The following images show the code of the method, and a graph that represents the topics for a test with three robots:

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/55b1c154-3648-425c-bb8a-03d349976d72)
![WhatsApp Image 2023-06-16 at 03 39 26](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/56e84cb9-d3bc-4306-a345-2382989cc965)

* Finally, the 'send_greeting()' method is responsible for giving a 'greet' to each of the robots. This is done by sending a message with a defined structure. When the robot controller interprets this message, it sends a greeting back which, when interpreted, indicates that it is no longer necessary to greet that robot. Once all robots have been greeted, and they have responded, the condition on line 630 is no longer met, which indicates that communication with all robots is correct and we can proceed.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/f72bac44-4c2d-4e7f-acfe-0a8591060c43)

When handling only string type messages, it is necessary to have an established message structure in order to correctly interpret the messages received. In the case of the example, one message structure is handled from the master to each robot, and two message structures from the robot to each master:
* The master sends only the greeting message to each robot, which has the structure '0||INSTRUCTIONS', where 0 corresponds to an identifier of the message type (in this case a greeting) and INSTRUCTIONS is an arrangement with the instructions that the robot must follow to complete the task.
* The robot can send greeting and end-of-task messages. The greeting message has the structure '0||NAME', where 0 represents the identifier so that the teacher can interpret it, and NAME refers to the robot's own name, so that the one who sent the message can be identified. The task end message has the structure '1||NAME||METRICS', where 1 is the identifier, NAME is the name of the robot, and metrics are the metrics that the robot measured during the execution of the task.

The following image shows the code of the callback function in the master node, in which it can be shown how the messages received by the robots are interpreted.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/2ae6c5da-a2f1-4c4a-a372-4a8f8d547669)

An advantage of having a clear and orderly message structure is that it allows more dynamic behaviors to be programmed between robots and master. An example of this is that if each robot tells the teacher its position at all times, the teacher can interpret the messages and predict whether a collision between robots may occur, thus sending them instructions to avoid it.

### New Controllers
To create a new controller file, it is recommended to follow the steps in the interface in Webots (File -> New -> New Robot Controller...) and follow the steps shown in the dialog, thus creating both the file and the the respective folder are created.
For this point it is important to remember that if you want to access ROS from the controller, it is necessary that the first line be a reference to the python interpreter [3]. A recommendation for creating controllers is to use a conditional if `__name__` == '`__main__`' so that only the code within it is executed. Within this conditional it is recommended to make code for two phases of the robot's behavior: defining the initial state and defining the real-time behavior.
* The definition of the initial state consists of defining the global variables and constants that are required for the correct operation of the robot (such as speed values, name of the robot, etc.), initializing the performance metrics to an initial value, defining the robot and its components (such as sensors and wheel motors), initialize ROS (the subscriber and the publisher to the specified topic), among others.
* To define real-time behavior, it is necessary to define an execution cycle that always runs, or at least until the task is finished executing. This is done using the conditional on line 168, where TIME_STEP is the basic time step of the robot (TIME_STEP = int(robot.getBasicTimeStep)).

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/c67fa9e5-711b-440d-a872-711cb8e0e1e8)

In the case of the proposed task, it was decided to manage a 'state' variable for the robot, which indicates the instruction it is carrying out at a given moment, and thus, through conditionals, indicate to the robot the actions to take. .

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/a54973a0-158a-4cd0-9f36-5e8701060e36)

In case you are looking for a more dynamic behavior supported by the communication between the robot and the master node, it is enough to make the required adjustments to the epuck_callback method in order to properly interpret the messages received from the master, and follow the corresponding instructions.
waves.

![image](https://github.com/nfajardor/TESIS_IMEC_FINAL/assets/53888011/5a59641d-c0e8-4b6c-9cb8-a5c6d3bd556c)

### Performance Metrics
Depending on the type of task, it may be useful to take metrics from the master node or from each of the robots. In the case of the presented task, 4 metrics are taken from each robot: the time it took to complete the task, the number of turns they made, and the total distance traveled by each wheel. To take these metrics, their initial value was set to 0 at the beginning of the execution conditional in the controller, and these were updated every time a relevant action occurred (every time they turned for the number of turns and after each execution of the loop for the distance traveled by the wheels) and at the end of the task (in the case of total time). Users are recommended to follow a similar approach in case they require taking metrics from the robot.

In case metrics are required to be taken from the master node, it is recommended to initialize variables to save them before calling the 'rospy.spin()' method of the 'send_greeting' method, and make the required adjustments to the 'callback' method, to thus correctly interpret the messages received from the robots and update the metrics appropriately.

# References
[1] _ROS - Robot Operating System_. Open Robotics. https://www.ros.org/

[2] _Simulating your robots with Webots_. Cyberbotics. https://cyberbotics.com/

[3] F. de la Rosa, J. C. Arroyo. (2022). Workshop #1 - Introduction to ROS.

[4] _Ubuntu Install of ROS Noetic_. Open Robotics. http://wiki.ros.org/noetic/Installation/Ubuntu

[5] _Webots User Guide Installation Procedure_. Cyberbotics. https://cyberbotics.com/doc/guide/installation-procedure

[6] _Webots User Guide Tutorial 9: Using ROS (60 Minutes). Cyberbotics. https://cyberbotics.com/doc/guide/tutorial-9-using-ros

[7] Cormen, T.H., Leiserson, C.E., Rivest, R.L., Stein, C., _Introduction to algorithms_, MIT Press, 2009.