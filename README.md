# ABSTRACTION-Automation-System

This repository contains an object-oriented Python implementation for UMaT's new auditorium building automation system. The solution demonstrates core software engineering principles, specifically *Abstraction* and *Polymorphism*, to manage multiple automated infrastructure subsystems cleanly and scalably.

## Task Summary
The system design requires a unified structure where distinct components execute specific automation tasks while sharing common operational protocols. 

### Key Features Implemented:
* Abstraction: Built a template base class (BuildingSystem) using Python's abc module to enforce common actions.
* Abstract Methods: Declared explicit core operations required by every subsystem: start(), stop(), and status().
* Polymorphism: Grouped multiple concrete child components into a unified collection loop. This execution loop executes shared behaviors seamlessly without needing to know specific component types.
* Scalability (Open/Closed Principle): Integrated an entirely new subsystem (FireAlarmSystem) into the program configuration without altering or refactoring the main processing execution code.

## Subsystems Included
1. Air Conditioning System
2. Lighting System
3. Security System
4. Fire Alarm System





## Author

Name:Nyamekye Acquah Irene


