# Temperaturesensor

### Teensy 2.0 + ATM1602B LCD-display + Keyes DS18B20 temperature sensor

This is my first attempt to build a simple digital thermometer using the following components:

* _Teensy 2.0_ (http://www.pjrc.com/teensy)
* _ATM1602B LCD-Display_ (http://www.hebeiltd.com.cn/lcm.datasheet/ATM1602B.pdf)
* _Keyes DS18B20_ (http://www.dx.com/p/ds18b20-digital-temperature-sensor-module-for-arduino-55-125-c-135047#.VNzVJEIo6V4)

All code to be able to interact with the two components is written in C from scratch including the 1-wire protocol (http://en.wikipedia.org/wiki/1-Wire)

![](https://raw.githubusercontent.com/kvnt/Tempsensor/master/tempsensor.jpeg)