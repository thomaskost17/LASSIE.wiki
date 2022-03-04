This page is more of a personal notebook, however can provide a useful set of terms for anyone interested in creating or modifying such a project to investigate:

# Estimation

## IMU 
- use of [Extended Kalman Filter](https://en.wikipedia.org/wiki/Extended_Kalman_filter)
- possibly create an asynchronous Kalman Filter so measurements do not require identical sampling times and coordination is easier
- possible features and states:

| State       | Description |
| ----------- | ----------- |
| Roll        | angle       |
| pitch       | angle       |
| yaw         | angle       |
| accelerometer angular reading| angle       |
| gyro bias   | estimated offset|
| accelerometer bias| estimated offset|
| motor inputs| accelerometer biasing from control inputs|
- could just use complementary filter

## PAL : optical flow sensor
- use IMU for dead reckoning of relative position between image measurements to give a sense of displacement to create quantitative estimates of distance change
- possible methods:
    - phase correlation
    - differential methods
    - discrete optimization (make use of max flow min cut theorem--> 236A!)
    - see Wikipedia for more lol
- phase correlation seems easiest, need to find best method of peak determination as to not give false readings
- possibly need to incorporate anti-distortion of image 
   - MATLAB intrinsic parameter characterization of camera
   - get focus length and all that
*note: can use this too to do object detection for dynamic environments*

## Positional Estimation
- some kind of sensor fusion (another Kalman filter?)
   - EKF combining positional and velocity estimates from IMU and PAL
- could possibly just use different methods directly in the PID loops for direct measurement rather than differentiating or integrating


# Hardware
- could add Time of flight sensors to have object avoidance
- could swap out mpu6050 for mpu6090 to have magnetometer
    - magnetometer would need some form of calibration
    - could give better pose estimation

# Control
- State space controller to implement the PID loops
- want to use [eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page#Download) to perform the updates
- Need controller for motor commands
- controller on reference inputs to ensure reference of pitch and yaw never exceed some maximum threshold (say 30 degrees), ensuring we can track our input and have auto-leveling

# Communication
- reduce size of struct sent by packing bits from sample code
- startup bit (so doesn't start flying accidentally)
- bit to set autonomous mode?


# Path Determination
- need some image processing to determine a target
     - could potentially train a Neural net to determine a target, fun applicaiton
- collision avoidance
- A*?
- particle filtering?
- SLAM
- might be able to use python and get away with using [numba](http://numba.pydata.org/)






