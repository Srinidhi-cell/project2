# Elevator Control System Using C++

A terminal-based elevator control system simulation developed using C++ and Object-Oriented Programming concepts. The project simulates multiple elevators operating across configurable floors, handling passenger requests, lift allocation and emergency scenarios.

## Overview

The system simulates an elevator controller that manages multiple lifts within a building. Users can configure the number of elevators and floors before starting the simulation.

The controller processes floor calls, assigns suitable elevators based on their position and direction, and manages passenger requests through a terminal-based interface with ASCII animations.

## Features

- **Multiple Elevator Management:** Supports up to 5 elevators and 10 floors, with configurable settings at startup.
- **Elevator Dispatching:** Assigns an appropriate elevator based on proximity, availability and direction of movement.
- **Passenger Management:** Handles multiple passengers and floor requests within each elevator.
- **Request Scheduling:** Processes floor requests in the same direction before handling requests in the opposite direction.
- **Non-Stop Mode:** Allows an elevator to travel to a requested destination without intermediate stops.
- **Overload Detection:** Supports a maximum capacity of 8 passengers per elevator and raises an alarm when overloaded.
- **Emergency Handling:** Simulates power-failure scenarios, stopping the elevator and opening its doors for passenger safety.
- **Live Status Display:** Displays elevator positions, movement status and door status through terminal-based ASCII graphics.

## Object-Oriented Architecture

The system is organised into four main classes:

| Class | Responsibility |
|---|---|
| Floor Event Generator | Generates passenger events and floor requests. |
| Elevator | Represents an individual elevator and its operations. |
| Lift Animator | Displays elevator movement using ASCII graphics. |
| Elevator Controller | Manages elevator allocation and executes the simulation. |

The `main()` function initializes and executes the elevator controller.

## Technology Stack

- **Programming Language:** C++
- **Concepts:** Object-Oriented Programming, STL
- **Libraries:** iostream, vector, algorithm, conio.h, chrono, thread, limits, ctime
- **Development Tools:** MinGW, CMake, Visual Studio Code

## Sample Output

The simulation displays a terminal-based representation of the lift building along with the final elevator status, including floor position, movement status and door state.

## Limitations

- Terminal-based output with limited graphical representation.
- No real hardware integration or physical elevator controls.
- Elevator buttons and passenger interactions are simulated through keyboard input.

## Future Enhancements

The system can be extended to interface with a microprocessor through input/output ports, enabling integration with real elevator hardware and sensors.

## Project Objective

To design and develop a software-based elevator control system using C++ and object-oriented programming concepts, providing a foundation for understanding elevator scheduling, request handling and control logic.
