**P**hotographic **A**ltitude and optical f**L**ow sensor (PAL) is a Raspberry Pi zero W based optical flow sensor that makes use of a logitec webcam and an accelerometer. Its goal is to provide through I2C connection to a teensy 4.1 altitude and horizontal planar displacement information. This document is to serve as notes for the sensor itself.

## Raspberry pi configuration

Raspberry pi is being used here to allow for ease of access to a off the shelf webcam. Additionally, as the processing is fairly intensive this choice of hardware will allow for higher processing speeds. However, as pi's are not real time devices, it will be difficult to enforce a strict sampling rate. As a result the overall architecture will be asynchronous--where PAL data is used to change trajectory only when new data is available (which should still be a somewhat appreciable sampling rate). 

There are a few things that are intended to be done to the raspberry pi to make this setup more ideal. They are listed below:

- precompiling executable in c++ to ensure maximum running speed
- running executable with highest priority so it cannot be interrupted, except for essential processes
- editing `~/.bashrc` to allow for instant deploying
- possibly a catered OS (or custom if I really hate myself)
- see if GPU acceleration is accessible as RPI zero w natively has a GPU for operating displays

## Algorithms
Note: this is not much more updated than the current research page, so will remain empty for the time being until further testing is begun.