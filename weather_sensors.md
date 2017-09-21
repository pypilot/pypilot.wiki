nmea0183 weather sensors are supported.  A variety of sensors should work provided that they output $xxMWV

nmea0183 MWV messages encode both wind speed and direction used by the autopilot

I have a simple arduino-based nmea0183 receiver.  It integrates bmp280 data over i2c with anenometer (davis vantage anenometer)   This anenometer uses 4 wires:

1) red - gnd
2) yellow - 5 volts
3) green - wind direction (potentiometer
4) black - wind speed (momentary switch closes and opens for each rotation of cups)

It would be possible to use any anenometer which is based on a potentiometer to measure wind direction using this sketch.

![](images/weather_sensors/weather_sensors_1.jpg)
