VoiceFW is a framework for integrating Alexa custom skills with Connected Devices like BB8 Sphero, BeagleBone Black etc.,

Below diagrams depicts the system flow

![](https://layerstak.files.wordpress.com/2017/10/bb8-alexa.jpg)

## Technology Stack

1. Alexa Service Layer
* Nginx Load Balancer - hosts SSL
* Spring Boot containerized images
* Kubernetes on Google Cloud Platform

2. Device Driver
* Cylon Node JS library
* Express REST API
* Hosting on Raspberry PI with BLE

3. Alexa Custom Skills
* AWS Alexa custom skill definition