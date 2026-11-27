# SAR Scout — Engineering Wiki

Welcome to the engineering documentation for SAR Scout.

This Wiki documents the design, development, and testing of a search-and-rescue system combining a ground rover with a compact aerial drone.

The purpose of this documentation is to record the engineering process behind the project, including initial concepts, CAD models, hardware decisions, software development, testing, and design improvements.

Rather than documenting only the finished product, I want to show how the system develops over time and the reasoning behind the decisions made along the way.

---

# Project Sections

## 1. Drone Development

Documentation covering the design and construction of the aerial vehicle.

- [[Drone Frame Design](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Drone-Frame-Design)](Drone-Frame-Design)
- [[Motor Selection and Mounting](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Motor-Selection)](Motor-Selection)
- [[Camera System](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Camera-System)](Camera-System)
- [[Electronics Enclosure](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Electronics-Enclosure)](Electronics-Enclosure)
- [[Battery and Power System](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Battery-System)](Battery-System)

## 2. Rover Development

Documentation covering the ground vehicle and its mechanical systems.

- [[Rover Chassis](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Rover-Chassis)](Rover-Chassis)
- [[Drive System](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Drive-System)](Drive-System)
- [[Rover Electronics](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Rover-Electronics)](Rover-Electronics)

## 3. Electronics and Hardware

Documentation of the electrical components and hardware used throughout the project.

- [[Microcontrollers](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Microcontrollers)](Microcontrollers)
- [[Sensors](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Sensors)](Sensors)
- [[Power Distribution](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Power-Distribution)](Power-Distribution)
- [[Communication Systems](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Communication-Systems)](Communication-Systems)

## 4. Software Development

Documentation of the programming and control systems.

- [[Drone Software](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Drone-Software)](Drone-Software)
- [[Rover Software](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Rover-Software)](Rover-Software)
- [[Communication and Data Transfer](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Data-Transfer)](Data-Transfer)
- [[Autonomous Navigation](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Autonomous-Navigation)](Autonomous-Navigation)

## 5. Docking System

Documentation covering the connection between the drone and rover.

- [[Docking Platform Design](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Docking-Platform)](Docking-Platform)
- [[Landing Alignment](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Landing-Alignment)](Landing-Alignment)
- [[Charging System](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Charging-System)](Charging-System)

## 6. Testing and Results

A record of experiments, performance measurements, problems, and improvements.

- [[Mechanical Testing](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Mechanical-Testing)](Mechanical-Testing)
- [[Flight Testing](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Flight-Testing)](Flight-Testing)
- [[System Integration](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/System-Integration)](System-Integration)
- [[Design Revisions](https://github.com/Dylan0Neill28/Rescue-Robot---Rover-Drone/wiki/Overview%3A-Rescue%E2%80%90Robot%E2%80%90%E2%80%90%E2%80%90Rover%E2%80%90Drone/Design-Revisions)](Design-Revisions)

---

# Engineering Documentation

Throughout development, I will include:

- Initial sketches and design concepts.
- CAD models and technical drawings.
- Component specifications and selection reasoning.
- Photographs of prototypes and assemblies.
- Testing data and observations.
- Problems encountered and solutions developed.

This documentation will evolve alongside the project as new components are designed, tested, and improved.

---

**Project Status:** In Development

**CAD Platform:** Onshape

**Code Repository:** See the repository's Code section.


## Pages

## Rover 
 - [ ] In Progress

## Drone
 - [X] In Progress