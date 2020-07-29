### Class: ModbusMaster v0.10 Documentation

#### Table of Contents
* [**Legacy**](#leg)
* [**Usage**](#usage)
* [**Constructor**](#const)
* [**Event:'modbus_exception'**](#mod-ex)
* [**ModbusMaster.reqCounter**](#req)
* [**ModbusMaster.resCounter**](#res)
* [**ModbusMaster.slaveList**](#slist)
* [**ModbusMaster.CreatePDU**](#CPDU)
* [**ModbusMaster.CreateRequestPDU**](#createRPDU)
* [**ModbusMaster.isSlaveReady**](#isready)
* [**ModbusMaster.ParseResponsePDU**](#parse-respdu)
* [**ModbusMaster.RemoveSlave**](#remslave)
* [**ModbusMaster.SplitTCPFrame**](#split)

#### <div name="leg"></div> Legacy

* [v0.7](https://github.com/hsocarras/nodbus/wiki/ModbusMaster)

#### <div name="usage"></div> Usage

This is the base class for ModbusTcpClient and ModbusSerialClient on nodbus-plus library. It can
be use for users that want to create their own implementation of modbus protocol and provide functions 
that work with modbus PDU (Protocol Data Unit) that is the part of a modbus frame that is common to all
modbus implementation.

To import this class on user application:

```javascript
const ModbusMaster = require('nodbus-plus').ModbusMaster;
```

#### <div name="const"></div> Constructor:

ModbusMaster()

Create a modbus master that can work with modbus pdu.

Example:
```javascript
const nodbus = require('nodbus-plus');
var master = new nodbus.ModbusMaster();
```
 
nodbus.ModbusMaster is an EventEmitter with the following events:

#### <div name="mod-ex"></div> Event:'modbus_exeption'

{string} id
{string} description

Emitted when a modbus exeption pdu is received from a slave.

#### <div name="req"></div> Atribute: reqCounter

type {number}

Counter for valid received responses;

#### <div name="res"></div> Atribute: resCounter

type {number}

Counter for request send to server;

#### <div name="slist"></div> Atribute: slaveList

type {Map}

A map with id slaves as key, and [SlaveEndPoint](https://github.com/hsocarras/nodbus/wiki/SlaveEndPoint) objects as values

#### <div name="CPDU"></div> Method: CreatePDU()

This function return a new PDU Object. See [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)

#### <div name="createRPDU"></div> Method: CreateRequestPDU([modbusFunction][, startAddress][, pointsQuantity] [, values])

* modbusFunction {number} 
* startAddress {number}
* pointsQuantity {number}
* values: {number | Buffer}
* Return: [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)

**modbusFunction** The modbus function. Default 3.
**startAddress**  Starting register or input/coil element starting at 0. Default 0.
**pointsQuantity** Number of elements to read or write. Default 1.
**values** Data for PDU.

This method create a request PDU object.

Example:
```javascript
//read inputs 3 to 10
var RequestPDU = master.CreateRequestPDU(2, 2, 8);
```

#### <div name="isready"></div> Method: isSlaveReady(id)

* id: {any}
* Return: Bool.

**id** slave's id.

This function return true if the slave exist and is connected, otherwise return false.

#### <div name="parse-respdu"></div> Method: ParseResponsePDU(resPDU, reqPDU)

* resPDU {object} [PDU](https://github.com/hsocarras/nodbus/wiki/PDU)
* reqPDU {PDU}
* Return {Map}

**resPDU** A response pdu.
**reqPDU** A response pdu.

This function get detailed data from de response PDU. Return a map with the register addres as key and they content (a buffer in Big Endian format) as value.

#### <div name="remslave"></div> Method: RemoveSlave(id)

* id: {any}

**id** slave's id.

This function delete the selected slave on the slave List.

#### <div name="split"></div> Method: SplitTCPFrame(dataFrame)

* dataFrame {Buffer}
* Return {Buffer[]}

This function get a modbus tcp dataframe with multiples modbus tcp adu and split the frame in an array of adu buffer and returning the resulting array.
This function is for resolve the tcp coalesing problem.
