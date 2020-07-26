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
* [**ModbusMaster.ForceMultipleCoils**](#forsemc)
* [**ModbusMaster.ForceSingleCoil**](#forsesc)
* [**ModbusMaster.isSlaveReady**](#isready)
* [**ModbusMaster.MaskHoldingRegister**](#maskhr)
* [**ModbusMaster.ParseResponsePDU**](#parse-respdu)
* [**ModbusMaster.PresetMultipleRegisters**](#presetmr)
* [**ModbusMaster.PresetSingleRegister**](#presetsr)
* [**ModbusMaster.ProcessResponse**](#process-respdu)
* [**ModbusMaster.ReadCoilStatus**](#readcoil)
* [**ModbusMaster.ReadHoldingRegisters**](#readholdreg)
* [**ModbusMaster.ReadInputRegisters**](#readinreg)
* [**ModbusMaster.ReadInputStatus**](#readinput)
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

#### <div name="createRPDU"></div> Method: CreateRequestPDU([modbusFunction [,startAddress,[pointsQuantity [, values]]])

* modbusFunction: modbus function of PDU. Default 3.
* startAddress: Starting register or input/coil element starting at 0. Default 0.
* pointsQuantity: Number of elements to read or write. Default 1.
* values: Number or buffer with data for PDU.
* return: PDU Object.

This method create a request PDU object.

Example:

    //read inputs 3 to 10
    var RequestPDU = master.CreateRequestPDU(2, 2, 8);

#### <div name="parse-respdu"></div> Method: ParseResponsePDU(id, responsePDU)

* id: slave's id.
* responsePDU: pdu object send by slave.
* return: Map Object wit register as key and they values.

Function to parse a pdu from slave's response.