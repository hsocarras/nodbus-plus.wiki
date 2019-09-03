### Class: ModbusMaster v0.7.2 Documentation

#### Table of Contents
* [**Constructor**](#const)
* [**Event:'modbus_exeption'**](#mod-ex)
* [**ModbusMaster.CreateRequestPDU**](#createRPDU)
* [**ModbusMaster.ParseResponsePDU**](#parse-respdu)



##### <div name="const"></div> Constructor:

ModbusMaster()

Create a modbus master that can work with modbus pdu.

Example:

	const nodbus = require('nodbus-plus');
	var master = new nodbus.ModbusMaster();

 
nodbus.ModbusMaster is an EventEmitter with the following events:


##### <div name="mod-ex"></div> Event:'modbus_exeption'

{string} id
{string} description

Emitted when a modbus exeption pdu is received from a slave.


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



