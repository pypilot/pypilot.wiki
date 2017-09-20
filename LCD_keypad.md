This interface uses the spi pins and some gpio, in total 14 pins from the standard raspberry header (pins 11-25) to provide an lcd and keypad control interface for pypilot.

The adaptor boards allow the lcd to plug directly into the raspberry pi.
![](images/rpi_nokia5110_1/rpi_nokia5110_1_1.jpg)
![](images/rpi_nokia5110_1/rpi_nokia5110_1_2.jpg)
![](images/rpi_nokia5110_1/rpi_nokia5110_1_3.jpg)
![](images/rpi_nokia5110_1/rpi_nokia5110_1_4.jpg)

The application pypilot_lcdclient (pypilot/lcd/client.py) provides the control, it may be run as a service.