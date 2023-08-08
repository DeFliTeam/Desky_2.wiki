**Features** 

It is designed to fit the entire electronics needed to control rotator in Euroboard 80x50 mm.
    Main micro-controller is [Arduino pro-mini](https://store.arduino.cc/arduino-pro-mini), [SparkFun's Arduino Pro Mini 328](https://github.com/sparkfun/Arduino_Pro_Mini_328) dev-board with ATmega328p.
    The modular design includes plug-in either [DRV8825](https://www.pololu.com/product/2133)/[A4988](https://www.pololu.com/product/1182) or [DC motor drivers](https://www.pololu.com/product/1213/resources) (MC33926).
    The power supply in embed in the same board in contrast with previous version.
    Filtered power supply of micro controller.
    An I2C multiplexer is used to connect I2C encoders AS5601 (same ID) to get position feedback for each axis.
    A temperature sensor TC-74 monitoring the temperature inside the controller box in order to protect them from over-heating.
    There are some spare dev-pins in order to connect other peripherals like IMU or an LCD display.
    Pins with integrated RC-Low Pass filter for end-stops connection.
    Default communication interface is RS-485 but it can also be used as a UART.
    Using different paths for digital and power (motors) GND.
    Electrolytic capacitor and TVS-diode in PSU input
    Flashed either by using UART or ISP header


**Make sure you have a [mechanical assembly](https://wiki.satnogs.org/SatNOGS_Rotator_v3) of the rotator constructed and ready