### Class: ADU v0.10.0 Documentation

#### Table of Contents

* [**Usage**](#usage)
* [**Constructor**](#const)
* [**ADU.address**](#address)
* [**ADU.aduBuffer**](#adubuf)
* [**ADU.errorCheck**](#err)
* [**ADU.mbap**](#mbap)
* [**ADU.pdu**](#pdu)
* [**ADU.transactionCounter**](#tcount)
* [**ADU.GetCRC**](#crc)
* [**ADU.GetLRC**](#lrc)
* [**ADU.isAsciiAdu**](#isascii)
* [**ADU.MakeBuffer**](#make)
* [**ADU.ParseBuffer**](#parce)



#### <div name="usage"></div> Usage

This is the class for the ADU (aplication Data Unit) object use in nodbus-plus library. There is tree types of ADU, tcp adu, rtu adu and ascii adu. This document cover all types, if one propery belong to one class it will be notice otherwise is a comon property fo all adu object.

To import these class on user application:

```javascript
const TCPAdu = require('path_to_nodbus/src/protocol/tcp_adu');
const RTUAdu = require('path_to_nodbus/src/protocol/rtu_adu');
const AsciiAdu = require('path_to_nodbus/src/protocol/ascii_adu');
```

#### <div name="const"></div> Constructor:

ADU(aduRaw)

* type {Buffer}. Modbus tcp adu.

Create a ADU.

#### <div name="address"></div> Atribute: address

Type: {number}

The device address acording to modbus serial specification, a number between 1 and 247. Default value is 247.

#### <div name="adubuf"></div> Atribute: aduBuffer

Type: {Buffer}

The buffer representing the ADU.

#### <div name="err"></div> (RTU or ASCII) Atribute: errorCheck 

Type: {number}

This property belong to serial adu (RTU or ASCII). It store the CRC or LRC calculated value.

#### <div name="mbap"></div> TCP Atribute: mbap

Type: {object} [MBAP](https://github.com/hsocarras/nodbus/wiki/MBAP)

This property represent the modbus tcp header on a modbus tcp data frame.

#### <div name="pdu"></div> Atribute: pdu

Type: {object} [MBAP](https://github.com/hsocarras/nodbus/wiki/PDU)

This property represent the modbus protocol data unit.

#### <div name="tcount"></div> TCP Atribute: transactionCounter

Type: {number}

This property represent the transaction counter value on a modbus tcp frame.

#### <div name="crc"></div> Method: RTU GetCRC(frame)

* frame {Buffer} 
* Return {number}

**frame** the complete modbus frame. 

This function calculate the modbus's frame crc . The function will ignore the last 2 bytes corresponding to crc value to calculate the frame crc. Return a value of crc calculation. This value mos be decode in Big endian format to match with the bytes on modbus frame.

#### <div name="lrc"></div> Method: ASCII GetLRC(frame)

* frame {Buffer} 
* Return {number}

**frame** the ascii frame modified. 

This function calculate the modbus's frame lrc . The ascii frame should be modified eliminating te ':' character and the last 4 characters and then convert all values represented character into uint8 datatype.
Return a number with the error check value.

#### <div name="isascii"></div> Method: (RTU ASCII) isAsciiAdu(frame)

* frame {Buffer} 
* Return {bool}

**frame** the complete serial frame. 

This function is static. Determine if the frame is ascii or no. Return true in case of ascii frame otherwise return false

#### <div name="make"></div> Method: MakeBuffer()

This function make a buffer with values stores in adu properties and writes in aduBuffer.

#### <div name="parse"></div> Method: ParseBuffer()

This function read the content in aduBuffer and extract the values to adu properties. Throws a Error if the pdu.ParseBufer throws an error or 'chechksum error' if serial adu checksum fails.