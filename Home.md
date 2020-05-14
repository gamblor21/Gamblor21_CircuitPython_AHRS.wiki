## Background
This project started in an effort to write a native CircuitPython library for AHRS (Attitude and Heading Reference System) after getting a [Adafruit LSM9DS1](https://www.adafruit.com/product/3387) to help orientate a robot I was building. Adafruit has an excellent tutorial on [sensor fusion](https://learn.adafruit.com/how-to-fuse-motion-sensor-data-into-ahrs-orientation-euler-quaternions/overview) but I realized all the examples were written for Arduino.

This library is my attempt to rewrite the C Arduino AHRS libraries to run directly in CircuitPython.

## Caution
The AHRS algorithms can be processor intensive. I have tested on an SAMD51 and had acceptable results with the Mahony algorithm but less with Madgwick. Future faster processors may have better results. I have not attempted to port NXP Sensor Fusion yet.

## Calibration
Any sensor will need calibration to work properly. There are more complete guides available (such as in the link above) but I have included a basic routine that has given acceptable results.

There are two steps involved. For both start by:
`import calibrate`
Located in the examples folder.

### Calibrate Magnetometer 
1. Run `calibrate.calibrate()`
2. Move the device in all directions, figure 8s, and rotate it in all orientations
3. As it moves you will see the MAG_MIN and MAG_MAX values change
4. After these values seem to stabilize write these two values down

You will see in the `mahony_simpletest.py` file where these values go.

### Calibrate Gyroscope
1. Run `calibrate.calibrate()`
2. Let the device sit perfectly still. Avoid any vibrations of the surface
3. Note the average gx/gy/gz values

You will see in the `mahony_simpletest.py` file where these values go.



