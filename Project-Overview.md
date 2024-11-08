# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

The objective of this project is to develop a dual-port CAN device that can be accessed via network using sockets.

A Raspberry Pi 4B will be used to host the server, and will communicate through SPI to the dual-port CAN hat. Clients will then request a connection to the server through sockets and each client will be able to read and write data to each of the CAN ports. The server will be able to handle several connections and share both ports to each and every client.

![image](https://github.com/user-attachments/assets/a86bc232-5004-4676-b364-cf70c9c683eb)

For testing purposes, the two CAN ports will be set in the same network, in a loop-back mode to be able to read back the messages sent in each port.

![image](https://github.com/user-attachments/assets/0289330c-673f-41d4-b154-c5e076090d79)

# Target Build System

The project will use Buildroot as the target build system.

# Hardware Platform

* Raspberry Pi 4B (self sourced)
* Waveshare 2-CH CAN Hat (self sourced)
    * https://www.waveshare.com/wiki/2-CH_CAN_HAT

# Open Source Projects Used

* [WiringPi](https://github.com/WiringPi/WiringPi)

# Previously Discussed Content

TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.
* aesdsocket
    * Will be used as a base for the socket and threading portion of the project.

# New Content

TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.
* Use of SPI communication
* Creating a socket client

# Shared Material

* TBD

# Source Code Organization

Buildroot Repository will be hosted at [TBD]

CANSocket application code will be hosted in a repository at [TBD]

CANClient application code will be hosted in a repository at [TBD]

We request 2 additional repositories for application CANSocket and CANClient.

# Schedule Page

TBD: Include link to shared schedule wiki page below.