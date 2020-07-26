### Class: ModbusSlave v0.10.0 Documentation

#### Table of Contents
* [**Legacy**](#leg)
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Event:'modbus_exception'**](#mod-ex)
* [**Event: 'values'**](#val)
* [**ModbusSlave.address**](#address)
* [**ModbusSlave.coils**](#coils)
* [**ModbusSlave.inputs**](#inputs)
* [**ModbusSlave.inputRegisters**](#input-reg)
* [**ModbusSlave.holdingRegisters**](#holding)
* [**ModbusSlave.reqCounter**](#req)
* [**ModbusSlave.resCounter**](#res)
* [**ModbusSlave.supportedModbusFunctions**](#functions)
* [**ModbusSlave.AnalizePDU**](#analizeP)
* [**ModbusSlave.BuildResponse**](#buildR)
* [**ModbusSlave.CreatePDU**](#CPDU)
* [**ModbusSlave.GetRegisterValue**](#get)
* [**ModbusSlave.ParseResponsePDU**](#parse)
* [**ModbusSlave.SetRegisterValue**](#set)
* [**ModbusSlave.SplitTCPFrame**](#split)


#### <div name="leg"></div> Legacy

* [v0.7](https://github.com/hsocarras/nodbus/wiki/ModbusSlave)

#### <div name="usage"></div> Usage

This is the base class for ModbusTcpServer and ModbusSerialServer on nodbus-plus library. It can
be use for users that want to create their own implementation of modbus protocol and provide functions 
that work with modbus PDU (Protocol Data Unit) that is the part of a modbus frame that is common to all
modbus implementation.

To import this class on user application:

```javascript
const ModbusSlave = require('nodbus-plus').ModbusSlave;
```

#### <div name="const"></div> Constructor:

ModbusSlave(modbusAddress)

Create a modbus slave.

* {number} modbusAddress: The modbus address of slave. A number in range 1 to 247. Default value is 1.

Example:
```javascript
const nodbus = require('nodbus-plus');
var modbusSlave = new nodbus.ModbusSlave();
```

nodbus.ModbusSlave is an EventEmitter with the following events:

#### <div name="mod-ex"></div> Event:'modbus_exception'

* {string} exception

**referece**: String indicating the exception code.

Emitted when a modbus exeption is detected. See modbus protocol documentation. The server respond whit a exeption response to client and emit the exception event to inform to users app. Currenly only ILLEGAL FUNCTION
and ILLEGAL DATA ADDRESS code are emmited by the nodbus.ModbusSlave.

#### <div name="val"></div> Event: 'values'
>add in v0.5.0

* {string} reference
* {object} values

**referece**: String indicating the reference address write. '0x' for coils or '4x' for holding register.

**values** A map object whit address as keys and values write as values. In '4x' reference de value are represented by uint.

Emitted when values are write on the server.

#### <div name="address"></div> Atribute: address

Type: {number}

The device address acording to modbus serial specification, a number between 1 and 247. The setter throw a range error when value is out of valid range.

#### <div name="coils"></div> Atribute: coils

Type: {Object} [BooleanRegister](https://github.com/hsocarras/nodbus/wiki/BooleanRegister)

Represent the coils 0x reference address of a modbus slave. By default are 1024 coils. User app can extend the coils quantity calling the function ReSize() with the new size. To access directly to coils values use functions GetValue or SetValue.

Note: It's better the hight level api SetRegisterValue or GetRegisterValue from ModbusSlave instance to perform this acction.

Example:
```javascript
//Extending coils.
// Warning ReSize function create a new Buffer filled with 0.
localServer.coils.ReSize(2048);
//set true coils 0, 1
localServer.coils.SetValue(true, 0);
localServer.coils.SetValue(true, 1);
//Getting the value of coil 12
localServer.coils.GetValue(12);
```

#### <div name="inputs"></div> Atribute: inputs

Type: {Object} [BooleanRegister](https://github.com/hsocarras/nodbus/wiki/BoleanRegister)

Represent the inputs 1x reference address of a modbus slave. By default are 1024 coils. User app can extend the coils quantity calling the function ReSize() with the new size. To access directly to coils values use functions GetValue or SetValue.

Note: It's better the hight level api SetRegisterValue or GetRegisterValue from ModbusSlave instance to perform this acction.

#### <div name="input-reg"></div> Atribute: inputRegisters

Type: {Object} [WordRegister](https://github.com/hsocarras/nodbus/wiki/WordRegister)

Represent the inputs registers 3x reference address of a modbus slave. By default are 1024 inputs registers.  User app can extend the input registers length calling the function ReSize() with the new size. To access directly to a register value use functions GetValue() or SetValue().

Note: It's better the hight level api SetRegisterValue or GetRegisterValue from ModbusSlave instance to perform this acction.

#### <div name="holding"></div> Atribute: holdingRegisters

Type: {Object} [WordRegister](https://github.com/hsocarras/nodbus/wiki/WordRegister)

Represent the holding registers 4x reference address of a modbus slave.  By default are 1024 inputs registers.  User app can extend the input registers length calling the function ReSize() with the new size. To access directly to a register value use functions GetValue() or SetValue().

Note: It's better the hight level api SetRegisterValue or GetRegisterValue from ModbusSlave instance to perform this acction.

#### <div name="req"></div> Atribute: reqCounter

type {number}

Counter for valid received requests;

#### <div name="res"></div> Atribute: resCounter

type {number}

Counter for responses send to master;

#### <div name="functions"></div> Atribute: supportedModbusFunctions

type {number[]}

Array with server's suported modbus funcions.

#### <div name="analizeP"></div> Method: AnalizePDU(pdu)

* pdu {object} [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)
* Return {bool}

**pdu** A pdu Object. See CreatePDU function.

This function is for check the pdu for error. Return false if no error, otherwise return true.

#### <div name="buildR"></div> Method: BuildResponse(pdu)

* pdu {object} [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)
* Return {PDU}

**pdu** A request pdu.

This function create a response pdu after to process the request pdu received from a modbus master. Return a response PDU.

#### <div name="CPDU"></div> Method: CreatePDU()

This function return a new PDU Object. See [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)

#### <div name="get"></div> Method: GetRegisterValue([area][, dataAddress ][, dataType])

* area {number | string}
* dataAddress {number}
* datatype {string}
* Return {number}

**area** defines the reference of modbus memory address. The default value is 'holding-register'. Can take the following values:

* 4X references: 'holding-register', 'holding', 4.
* 3X references: 'inputs-registers', 3.
* 1x reference:  'inputs' , 1
* 0x references: 'coils', 0.

**dataAddress** defines the number of register starting at 0. Default 0;

**datatype** define the format that the data is read. Defult value is 'uint'. Can take the following values.

* 'bool' for boolean.
* 'uint' 16 bits unsigned value.
* 'uint32' 32 bits unsigned value.
* 'uint64' 64 bits unsigned value.
* 'int' 16 bits signed value.
* 'int32' 32 bits signed value.
* 'int64' 64 bits signed value.
* 'float' 32 bits single presicion value
* 'double' 64 bits double presicion value

This method is used for user app to read data from the server address space.

Example:
```javascript
//set true coils 0, 1, 3, 4;
localServer.coils[0] = 0x1B;
localServer.inputsRegister[0] = 0x2B;
localServer.inputsRegister[1] = 0x05;
//return true
localServer.GetRegisterValue('coils', 3, 'bool');
//return 1323
localServer.GetRegisterValue(3, 0, 'int');
```

#### <div name="parse"></div> Method: ParseResponsePDU(resPDU, reqPDU)

* resPDU {object} [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)
* reqPDU {PDU}
* Return {Map}

**resPDU** A response pdu.
**reqPDU** A response pdu.

This function get detailed data from de response PDU. Return a map with the register addres as key and they content (a buffer in Big Endian format) as value.

#### <div name="set"></div> Method: SetRegisterValue(value[ ,area][, dataAddress][, dataType])

* value {number} 
* area {number | string}
* dataAddress {number}
* datatype {string}

**value** Value to write into selected register.

**area** defines the reference of modbus memory address. The default value is 'holding-register'. Can take the following values:

* 4X references: 'holding-register', 'holding', 4.
* 3X references: 'inputs-registers', 3.
* 1x reference:  'inputs' , 1
* 0x references: 'coils', 0.

**dataAddress** defines the number of register starting at 0. Default 0;

**datatype** define the format that the data is read. Defult value is 'uint'. Can take the following values.

* 'bool' for boolean.
* 'uint' 16 bits unsigned value.
* 'uint32' 32 bits unsigned value.
* 'uint64' 64 bits unsigned value.
* 'int' 16 bits signed value.
* 'int32' 32 bits signed value.
* 'int64' 64 bits signed value.
* 'float' 32 bits single presicion value
* 'double' 64 bits double presicion value

This method is used for user app to write data on the server address space.

Example:

```javascript
//set true coil  3. It's not necesary especify datatype becouse coil and imputs are boolean type only
localServer.SetRegisterValue(true, 'coils', 3);
//Set holding register 22 to 3.14
localServer.SetRegisterValue(3.14, 'holding', 22, 'float');
```


#### <div name="split"></div> Method: SplitTCPFrame(dataFrame)

* dataFrame {Buffer}
* Return {Buffer[]}

This function get a modbus tcp dataframe with multiples modbus tcp adu and split the frame in an array of adu buffer and returning the resulting array.
This function is for resolve the tcp coalesing problem.