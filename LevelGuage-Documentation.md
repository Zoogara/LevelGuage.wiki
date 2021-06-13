## LevelGuage 
LevelGuage is a browser based roll and pitch gauge built around an ESP32 and an MPU6050 3 axis gyroscope and accelerometer.

The hardware is quite simple, an ESP32, a MPU6050 breakout from Sparkfun or a number of other suppliers and a power supply.

The software was specifically written to allow me to level my caravan when travelling alone, but it could be modified for any other purpose simply by changing the images used to display the vehicle.

### Basic Circuit 

![Circuit](https://www.dropbox.com/s/n1mpl9ii5rvezfs/Circuit.png?raw=1)

There are plenty of references and examples available for connecting and using this device.

### Interface & Build

![Interface](https://www.dropbox.com/s/crtm2t1ajzf0lm2/ExampleTilt.jpg?raw=1)

The interface is written to emulate the variety of purpose built RV and caravan levellers available.  The goal was to have a finished product that worked out cheaper than the $AU250 or more that these sell for.  The finished level gauge, mounted in a metal case with LiPo battery was approx $AU120.

![Case](https://www.dropbox.com/s/dchqu3wvauinhsi/20210613_134005.jpg?raw=1)

### Operation

When powered on the ESP32 creates a standalone access point, then initialises the MPU6050 and serves up the web interface. 

Connect to the WiFi network LEVEL on your smartphone, the open a browser and browse to http://192.168.4.1, the interface will be displayed.

A number of icons are included in the package - if you save the webpage as a desktop shortcut on most smartphone platforms the shortcut should be represented by the LevelGuage icon: 
![Icon](https://www.dropbox.com/s/s5u682a9tz7q6wy/apple-touch-icon.png?raw=1)