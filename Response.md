### Class: Response v0.10.0 Documentation

#### Table of Contents

* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Response.adu**](#adu)
* [**Response.connectionID**](#conid)
* [**Response.data**](#data)
* [**Response.id**](#id)
* [**Response.timeStamp**](#times)
* [**Response.type**](#type)




#### <div name="usage"></div> Usage

This is the class for the response object use in ModbusTcpClient and ModbusSerialClient on nodbus-plus library. 

#### <div name="const"></div> Constructor:

Response(type)

* type {string}. indicate the type of Response. Can be 'tcp', 'rtu' or 'asscii'.

Create a Response.

#### <div name="adu"></div> Atribute: adu

Type: {object} [ADU](https://github.com/hsocarras/nodbus/wiki/ADU)

The adu object of modbus frame.

#### <div name="conid"></div> Atribute: connectionID

Type: {any}

In a master device this property takes the value of who slave the response come from. In the other side in a slave device take the index on the connections stack.

#### <div name="data"></div> Atribute: data

Type: {Map}

A map object whit register address as keys in format 'AxCC' whit A=0 for coils, A=1 for imputs, A=3 for inputs registers and A=4 for holding registers, CC is the register offset.
The values are the content of register. In word regiser this value are encoded in uint.

#### <div name="id"></div> Atribute: id

Type: {number}

In modbus tcp is the transaction counter, in modbus serial is the reqCounter. The modbus tcp have also a reqCounter and the value match with the Response counter but the transaction counter is restricted to 2 bytes uint and te reqCounter not.

#### <div name="times"></div> Atribute: timeStamp

Type: {number}

A time stamp.

#### <div name="type"></div> Atribute: type

Type: {'string'}

Indicate the modbus implementation of slave. Can take 3 values 'tcp', 'rtu' or ascii.

