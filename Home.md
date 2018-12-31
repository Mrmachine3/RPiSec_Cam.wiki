# Raspberry Pi Surveillance Camera

### Description
This github repository contains project files related to building, programming, and deploying a Raspberyy Pi (RPi) for use as a security camera. Additionally, this unit has Adafruit's [Pan Tilt HAT][1] module that controls the angle of the [PiCamera][2]. The Raspberry Pi will host a Flask webserver that will serve a webpage that displays a live video feed and also a pan-tilt controller that will relay commands back to the Raspberry Pi to control the Pan Tilt servo mechanism. 

### Pipe Dreams:
+ Weather-proof RPi and Pan Tilt HAT enclosure
+ Record video based on motion detection 
+ Schedule job to archive images in local NAS
+ Automate post-capture image analysis to flag exceptions
+ Enable direct messaging of image exceptions
+ Remotely access webpage to view live video/image archives
+ Develop ansible playbook to automate setup of IoT device
+ Develop a web UI (user interface) that ports in all user preferences
---
[1]: https://www.adafruit.com/product/3353
[2]: https://www.adafruit.com/product/3099i
