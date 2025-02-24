## LAA Architecture Overview and Code Generation Approach
Everything regarding the LAA Architecture can be found in:

https://github.com/dcuevasa/CooperativeGPT-ROS

## ROS Integration
```mermaid
graph TD;
    subgraph LAA Architecture Integration
        A1[LAA Architecture] -->|Code generation of abstracted functionality| B1[Task Module]
    end

    subgraph ROS Noetic
        B1 --> C1[Speech Node]
        B1 --> C2[Perception Node]
        B1 --> C3[Manipulation Node]
        B1 --> C4[Navigation Node]
    end
    
    subgraph Robot Communication
        C1 --> D1[ROS Driver]
        C2 --> D1
        C3 --> D1
        C4 --> D1
        D1 -->|Hardware Control| E1[Robot]
    end
```
## LAA Architecture Integration with ROS
The **LAA Architecture** integrates with an abstraction layer called the **Task Module**, which provides high-level functionality by generating abstracted task commands.

Below the ****Task Module****, **ROS Noetic** is used as the communication framework, facilitating interactions between multiple specialized nodes:

* Speech Node for voice-based interactions
* Perception Node for sensor and vision processing
* Manipulation Node for robotic arm control
* Navigation Node for movement and path planning

Each of these nodes communicates with a **ROS Driver**, which serves as the interface between the ROS system and the actual hardware. Finally, the **ROS Driver** directly controls the robot, executing commands and handling real-world interactions.


## Simulation Setup (Gazebo)
Everything regarding the Simulations can be found in:
- Pepper:
  * https://github.com/dcuevasa/pepper_robot_noetic
  * https://github.com/dcuevasa/pepper_virtual_noetic
- NAO:
  * https://github.com/dcuevasa/nao_robot_noetic
  * https://github.com/dcuevasa/nao_virtual_noetic
- ~Unitree G1:~
  * ~TBD~

## ~Testing and Evaluation~
~Everything regarding the Testing and Evaluation can be found in:~

~https://github.com/dcuevasa/CooperativeGPT-ROS~