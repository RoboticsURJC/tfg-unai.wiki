## Simulación del mundo y del robot

Realizaremos todas las pruebas de software en simulación para evitar así dañar el robot, agilizar los tests de software y poder ser más flexible ante posibles cambios.

En este caso utilizaremos el simulador [gazebo](https://gazebosim.org/home), en el que introduciremos los [modelos del robot en formato collada (.dae)](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/models/pibot/pibot.dae) en un [archivo sdf](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/models/sdf/pibot.sdf) para poder ejecutar el simulador y hacer aparecer (spawn) al robot en el [mundo](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/worlds/cafe.world) mediante un [launcher](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/launch/robot_sdf.launch.py).

Con este procedimiento conseguimos los siguientes resultados:

![pibot in gazebo img 3](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/pibot_in_bookstore.png)



## Reorganizacion y cambios en el mundo

Para una meyor semejanza al entorno de un supermercado, se modelaron varios [carteles de colores fácilemnte distinguibles](https://github.com/RoboticsURJC/tfg-unai/tree/main/ros2_ws/src/pibot_robot/models/signs) para una mejor distinción usando métodos de visión artificial utilizando como sensor la cámara:

![fluorescent signs](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/fluorescent_signs.png)

Para hacer que el mundo se parezca más al de un supermercado, redistribuiremos las estanterías y posicionaremos los carteles de la siguiente manera:

![redistributed bookstore](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/redistributed_bookstore_world.png)
