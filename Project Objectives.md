## Project Objectives:
+ Deploy a Raspberry Pi with a Pan Tilt HAT
  + <s>Program script to control pan-tilt hardware</s>
  + Add scheduled job to run servo control script 
  + Enable logging of servo status and/or script errors, including current positions
  + Enable automated messaging of raspberry pi pan-tilt hardware status
+ Capture pictures/video at set intervals throughout a 24 hour period
  + Program script to control pi camera hardware
  + Add scheduled job to run camera script in image capture mode 
  + Add scheduled job to run camera script in video capture mode
  + Enable logging of camera status, and/or script errors, including current capture setting 
  + Add scheduled job to archive images and video
  + Add scheduled job to delete archived images and video
  + Enable automated messaging of raspberry pi storage status
+ Deploy a webservice to locally stream video feeds to a webpage
  + Program script to serve webpages
  + Program script to control pan-tilt hardware via a web interface
  + Add scheduled job to run web application script
  + Enable logging of web app service status, and/or script errors,
  + Enable automated messaging of web app service status
+ Program setup shell script: 
  + To enable cron job logging
  + To add microservice admin user
  + To add networking rules
---
### Pipe Dreams:
+ Weather-proof RPi and Pan Tilt HAT enclosure
+ Record video based on motion detection 
+ Schedule job to archive images in local NAS
+ Automate post-capture image analysis to flag exceptions
+ Enable direct messaging of image exceptions
+ Remotely access webpage to view live video/image archives
+ Develop ansible playbook to automate setup of IoT device

