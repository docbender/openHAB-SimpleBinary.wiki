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
  <tr><td>Number</td><td>byte,word,dword,float</td><td></td></tr>
  <tr><td>Color</td><td>hsb,rgb,rgbw</td><td></td>All color parts are transfered into one DWORD (each color part one BYTE)</tr>
  <tr><td>String</td><td>array</td><td></td>Array of bytes</tr>
  <tr><td>Contact</td><td>byte</td><td></td></tr>
  <tr><td>Switch</td><td>byte</td><td></td></tr>
  <tr><td>Dimmer</td><td>byte</td><td></td></tr>
  <tr><td>Rollershutter</td><td>word</td><td>Lower byte for position, upper byte for StopMove/UpDown command - 1-Stop,2-Move,4-Up,8-Down</td></tr>
</table>


## Binding configuration

## Item configuration

## Protocol

