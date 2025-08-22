# Overview
Developing a temperature monitoring system using Raspberry Pi and Yocto. The system aims to:
- Read real-time temperature from a sensor.
- Send data to a remote server for monitoring.
- Illuminate an LED when the temperature exceeds a specific threshold.

Yocto Linux Distribution Customization: configure and tailor a Yocto-based Linux image compatible with the Raspberry Pi hardware platform. Adapt the build to include essential integrated components such as a web server and sensor drivers, ensuring full support for the target application.

Docker Containerization: package the web server into a Docker container running on the Yocto Linux platform. This lightweight container ensures streamlined deployment and broad compatibility. The Dockerfile should be designed to install all required dependencies during the build process.

Web Server & Application Deployment: design and deploy both a web server and an application server within the Docker container. Implement core functionality to host a reverse proxy server that routes requests to a Flask-based application server, capable of serving both static and dynamic HTTP content.

**Motivation:** To design a versatile and scalable IoT solution for monitoring and controlling temperature in smart environments.

![](diagram.png)

# Target Build System
**Yocto:** Selected for its modularity and robust support for custom Linux builds, enabling precise tailoring of the software stack.

# Hardware Platform
One Raspberry Pi board, a compatible temperature sensor (e.g., DS18B20), and an LED.

# Open Source Projects Used
- Yocto base platform packages: https://www.yoctoproject.org/ 
- Django framework: https://www.djangoproject.com

# Previously Discussed Content
- Yocto lectures and code related to Assignment 6
- Socket Server Programming and related functionality from Assignments 3,4,5. Modification of aesdsocket would be necessary to handle http requests
- Modification of aesdchar driver code from Assignment 8/9 to interface with Sensors.
- Modification of some of the build scripts provided for Yocto for the assignments

# New Content
- Python Web Application development
- setup and installation of PostgreSQL

# Shared Material
Leveraging previously written simple device drivers as a reference but adapting them for the current project’s unique requirements.

# Source Code Organization
- Yocto Repository: https://github.com/cu-ecen-aeld/final-project-lorsanta
- Application Code Repository: https://github.com/cu-ecen-aeld/final-project-lorsanta  

# Group Overview
lorsanta

# Schedule Page
https://github.com/users/lorsanta/projects/1
