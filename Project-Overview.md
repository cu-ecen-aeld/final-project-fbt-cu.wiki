# Overview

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

* None for the moment

# Previously Discussed Content

* aesdsocket
    * Will be used as a base for the socket and threading portion of the project.

# New Content

* Use of SPI communication
* Creating a socket client with a GUI in python

# Shared Material

* None for the moment

# Source Code Organization

Buildroot configuration will be hosted in a repository at https://github.com/fbt-cu/final-project-buildroot

CANSocket application code will be hosted in a repository at https://github.com/fbt-cu/final-project-can-socket

CANClient application code will be hosted in a repository at https://github.com/fbt-cu/final-project-can-client


# Schedule Page

[Schedule Page](https://github.com/users/fbt-cu/projects/1/views/1?groupedBy%5BcolumnId%5D=146550199)

# Student Video Demos

[Video Demo](https://github.com/cu-ecen-aeld/final-project-fbt-cu/wiki/Final-Project-Video)