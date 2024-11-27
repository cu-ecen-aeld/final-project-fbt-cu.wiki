# Overview

This page provides an overview of the AESD Final Project.

# Video Link

https://drive.google.com/file/d/1NE8N9gtYTboWz7VHYvMIgVlJb6OSpv0J/view?usp=sharing

# Video Outline

The video demonstrates:

* Overview and demo of the setup.
* Challenges faced throughout the project.
* Lessons Learned.

# Challenges

* Using buildroot to compile a Raspberry Pi 4B image.
* Integrating the necessary components for SPI to work.
* Integrating the necessary components for the CAN hat to work.
* Modifying the aesdsocket application to handle the new application architecture.
* Making a simple GUI in Python for the client application.

Lessons Learned

* Creating a local build for buildroot to test the can-socket application.
* Creating an application (can-socket) that manages multiple threads, socket communication between clients and the SocketCAN API.
* Learned a bit about Python GUI development with TKinter.