## Introduction

The goal was to design binding with a simple protocol for exchanging data with DIY devices built on low power / low cost MCU (AVR/Arduino, Freescale, Ti MSP, ...). For this is ideal to use serial port communication with possibility to use RS232 or RS485 as well (multiple devices on one bus is huge advantage). For devices connected to ethernet possibility would be great to use TCP/IP connection on the same protocol.

For now serial port communication is supported. It is possible to configure several port not only one. At one line it is possible to connect several devices (ready for RS422/RS485).

Each port has separated configuration (speed, mode). Communication can operate it 2 modes reading data from connected devices - OnScan and OnChange. 

## Operating modes
Communication can operate it 2 modes reading data from connected devices - OnScan and OnChange. In OnScan mode all data are reading cyclically. In OnChange mode only new data are sent to openHAB. Each device is polled whether has new data and then sends new data to openHAB.

## Supported data types
Binding support openHAB data types listed in the table. Individual item type are converted to simple data types such as byte, word, double word, float, array, rgb. For same types may be converted type defined, others has it strictly defined. Supported data types
 
<table>
  <tr><td><b>Item type</b></td><td><b>Supported data type</b></td><td><b>Notes</b></td></tr>
  <tr><td>Number</td><td>byte, word, dword, float</td><td>Numbers are represent in signed form. Their maximum value depends on the used type.<br>Floating point number is represented by float type. Float is stored in 4 bytes formatted according to IEEE 754.</td></tr>
  <tr><td>Color</td><td>hsb, rgb, rgbw</td><td>All color parts are transferred in one double word. Each color component corresponds to one byte. Assignment of bytes depending on the chosen data type is following:<br><br>HSB - byte 0 - Hue, 1 - Saturation , 2 - Brightness, 3 - Not used<br>RGB - byte 0 - Red, 1 - Green, 2 - Blue, 3 - Not used<br>RGBW - byte 0 - Red, 1 - Green, 2 - Blue, 3 - White</td></tr>
  <tr><td>String</td><td>array</td><td>Array of bytes. Length of array is specified in square brackets behind type definition (e.g. array[32] defines byte array with length 32 bytes)</td></tr>
  <tr><td>Contact</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Switch</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Dimmer</td><td>byte</td><td></td></tr>
  <tr><td>Rollershutter</td><td>word</td><td>Lower byte for position, upper byte for StopMove/UpDown command - 1-Stop,2-Move,4-Up,8-Down</td></tr>
</table>


## Binding configuration
In openhab.cfg is binding configured this way:

    ################################### SimpleBinary Binding ######################################
    #
    # Select port (ex.: COM1:115000;onscan or /dev/ttyUSB1:9600). It is possible defined more ports ex. port1,
    # port2,port145,... Behind semicolon you can specify data pool control (optional). Options are 
    # onchange(ask configured devices for new data - default) or onscan(read all data every scan).
    # 
    simplebinary:port=COM4:9600;onchange
    #refresh - check for new data interval - default 10000ms 
    simplebinary:refresh=2000

## Item configuration

Binding specify item configuration is located as usual in the brackets at the end of the configuration line. It consists of three compulsory and two optional parameters. 

Configuration format:

    simplebinary="port name:device address:item address:[used data type]:[direction]"

<table>
  <tr><td><b>Configuration parameter</b></td><td><b>Description</b></td></tr>
  <tr><td>port name</td><td>Port name that is specified in binding configuration in openhab.cfg. For <i>simplebinary:port=</i> port name is <b>port</b>. For <i>simplebinary:port1=</i> port name is <b>port1</b>.</td></tr>
  <tr><td>device address</td><td>The device address is number that device is indicated on the bus (for RS485)</td></tr>
  <tr><td>item address</td><td>It is the address under which the data is stored in the target device.</td></tr>
  <tr><td>used data type</td><td>Optional. Allow define data type. See table <i>Supported data types</i></td></tr>
  <tr><td>direction</td><td>Optional. Can be <b>I</b> - input, <b>O</b> - output or <b>IO</b> - both (default). It is used only for request data from connected devices. So if all device items are outputs only, there would be no requesting for data from device.</td></tr>
</table>

Example of binding configuration:

    Dimmer    Item01    "Value[%d]"    { simplebinary="port:1:1" }
    Number    Item02    "Value[%d]"    { simplebinary="port:1:3:dword:IO" }
    Number    Item03    "Value[%f]"    { simplebinary="port:1:4:float:O" }
    Number    Item04    "Value[%f]"    { simplebinary="port:1:14:float:I" }
    String    Item05    "Value[%s]"    { simplebinary="port:2:1:array[32]:O" }
    Color     TestColor01              { simplebinary="port:2:2:rgb:O" }

## Protocol
Binding implements master/slave communication model. OpenHAB binding is master and connected devices are slaves. Master sends command and waits for response from slave. Answer should arrived in order tens of milliseconds. However bindings has 2000ms timeout to receive answer.

Communication protocol itself depends on requested operating mode of the device (OnScan / OnChange). Of course device can support both operating modes.

Every packet start with slave address and is followed by message type. Minimum packet length is 4 bytes. Packets are secured with CRC8 which should be enough for short packets.

