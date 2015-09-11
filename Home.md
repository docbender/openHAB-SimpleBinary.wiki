## Introduction

The goal was to design binding with a simple protocol for exchanging data with DIY devices built on low power / low cost MCU (AVR/Arduino, Freescale, Ti MSP, ...). For this is ideal to use serial port communication with possibility to use RS232 or RS485 as well (multiple devices on one bus is huge advantage). For devices connected to ethernet possibility would be great to use TCP/IP connection on the same protocol.

For now serial port communication is supported. It is possible to configure several port not only one. At one line it is possible to connect several devices (ready for RS422/RS485).

Each port has separated configuration (speed, mode). Communication can operate it 2 modes reading data from connected devices - OnScan and OnChange. 

## Operating modes
Communication can operate it 2 modes reading data from connected devices - OnScan and OnChange. In OnScan mode all data are reading cyclically. In OnChange mode only new data are sent to openHAB. Each device is polled whether has new data and then sends new data to openHAB.

## Supported data types
Binding support openHAB data types listed in the table. Individual item type are converted to simple data types such as byte, word, double word, float, array, rgb. For same types may be converted type defined, others has it strictly defined. 
 
<table>
  <tr><td><b>Item type</b></td><td><b>Supported data type</b></td><td><b>Notes</b></td></tr>
  <tr><td>Number</td><td>byte, word, dword, float</td><td>Numbers are represent in signed form. Their maximum value depends on the used type.<br>Floating point number is represented by float type. Float is stored in 4 bytes formatted according to IEEE 754.</td></tr>
  <tr><td>Color</td><td>hsb, rgb, rgbw</td><td>All color parts are transferred in one double word. Each color component corresponds to one byte. Assignment of bytes depending on the chosen data type is following:<br><br>HSB - byte 0 - Hue, 1 - Saturation , 2 - Brightness, 3 - Not used<br>RGB - byte 0 - Red, 1 - Green, 2 - Blue, 3 - Not used<br>RGBW - byte 0 - Red, 1 - Green, 2 - Blue, 3 - White</td></tr>
  <tr><td>String</td><td>array</td><td>Array of bytes</td></tr>
  <tr><td>Contact</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Switch</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Dimmer</td><td>byte</td><td></td></tr>
  <tr><td>Rollershutter</td><td>word</td><td>Lower byte for position, upper byte for StopMove/UpDown command - 1-Stop,2-Move,4-Up,8-Down</td></tr>
</table>


## Binding configuration
In openhab.cfg is binding configured this way:

    ################################### SimpleBinary Binding ######################################
    #
    # Select port (ex.: COM1:115000;onscan or COM1:9600). It is possible defined more ports ex. port1,
    # port2,port145,... Behind semicolon you can specify data pool control (optional). Options are 
    # onchange(ask configured devices for new data - default) or onscan(read all data every scan).
    # 
    simplebinary:port=COM4:9600;onchange
    #refresh - check for new data interval - default 10000ms 
    simplebinary:refresh=2000

## Item configuration

## Protocol

