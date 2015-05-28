I highly recommend using an Arduino that has 2 serial ports, such as the Arduino Leonardo. The reason is the XBee requires one serial port and it's useful to have another serial port available for debugging. The Arduino Leonard actually has one hardware serial port and one virtual (usb serial port). The hardware serial port is for use with XBee (Serial1) and the virtual serial port (Serial) may be used to send debug info to the console. The Arduino Mega is another popular choice as it has 4 hardware serial ports, along with additional memory and I/O. Both boards are compatible with XBee Shields. The [Teensy](http://www.pjrc.com/teensy) board, by PJRC, may be a good choice for some advanced users. It is not 100% Arduino compatible but PJRC provides a plugin to the Arduino IDE. They also sell an [XBee Adapter](http://www.pjrc.com/store/xbee_adaptor.html) to interface XBee with Teensy (requires soldering).

* [Arduino Leonardo](http://www.amazon.com/gp/product/B008A36HQA/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B008A36HQA&linkCode=as2&tag=xbapra-20) (recommended)
* [Arduino UNO R3](http://www.amazon.com/gp/product/B006H06TVG/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B006H06TVG&linkCode=as2&tag=xbapra-20) (note: only has one serial port)
* [Arduino Mega 2560](http://www.amazon.com/gp/product/B006H0DWZW/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B006H0DWZW&linkCode=as2&tag=xbapra-20)

XBee radios come in two models: Series 1 (S1) and Series 2 (S2). Series 1 are the best choice for most people as they are the easiest to configure. Series 2 XBee radios feature ZigBee and require a firmware update to use this software (requires X-CTU on Windows). Series 1 and 2 are not compatible with each other.
* [XBee Series 1](http://www.amazon.com/gp/product/B004G4ZHK4/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B004G4ZHK4&linkCode=as2&tag=xbapra-20)
* [XBee Series 2](http://www.amazon.com/gp/product/B007R9U1QA/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B007R9U1QA&linkCode=as2&tag=xbapra-20) (ZigBee)

The Arduino XBee Shield is the best choice for connecting the XBee to an Arduino
* [XBee Shield](http://www.amazon.com/gp/product/B006TQ30TW/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B006TQ30TW&linkCode=as2&tag=xbapra-20)

You can find XBee Shields on ebay, often for less, but keep in mind delivery may be slow when shipped from China. I don't recommend the SparkFun XBee Shield since it requires soldering headers (not included) to connect to an Arduino board

An [XBee Explorer](http://www.amazon.com/gp/product/B006TQ30TW/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B006TQ30TW&linkCode=as2&tag=xbapra-20) is highly recommended for updating firmware and configuring the radio. This is also useful for interfacing an XBee with a computer. If you are using Series 2 radios you'll need an XBee Explorer to upload API firmware to the radio (they ship with AT firmware).

See the xbee-api [Hardware](https://code.google.com/p/xbee-api/wiki/Hardware?ts=1371045159&updated=Hardware) wiki for more parts links.

For interfacing with Arduino clones that are not shield compatible, such as Modern Device's <http://shop.moderndevice.com/products/rbbb-kit>, you will need 3.3V power and logic shifter or voltage divider to convert Arduino's 5V to an XBee safe 3.3V.