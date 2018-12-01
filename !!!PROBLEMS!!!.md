so this is list of problems ... 

- FIS WRITER lib need to be interrupt driven
- whole code is just "ifed" and is looping in main loop, need to have timer based refresh of cluster independent of othe part of code
- KWP "lib" is NewSoftwareSerial dependent:
 - 5b comunication use direct manipulation of TX pin - shoud be called and after that serial should be inicialized
 - 10400 is unsuported by SoftwareSerial:
   - softwareserial:
     https://www.arduino.cc/en/Reference/SoftwareSerialBegin
     Supported baud rates are 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 31250, 38400, 57600, and 115200. 
- check HardwareSerial capability tu drive 5B and 10400bauds:
      - https://www.arduino.cc/reference/en/language/functions/communication/serial/begin/
      - For communicating with the computer, use one of these rates: 300, 600, 1200, 2400, 4800, 9600, 14400, 19200,
      28800, 38400, 57600, or 115200. 
      - You can, however, specify other rates - for example, to communicate over pins 0 and 1 with a component that requires a particular baud rate.An optional second argument configures the data, parity, and stop bits. The default is 8 data bits, no parity, one stop bit:
       - speed: in bits per second (baud) - long
       - config: sets data, parity, and stop bits. Valid values are: .... we need for 5b:
      SERIAL_7O1

       
 - need better documentation, menitions of source, credits .... 
 - design require cut wires to up/down and reset botton, which is not required on my audi cluster, up/down are ignored and reset can be still read by code, just make all configuration after
 - is ClickButton library interupt driven? 

