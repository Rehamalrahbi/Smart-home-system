Smart Home System

A C++ console application that simulates a small smart home: rooms with lights, a smart door lock that needs WiFi and a PIN, and a security system. It was built for the OOP Course Project 2026.

Team
Student	Part
Reham Ibrahim Alrahbi (24-0121)	Student A or B (see "Who wrote what")
Tasnim Nasser Almabsali (24-0075)	Student A or B (see "Who wrote what")
Features
Smart lighting: two rooms, each with a color light. Brightness is limited to 0-100.
Door security: a smart door lock protected by a private PIN. It also needs a WiFi connection before it can be unlocked.
Security system: arm the house (locks the door) and disarm it with the PIN.
Error handling: wrong values, wrong PIN, missing WiFi, wrong menu choice and wrong device number are all handled with exceptions.
Status report: shows the state of both lights and the door.
OOP concepts used
Concept	Where
Encapsulation	brightness and color are private. They are read and changed only through getters and setters.
Constructors and destructors	Every class prints a message when it is built and destroyed, so the order is visible.
Inheritance 1 (single)	Light inherits from Device
Inheritance 2 (multilevel)	Device -> Light -> ColorLight
Inheritance 3 (multiple, hybrid, virtual base)	SmartDoorLock inherits from DoorLock and Connectable. Device is a virtual base class, so there is only one copy of it.
Composition	SmartHome has two ColorLight objects and a SecuritySystem. SecuritySystem has a SmartDoorLock.
Exception handling	throw, try, catch and rethrow with invalid_argument, runtime_error and out_of_range
Class overview
Device                      base class: name and ON/OFF state
 |-- Light                  adds brightness (0-100)
 |    '-- ColorLight        adds a color
 '-- DoorLock               adds a private PIN
Connectable                 WiFi connection (virtual base: Device)
SmartDoorLock               DoorLock + Connectable
SecuritySystem              has a SmartDoorLock, can be armed or disarmed
SmartHome                   has 2 ColorLights and a SecuritySystem
Who wrote what
Part	Classes
Student A	Device, Light, ColorLight
Student B	DoorLock, Connectable, SmartDoorLock, SecuritySystem, SmartHome, main
How to build and run
bash
g++ Main.cpp -o smarthome
./smarthome

The program shows a menu, runs one action and exits. Run it again for the next action.

Menu
Choice	Action
1	Arm the security system (locks the door)
2	Unlock the door with the PIN (default PIN: 1234)
3	Connect the door to WiFi
4	Set the living room brightness (0-100)
5	Set the bedroom brightness (0-100)
6	Print the report
7	Show one device by number (0 = living room, 1 = bedroom, 2 = door)
Example output

Choice 6:

Report
Living Room | OFF | 50% | White
Bedroom | OFF | 50% | White
Security: DISARMED
Front Door | LOCKED | WiFi: OFF

Choice 4, then 150:

Invalid value: Brightness must be between 0 and 100

Choice 2 (WiFi is still off):

[log] Door is not connected to WiFi
Cannot do that: Door is not connected to WiFi

At the start of every run you will also see the constructor messages (parent first, then child), and at the end the destructor messages in reverse order.

Exceptions
Exception	When
invalid_argument	Brightness outside 0-100, wrong PIN, menu choice outside 1-7
runtime_error	Unlocking while the door is not connected to WiFi
out_of_range	Device number that does not exist
Limitations
The program simulates a smart home. It does not control real devices.
The "alarm" is only a state (ARMED or DISARMED). There is no siren.
Each run performs one action. A loop can be added later.
Updates

The project is updated after each lecture. New topics are added on top of the existing code.
