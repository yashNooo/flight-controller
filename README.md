# Flight Controller

A custom-designed drone flight controller PCB built around the **STM32F405RGT6 microcontroller** and **MPU-6000 motion sensor**. This project focuses on designing the hardware and PCB required for a drone flight control system using EasyEDA.

# sections
The schemetic includes 5 sections:
- Power supply section: converts 5V to 3.3V
- Microcontroller section (Main) : main STM32F405RGT6 section (or we can say brain or the controller.
- Motion Sensor section: accelerometer and gyroscope section, they are very important for balancing the drone and calculating linear acceleration and angukar velocity!.
- USB, clock and reset section: contains usb connector that takes 5v input, a oscillator (CSTCE8M00G52-R0) and a reset button to reset the microcontroller.
- Input/output and indicator section: have 2 leds of 1k ohm and this section helps the flight controller to communicate with other components.

## PCB assembly process
For assembly of the controller, we first need the fabricated pcb (that can be obtain using gerber files), then colects the component using BOM, (make sure the component values are fair), place them and solder them perfectly ! check the voltage and congratulation you got your flight controller!!!!

### PCB Design
![PCB Layout](photos/PCB_PCB_flight-controller-for-drone_2026-11-10.png)

### 3D PCB Model
![3D PCB Model](photos/pcb3D.png)

### Circuit Schematic
[View Circuit Schematic (PDF)](photos/Schematic_flight-controller-for-drone_2026-11-10.pdf)

## Hardware Components

| Component | Description |
|---|---|
| STM32F405RGT6 | Main microcontroller |
| MPU-6000 | 6-axis accelerometer and gyroscope |
| AMS1117-3.3 | 3.3V voltage regulator |
| 8 MHz Crystal | External clock source |
| Micro USB Connector | USB interface |
| Capacitors | Power filtering and decoupling |
| Resistors | Pull-up and circuit configuration |
| LEDs | Status indication |


## Made using EasyEda cad software

## lapse link
https://lapse.hackclub.com/timelapse/ObI46PSP9KcA

https://lapse.hackclub.com/timelapse/GmJQGRTYcXPa

https://lapse.hackclub.com/timelapse/THRoccMuE7IQ

## project video
https://user-cdn.hackclub-assets.com/01a1c68f-d476-7bca-a370-b7055f8c0308/screencast_from_2026-11-10_23-11-18.mp4



