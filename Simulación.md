Realizaremos todas las pruebas de software en simulación para evitar así dañar el robot, agilizar los tests de software y poder ser más flexible ante posibles cambios.

En este caso utilizaremos el simulador [gazebo](https://gazebosim.org/home), en el que introduciremos los [modelos del robot en formato collada (.dae)](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/models/pibot/pibot.dae) en un [archivo sdf](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/models/sdf/pibot.sdf) para poder ejecutar el simulador y hacer aparecer (spawn) al robot en el [mundo](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/worlds/cafe.world) (para las pruebas hemos usado un café) mediante un [launcher](https://github.com/RoboticsURJC/tfg-unai/blob/main/ros2_ws/src/pibot_robot/launch/robot_sdf.launch.py).

Con este procedimiento conseguimos los siguientes resultados:

<!--![pibot in gazebo img 1](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/pibot_in_gazebo.png)-->

<!--![pibot in gazebo img 2](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/pibot_in_gazebo_2.png)-->

![pibot in gazebo img 3](https://github.com/RoboticsURJC/tfg-unai/blob/main/doc/pibot_in_bookstore.png)