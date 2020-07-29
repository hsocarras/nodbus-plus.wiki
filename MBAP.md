### Class: MBAP v0.10.0 Documentation

#### Table of Contents
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**MBAP.length**](#length)
* [**MBAP.mbapBuffer**](#mbuf)
* [**MBAP.transactionID**](#tid)
* [**MBAP.protocolID**](#pid)
* [**MBAP.unitID**](#uid)
* [**MBAP.MakeBuffer**](#make)
* [**MBAP.ParseBuffer**](#parse)

#### <div name="usage"></div> Usage

This is the base class for modbus tcp header.

#### <div name="const"></div> Constructor:

MBAP([mbapRaw])

Create a MBAP.

* {Buffer} mbapRaw: Buffer with the fragment in modbus frame corresponding to MBAP. Default value 7 length buffer.


#### <div name="length"></div> Atribute: length

Type: {number}

The length field in tcp header.

#### <div name="mbuf"></div> Atribute: mbapBuffer

Type: {Buffer}

A 7 bytes buffer representing the modbus tcp header.

#### <div name="tid"></div> Atribute: transactionID

Type: {number}

The transactionID field in modbus tcp header.

#### <div name="pid"></div> Atribute: protocolID

Type: {number}

The protocol id field in modbus tcp header. For modbus TCP is 0;

#### <div name="uid"></div> Atribute: unitID

Type: {number}

The unit id field in modbus tcp header. Is the modbus serial addres, this field it use for modbus gatefays to comunicate a modbus tcp network to modbus serial.

#### <div name="make"></div> Method: MakeBuffer()

This function make a buffer with values stores in the header's field properties and writes in mbapBuffer.

#### <div name="parse"></div> Method: ParseBuffer()

This function read the content in mbapBuffer and extract the values to header's field properties. Throws a Error if the mbapBuffer is diferent than 7 byte length.