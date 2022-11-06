# Matty robot kid

## schematic

```
+------------------------------Matty----------------------------------------+
|      Ethernet                                                             |
|         |                                                                 |
| +-------+----------+   +--------------------------+                       |
| |               USB+---+USB Serial                |                       |
| | WIFI router      |   |              +--------+  +----M1,M2              |
| | OpenWRT Linux    |   |Motor Shield  | Arduino|  +----SVR1,SVR2          |
| |                  |   |              +--------+  +----Ultrasound Sensor  |
| |    USB Host      |   |                          |                       |
| +-------+----------+   +--------------------------+                       |
|         |                                                                 |
|      USB Camera                                                           |
+---------------------------------------------------------------------------+
```
Matty Rover is LinkSprite?'s robot platform. Matty brain is made of a mini WIFI router and an Arduino with a Motor Shield

## WIFI router
TL-WR703N WIFI router reflashed with OpenWRT Linux OS.

WIFI wireless connectivity used for connecting wirelessly to the robot with a PC
Ethernet wire connectivity used for initial network setup
USB Host used for connecting a USB camera and streaming video over WIFI
USB port used for connecting to the Arduino's serial port.

## Arduino
The Arduino is used for controlling the Motors, the servos and the Ultrasound sensor.

The Arduino will get the commands from the router and report the distance reading to the router using the USB-serial interface.

Connecting the 2 parts of the brain
The Arduino connects to the WIFI router using the USB interface of the router with the serial interface of the Arduino.

The original design was using ser2net for setting up the USB port of the router as a serial port. I have installed screen on the router and using screen which also gives some nice features like providing a CLI.

## Use Putty for connecting to the router
IP address 192.168.0.15
login:root
password: 123456

### use screen for sending commands to Matty
Re-attach to the screen session opened during bootup (see later section for more info on this)

`screen -r`

Arduino code monitors the serial interface and receives the commands and execute them

2 --> go forward
0 --> stop
8 --> go backward
4 --> turn left
6 --> turn right
l --> look left
j --> look right
c --> look in front
k --> look down
i --> look up
sN --> set wheel motors' speed N (0 max speed, 1 min speed, 2-9 increasing speed)
start --> start getting commands from serial interface
stop --> stop getting commands from serial interface (it starts a loop looking for just the start command)

### use FireFox to connect to the video stream
[​http://192.168.0.15:1515/?action=stream](http://192.168.0.15:1515/?action=stream)

## Connect to USB serial port
the following code will start a detached screen session connected to the serial port

`screen -d -m /dev/ttyATH0 9600`
By doing so it will also configure the serial port to the selected speed

### Sending commands
Once the connection is in place sending commands to Arduino is easy:

(echo 2; sleep 1; echo 0) > /dev/ttyATH0

### receiving data
Arduino periodically reads the distance from the Ultrasound sensor and send it to the USB-serial port.

To get the latest value it's easy:

`read distance < /dev/ttyATH0`
and the variable "distance" will have the value in cm.

### Files
`/etc/rc.d/S80wificar` starts mjpg_streamer for the camera and **ser2net** for the serial port... I don't think I need **ser2net**... commented out

I am using **screen** for connecting to serial port.

This is the file where to specify the port for the video stream.

`/etc/rc.local` once the router is booted `rc.local` is executed. I have put in here the connection to the serial port.

`/root/connect2erial.sh` is the script executed by `rc.local` for establishing the serial connection:

`screen -d -m /dev/ttyATH0 9600`
### Links
[​Product WIKI page](http://linksprite.com/wiki/index.php5?title=Rover:_WiFi_Video_Streaming_Robot)