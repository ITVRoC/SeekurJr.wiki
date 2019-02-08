**MOBILE PLATFORM**

The Seekur Jr is driven by the skid-steering method through 4 fixed wheels with differential drive made by 2 reversible motors. The platform integrates a series of devices that help in the development of robot autonomy, such as:

  * Laser range finder SICK LMS-111 
  * PTZ RVision SEE cam
  * Stéreo Mobile Ranger C3D cam
  * Inertial Measurement Unit
  * GPS AgGPS 372
  * Wireless router WRAP
  * Bummpers

Seekur Jr has a two-layer architecture, consisting of a microcontroller and an embedded computer. The microcontroller operates the SeekurOS firmware that functions as an interface for communication with the platform devices. The computer uses software in the UBUNTU operating system 12.04 or UBUNTU 16.04 to send commands to the robot devices through the SeekurOS interface.

**BUMPERS**

The Seekur Jr has eight bumpers (four in the front and four in the rear) that can be monitored through the Aria or ARNL package.

![Front](https://user-images.githubusercontent.com/44469467/50913911-97354000-141c-11e9-9f54-f2b7412ed4b6.jpeg)

![Reae](https://user-images.githubusercontent.com/44469467/50913921-9bf9f400-141c-11e9-8980-8ab3b17fb6b6.jpeg)

![Monitoring via aria](https://user-images.githubusercontent.com/44469467/50913928-9e5c4e00-141c-11e9-9b0b-8e1e28225339.jpeg)


**SCHUNK ARM**

The Schunk Powerball LWA 4P is a robotic arm with 6 degrees of freedom. The device consists of three compact joints called ERB modules that integrate two perpendicular axes together with their control and drive circuits. The manipulator has precise positioning that is offered with the use of harmonic zero-gap inverters, making it ideal for high-precision robotic tasks. The arm is equipped with a 2 degree freedom effector and an FTM 75 force and torque sensor. Manipulator Communication is via CAN protocol.

**STEREO CAM**

The Mobile Ranger C3D camera produces raw (black and white) images with disparity (calculates distance of objects in the image). All processing is done on your dedicated nDepth (/ dev / eagle0) board. SEEKUR JR came with the camera linux driver which is based on the frcam, frdev and OPENCV libraries. This driver was also introduced in the ROS in the mobile_ranger package.
More information: [Stereo cam](http://web.archive.org/web/*/robots.mobilerobots.com/wiki/MobileRanger_C3D_Stereo_Camera)
     
     
**PTZ CAM**

The RVISION SEE HP is a pan / tilt / zoom camera that provides quiet operation with continuous rotation and good repeatability. Camera zoom can reach 36x. The camera has auto focus, image stabilization and pressurized nitrogen. Communication is done in serial protocol (RS232 / RS422). In SEEKUR JR, the power and communication of the camera are combined into a single connector (Mil-Spec). The video format used for the camera is NTSC.

**LASER SICK**

The SICK LMS111 laser is an infrared monoplanar laser that has both precision and repeatability. The laser operates in the 0 to 270 degree range with configurable resolution and range. Communication is done via ETHERNET via IP 192.168.0.1. The SEEKUR JR has an additional network configuration to communicate with the laser.

In front of the SICK LMS200 laser rangefinder there are 3 lights: Red, Green and Yellow
   When only the red and yellow light are on, then a client (Like ARIA) has connected to the laser, and it is initializing. When the initialization is complete, only the green light will be on.
The green light will remain on during operation (Some setting commands may change this light, but it will return if everything is correct).
The red light will be on (with green and yellow off) during some setup commands.
The yellow light will flash at 1Hz if the SICK LMS200 detects any object or sujera obstructing the view on the surface of the front window.
The yellow and red lights will blink if the SICK LMS200 can not return any data due to some dark or dirty substance obstructing the laser.
The yellow and red lights will flash rapidly at 5Hz if the SICK LMS200 has an internal error and can not operate.

**GPS**

The Global Positioning System (GPS) is the Trimble AG-372 model. The device communicates through the NMEA protocol. The receiver is configured by MobileRobots to send NMEA data through its "B" port, which is connected to the on-board computer of the SEEKUR JR. Port "A" can be used to communicate with AG-Remote, a Windows-only software used for GPS data configuration and viewing. In SEEKUR JR, GPS power and communication come together in a single connector.