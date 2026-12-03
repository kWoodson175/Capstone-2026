# A Cybersecurity Framework for Collaborative Robots: Intrusion Detection and Context-Aware Command Filtering

**Team members** — Eduardo Sandoval, Katherine Woodson  
**Faculty advisor** — Dr. Vedang Chauhan

## Introduction and About the Project

This project presents a cybersecurity framework for collaborative robots (cobots). The system consists of Universal Robot’s UR7e-Series collaborative robot arm connected via Ethernet cable to a Windows host laptop that runs our Python-based proxy and Graphical User Interface (GUI) display. 
The proposed methodology is an authorization and threshold-based gateway. The proxy intercepts and parses packets on their way to the robot. IP addresses are compared to a whitelist of authorized IPs. Velocity, acceleration, and coordinates must be within our pre-configured safety thresholds. 
This approach aims to harden remote communication in cobots. Experimental validation demonstrates consistent blockage and halted movement in case of IP or motion violations. 
The results confirm that a light-weight, software solution can be used for the unique safety, performance, and availability requirements of Industrial Control Systems (ICS). 

## System Architecture and Setup

<img width="529" height="532" alt="New System map" src="https://github.com/user-attachments/assets/192316da-8d15-4d1f-b6ad-b445b9ef8649" />

[Explain how commands, robot feedback, and security alerts move between
the components shown in the diagram.]

<img width="667" height="501" alt="Hardware set-up" src="https://github.com/user-attachments/assets/870e22a2-e30c-45c4-b1c3-73929bc77121" />

![Operator interface during a test run](images/interface.png)
<img width="890" height="802" alt="Normal behavior 2026-11-17 144413" src="https://github.com/user-attachments/assets/3261530f-c97d-443f-9668-3f8285fd3f9d" />


## Demonstration Video

[Watch the project demonstration](https://REPLACE-WITH-YOUR-VIDEO-LINK)

[Briefly describe what the viewer will see the system do.]

## Project Poster and Acknowledgements
<img width="2500" height="1875" alt="UR Cobot Research Poster" src="https://github.com/user-attachments/assets/ccedfed0-1d49-4cd0-bd1c-e293095dd858" />


We’d like to acknowledge and give thanks to Dr. Vedang Chauhan for the guidance and assistance in the research and implementation of our framework.
