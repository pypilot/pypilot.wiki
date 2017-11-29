nmea0183 weather sensors are supported.  A variety of sensors should work provided that they output $xxMWV

nmea0183 MWV messages encode both wind speed and direction used by the autopilot


I have a simple arduino-based nmea0183 receiver.  It integrates bmp280 data over i2c with anenometer (davis vantage anenometer)   This anenometer uses 4 wires:

1) red - gnd
2) yellow - 5 volts
3) green - wind direction (potentiometer from 6 to 354 degrees)  There is typically a 13 degree "deadband" directly into the wind with a single-brush potentiometer.
4) black - wind speed (momentary switch closes and opens for each rotation of cups)

It would be possible to use any anenometer which is based on a potentiometer to measure wind direction using this sketch.

![](images/weather_sensors/weather_sensors_1.jpg)
![](images/weather_sensors/weather_sensors_2.jpg)
![](images/weather_sensors/weather_sensors_3.jpg)
![](images/weather_sensors/weather_sensors_4.jpg)
Pictured above, the arduino-based weather sensor.

![](images/weather_sensors/weather_sensors_5.png)
Pictured above, the weather sensors in OpenCPN
![](images/weather_sensors/anenometer.jpg)
Pictured above, the anenometer unit mounted to the back of my boat.

![](images/weather_sensors/weather_sensors_6.jpg)
The above weather sensors read analog direction from a potentiometer and wind speed from a pulse generated from a magnet passing a magnetic reed switch.  The resulting wind speed and direction is displayed on the screen as well as transmitted over the serial port.

A short video demonstrating the lcd display:
https://vimeo.com/244756080
