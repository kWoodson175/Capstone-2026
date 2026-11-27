## A Cybersecurity Framework for Collaborative Robots: Intrusion Detection and Context-Aware Command Filtering

This is a cybersecurity gateway for **Universal Robot cobots**. It filters incoming connections for authorized IPs and valid, safe motion commands.

## Project Files
- **live_display.py**: Run this to start project. Handles live dashboard values and visual warnings. Starts proxy

- **URobot_proxy.py**: Listens on ports, performs authorization and validation checks, forwards or blocks packets for the robot.

- **security_policy.py**: Holds the safety threshold values and functions used by the proxy.

- **GUI_framework.py**: Controls what the dashboard looks like. (Text size, color, formatting, etc.)

## Getting Started
Follow this link to the github repositiory:
https://github.com/kWoodson175/Capstone-2026/tree/main

Download the four main project files and any of the motion codes to test.
# Safe motion codes
>ROBOT_IP needs to be changed to the IP of the _user's cobot_. 
- **box_move.py**: Makes a small square (0.2 meter) in the X and Y directions
- **movement_rtde.py**: Uses both movement types (moveL, & moveJ) to move in each direction and each joint individually

>_movement_rtde has only been used in simulation and not an actual cobot_
- **simple_pick_place.py**: Performs a pick and place operation. Requires Gripper.script to close/open a Robitiq Gripper attachment
>_Gripper.script does not work in UR simulations_

# Unsafe Violation tests
>ROBOT_IP needs to be changed to the IP of the _user's cobot_. 

All code marked as "unsafe" are violation simulations to demonstrate the security functionality of our framework.

## Requirements
**Libraries**
- python 3.11.5
- ur_rtde
- PyQt5

**Programs**
- VS Code
- Powershell

## Known issues
After an emergency stop, robot exhibits different behaviors depending on the cause of the stop
>_Manual Stop_: Program **paused**. When resumed, program picks up where it left off. It may behave abnormally after stop

> _Motion violation stop_: Robot does **not** pick up where it left off. New motion code must be sent after resuming  

>_IP violation stop_:  Unauthorized connection dropped, no emergency stop initiated. No need to press resume.
