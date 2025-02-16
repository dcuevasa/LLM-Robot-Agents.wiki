# Welcome to the LLM-Robot-Agents Wiki! 🎓🤖

This wiki serves as the central hub for all documentation related to the thesis project. Here, you'll find everything from installation instructions to technical explanations and development progress.


## 📌 About This Project  
This project explores **Large Language Model-Augmented Autonomous Agent** and their integration with real-world robotic platforms, including **Pepper, NAO, and Unitree G1**. The goal is to develop intelligent cooperative agents capable of interacting effectively in diverse environments.


## 🚀 Roadmap  
```mermaid
graph TD;
    subgraph LAA Architecture
        A1[Review LAA Architecture] --> A2[Define Technical Requirements]
        A2 --> A3[Implement Basic LAA Code]
        A3 --> A4[Initial LAA Testing]
        A4 --> A5[Refine LAA]
    end

    subgraph Pepper
        B1[Set Up Pepper's Simulation] --> B2[Adapt SinfonIA framework for Multi-Pepper]
        B2 --> B3[Test with 2 Peppers]
        B3 -->|Join LAA| B4[Integrate LAA with Gazebo] 
        B4 --> B5[Automate Task Generation]
        B5 --> B6[Analyze Performance Metrics]
    end

    subgraph NAO
        C1[Set Up NAO Simulation] --> C2[Adapt SinfonIA framework for NAO]
        C2 -->|Join LAA| C3[Adapt LAA for NAO]
    end

    subgraph Unitree G1 
        D1[Set Up G1 Simulation] --> D2[Adapt SinfonIA framework for G1]
        D2 -->|Join LAA| D3[Adapt LAA for G1]
    end

    subgraph Joins
        C3 -->|Join NAO & G1| J1[Compatibility Testing]
        D3 --> J1
        J1 --> J2[Compare Multi-Robot Performance]
    end

    subgraph Finish
        J2 -->|Final Merge| F1[Finalize Documentation]
    end
```


## 📂 Wiki Structure  
This wiki is divided into the following sections:

### 🔧 Getting Started  
Everything you need to set up and run the project.  

### 🏗️ Technical Overview  
A deep dive into the project's architecture, code structure, and methodologies.  

### 🤖 Robots  
Documentation for each robotic platform used in this project.  

### 📄 Documentation  
Details on the LAA approach, ROS integration, and other technical aspects.  

### ~🌍 Contributing~
~Guidelines for collaboration, issue reporting, and feature requests.~  
