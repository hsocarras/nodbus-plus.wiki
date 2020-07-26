### Class: PDU v0.10.0 Documentation

#### Table of Contents
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**PDU.modbus_data**](#mdata)
* [**PDU.modbus_function**](#mfunction)
* [**PDU.pduBuffer**](#pbuffer)
* [**PDU.MakeBuffer**](#make)
* [**PDU.ParseBuffer**](#parse)

#### <div name="usage"></div> Usage

This is the base class for protocol data unit which consist in modbus function and modbus data. Is the same on all modbus's implementation. 


To import this class on user application:

```javascript
const PDU = require('path_to_nodbus/src/protocol/pdu');
```

#### <div name="const"></div> Constructor:

PDU([pduRaw])

Create a PDU.

* {Buffer} pduRaw: Buffer with the fragment in modbus frame corresponding to pdu. Default value 1 length buffer.


#### <div name="mdata"></div> Atribute: modbus_data

Type: {Buffer}

The modbus data on PDU.

#### <div name="mfunction"></div> Atribute: modbus_function

Type: {number}

The modbus function.

#### <div name="pbuffer"></div> Atribute: pduBuffer

Type: {Buffer}

The buffer representing the PDU.

#### <div name="make"></div> Method: MakeBuffer()

This function make a buffer with values stores in modbus_function and modbus_data and writes in pduBuffer.

#### <div name="parse"></div> Method: ParseBuffer()

This function read the content in pduBuffer and extract the modbus function and modbus data. Throws a Error if the pduBuffer is only 1 byte length