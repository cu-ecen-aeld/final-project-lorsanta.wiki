# Overview
Developing a temperature monitoring system using Raspberry Pi and Yocto. The system aims to:
- Read real-time temperature from a sensor.
- Send data to a remote server for monitoring.
- Illuminate an LED when the temperature exceeds a specific threshold.

**Motivation:** To design a versatile and scalable IoT solution for monitoring and controlling temperature in smart environments.

![](diagram.png)

# Target Build System
**Yocto:** Selected for its modularity and robust support for custom Linux builds, enabling precise tailoring of the software stack.

# Hardware Platform
One Raspberry Pi board, a compatible temperature sensor (e.g., DS18B20), and an LED.

# Open Source Projects Used
- Yocto base platform packages.  
- Django framework  

# Previously Discussed Content
- Yocto lectures and code related to Assignment 6
- Socket Server Programming and related functionality from Assignments 3,4,5. Modification of aesdsocket would be necessary to handle http requests
- Modification of aesdchar driver code from Assignment 8/9 to interface with Sensors.
- Modification of some of the build scripts provided for Yocto for the assignments

# New Content
- Python Web Application development  

# Shared Material
Leveraging previously written simple device drivers as a reference but adapting them for the current project’s unique requirements.

# Source Code Organization
- Yocto Repository: https://github.com/cu-ecen-aeld/final-project-lorsanta
- Application Code Repository: https://github.com/cu-ecen-aeld/final-project-lorsanta  

# Group Overview
lorsanta

# Schedule Page
https://github.com/users/lorsanta/projects/1
