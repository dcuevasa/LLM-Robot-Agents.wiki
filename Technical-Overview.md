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