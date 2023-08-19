# Overview
In this project will implement a motion detection app and a module from scratch, using a passive infrared sensor \
A cli app will report any signals captured from the IR sensor, via a char linux driver that will communicate with the sensor leveraging raspberrypi's GPIO

```mermaid
flowchart LR
sensor((IR sensor))
driver(IR driver)
app(App)
pi(Raspberry PI)
pi(Raspberry PI)---sensor;
pi-.interrupt.->driver;
driver<-.read status.-app;
```

# Target Build System
[Buildroot 2023.05.x](https://github.com/buildroot/buildroot/tree/2023.05.x)

# Hardware Platform
[Raspberry PI 4 - Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) \
[PIR Sensor HC-SR501](https://components101.com/sensors/hc-sr501-pir-sensor) \
![](https://maker.pro/storage/EzxREB4/thumb/EzxREB4bXOA0oJSqedw9TS24cUz9bPJPFpcdVldA.jpeg)
# Open Source Projects Used
N/A

# Previously Discussed Content
Will use a modified version of buildroot-rpi from buildroot-assignments-base to support raspberry pi 4

# New Content
This project will incorporate hardware interrupts

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-erammos   \
Application code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-erammos


## Team project members:
N/A

# Schedule Page
https://github.com/users/erammos/projects/3