###Master query for new data - OnChange mode
On this packet master expecting as answer "data" packet or "no data" packet (message type 0xE2).
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xD0</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Master query for data with specified address - OnScan mode
On this packet master expecting as answer "data" packet or "invalid address" packet (message type 0xE4).
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xD1</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>CRC8</td><td></td></tr>
</table>

###Data packet for data type byte
This "data" packet could be send by master to write data into slave or by slave as answer for data request.
Answer from slave should "done" when everything was right. 
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xDA</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>0xXX</td><td>Data</td></tr>
  <tr><td>5</td><td>CRC8</td><td></td></tr>
</table>

###Data packet for data type word
This "data" packet could be send by master to write data into slave or by slave as answer for data request.
Answer from slave should "done" when everything was right.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xDB</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>0xXX</td><td>Data - high byte</td></tr>
  <tr><td>5</td><td>0xXX</td><td>Data - low byte</td></tr>
  <tr><td>6</td><td>CRC8</td><td></td></tr>
</table>

###Data packet for data type dword
This "data" packet could be send by master to write data into slave or by slave as answer for data request.
Answer from slave should "done" when everything was right.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xDC</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>0xXX</td><td>Data - 4. byte (highest)</td></tr>
  <tr><td>5</td><td>0xXX</td><td>Data - 3. byte</td></tr>
  <tr><td>6</td><td>0xXX</td><td>Data - 2. byte</td></tr>
  <tr><td>7</td><td>0xXX</td><td>Data - 1. byte (lowest)</td></tr>
  <tr><td>8</td><td>CRC8</td><td></td></tr>
</table>

###Data packet for type HSB, RGB, RGBW
This "data" packet could be send by master to write data into slave or by slave as answer for data request.
Answer from slave should "done" when everything was right.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xDD</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>0xXX</td><td>Data - 4. byte (highest)</td></tr>
  <tr><td>5</td><td>0xXX</td><td>Data - 3. byte</td></tr>
  <tr><td>6</td><td>0xXX</td><td>Data - 2. byte</td></tr>
  <tr><td>7</td><td>0xXX</td><td>Data - 1. byte (lowest)</td></tr>
  <tr><td>8</td><td>CRC8</td><td></td></tr>
</table>

###Data packet for type array
This "data" packet could be send by master to write data into slave or by slave as answer for data request.
Answer from slave should "done" when everything was right.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xDE</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Data address - high byte</td></tr>
  <tr><td>3</td><td>0xXX</td><td>Data address - low byte</td></tr>
  <tr><td>4</td><td>0xXX</td><td>Data length - high byte</td></tr>
  <tr><td>5</td><td>0xXX</td><td>Data length - low byte</td></tr>
  <tr><td>6</td><td>0xXX</td><td>Data</td></tr>
  <tr><td>...</td><td>0xXX</td><td>Data</td></tr>
  <tr><td>n-1</td><td>CRC8</td><td></td></tr>
</table>

###Acknowledge packet - Done
Answer from slave that data write from master was accepted.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE0</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Error packet - Repeat
Answer that received packet had wrong CRC. On this packet master react by sending last packet again (max. 3 time).
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE1</td><td>Message type</td></tr>
  <tr><td>2</td><td>0xXX</td><td>Here is expected CRC8 calculated by slave (master logged it for comparison). </td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Acknowledge packet - No new data
Slave react with this packet on <b>query for new data in OnChange mode</b> in case that there's no data to send.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE2</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Error packet - Unknown data
Slave react with this packet if received message had unknown/unsupported type.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE3</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Error packet - Unknown address
Slave react with this packet if received message had unknown data item address.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE4</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

###Error packet - Error while saving data
Slave send this packet when he could not save received data from master.
<table>
  <tr><td><b>Byte</b></td><td><b>Value</b></td><td><b>Description</b></td></tr>
  <tr><td>0</td><td>0xXX</td><td>Device slave address</td></tr>
  <tr><td>1</td><td>0xE5</td><td>Message type</td></tr>
  <tr><td>2</td><td>0x00</td><td></td></tr>
  <tr><td>3</td><td>CRC8</td><td></td></tr>
</table>

##Implementation
The extent of implementation depends on the required features and data types (see chapter Protocol).

At first device should check if message is correctly received (CRC check). Secondly device should check if message is for him by compare message address and his own assigned address. **If the address is different device must not respond!** Otherwise device must response in corresponding way (see chapter Protocol).

Implementation example for Arduino can be found in repo folder [arduino/SimpleBinaryExample](https://github.com/docbender/openHAB-SimpleBinary/tree/master/arduino/SimpleBinaryExample).

###CRC8 calculation implementation

    char CRC8::evalCRC(char *data, int length)
    {
       int crc = 0;
       int i, j;
	
       for(j=0; j < length; j++)
       {
          crc ^= (data[j] << 8);
		
          for(i=0;i<8;i++)
          {
             if((crc & 0x8000) != 0)
                crc ^= (0x1070 << 3);
		
             crc <<= 1;
          }
       }	
       return (char)(crc >> 8);
    }