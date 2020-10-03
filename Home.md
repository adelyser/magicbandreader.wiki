Welcome to the magicbandreader wiki!

## Raspberry Pi versions that work:
* All Raspberry Pi versions 1 through 4

## NFC devices confirmed working:
### USB
* SCM SCL3711 USB RFID - [Identiv Shop](https://shop.identiv.com/smart-card-readers/mobile/scl3711.htm)
* Digital Logic DL533N - [Amazon](https://smile.amazon.com/gp/product/B00LJ2EU4A/)
### HSUART/I2C
* PN532 NFC NXP RFID Module V3 [Amazon](https://smile.amazon.com/gp/product/B082498VYD/)
  * Less than $10

## GPIO Pin configurations:
![](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/07/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated.png)
### WS2812 LEDs
* SPI: Pin 19 on the header (GPIO 10)
* PWM: Pin 12 on the header (GPIO 18)
* GND: Pin 9 on the header
### PAM8403 Audio Amplifier
* 5V: Pin 2 on the header
* GND: Pin 14 on the header
### HSUART PN532 NFC
* 5V: Pin 4 on the header
* GND: Pin 6 on the header
* TXD: Pin 8 on the header (GPIO 14)
* RXD: Pin 10 on the header (GPIO 15)
### PWM Audio (RPI Zero/ZeroW)
* Audio Left: Pin 12 on the header (GPIO 18)
* Audio Right: Pin 33 on the header (GPIO 13)
